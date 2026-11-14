// Pipeline de CI/CD do Artel (Laravel 13 / PHP 8.4).
// Fluxo: Build → Quality → Testes e Cobertura → Package → Deploy → Smoke Test.
// Plugins usados: Pipeline, Git, JUnit e Coverage.
// Pré-requisitos do agente: PHP 8.4 (pdo_sqlite, mbstring, dom, xml), Composer,
// curl, e um driver de cobertura (PCOV ou Xdebug).
// Deploy: o auto-deploy do Render está desligado (render.yaml). Só o stage Deploy, após testes e pacote
// verdes na main, aciona o Deploy Hook do Render (credencial 'render-deploy-hook'). O Smoke Test valida GET /up.
pipeline {
    agent any

    // Sem webhook (Jenkins local), consulta o GitHub a cada ~2 min e dispara o build em novo commit.
    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
    }

    environment {
        REPORTS_DIR = 'build/reports'
        PACKAGE_DIR = 'build/package'
        DEPLOY_URL = 'https://artel-id7v.onrender.com'
    }

    stages {
        stage('Build') {
            steps {
                sh '''
                    php -v
                    composer --version

                    composer validate --no-check-publish
                    composer install --prefer-dist --no-progress --no-interaction

                    cp .env.example .env
                    php artisan key:generate --ansi
                '''
            }
        }

        // Verifica formatação (Laravel Pint), tipagem (Larastan) e vulnerabilidades (Composer Audit).
        // Qualquer exit code != 0 falha o stage e impede o avanço da pipeline.
        stage('Quality') {
            steps {
                sh '''
                    ./vendor/bin/pint --test
                    ./vendor/bin/phpstan analyse --no-progress
                    composer audit --no-interaction
                '''
            }
        }

        // Falha nos testes (exit code != 0 do PHPUnit) falha o stage e o Jenkins
        // pula os stages seguintes. Os relatórios são publicados mesmo em caso de falha.
        stage('Testes e Cobertura') {
            steps {
                sh '''
                    rm -rf "$REPORTS_DIR" && mkdir -p "$REPORTS_DIR"
                    php artisan config:clear --ansi

                    # O PHPUnit 12 precisa de PCOV ou Xdebug para gerar cobertura.
                    if php -r 'exit(extension_loaded("pcov") ? 0 : 1);'; then
                        echo "Driver de cobertura: PCOV"
                        PHP_COVERAGE="-d pcov.enabled=1"
                    elif php -r 'exit(extension_loaded("xdebug") ? 0 : 1);'; then
                        echo "Driver de cobertura: Xdebug"
                        PHP_COVERAGE=""
                        export XDEBUG_MODE=coverage
                    else
                        echo "ERRO: nenhum driver de cobertura (PCOV ou Xdebug) instalado no PHP do agente Jenkins."
                        exit 1
                    fi

                    php $PHP_COVERAGE vendor/bin/phpunit \
                        --log-junit "$REPORTS_DIR/junit.xml" \
                        --coverage-cobertura "$REPORTS_DIR/cobertura.xml" \
                        --coverage-html "$REPORTS_DIR/coverage-html" \
                        --coverage-text
                '''
            }
            post {
                always {
                    // allowEmptyResults evita esconder o erro original quando o PHPUnit nem chega a rodar.
                    junit testResults: 'build/reports/junit.xml', allowEmptyResults: true
                    recordCoverage(
                        tools: [[parser: 'COBERTURA', pattern: 'build/reports/cobertura.xml']],
                        sourceCodeRetention: 'LAST_BUILD'
                    )
                    archiveArtifacts artifacts: 'build/reports/**', allowEmptyArchive: true
                }
            }
        }

        // Valida o build de produção e gera um pacote versionado (todas as branches).
        stage('Package') {
            steps {
                sh '''
                    composer install --no-dev --optimize-autoloader --prefer-dist --no-progress --no-interaction

                    APP_ENV=production APP_DEBUG=false php artisan config:cache --ansi
                    APP_ENV=production APP_DEBUG=false php artisan route:cache --ansi
                    APP_ENV=production APP_DEBUG=false php artisan view:cache --ansi
                    # Limpa só config/rotas/views: o optimize:clear também limpa o cache em banco,
                    # e em agente limpo o database.sqlite não existe.
                    php artisan config:clear --ansi
                    php artisan route:clear --ansi
                    php artisan view:clear --ansi

                    rm -rf "$PACKAGE_DIR" && mkdir -p "$PACKAGE_DIR"
                    SHORT_SHA="$(printf '%s' "$GIT_COMMIT" | cut -c1-8)"
                    PACKAGE="$PACKAGE_DIR/artel-${BUILD_NUMBER}-${SHORT_SHA}.tar.gz"

                    tar -czf "$PACKAGE" \
                        --exclude='*.log' \
                        --exclude='database/*.sqlite' \
                        --exclude='storage/framework/cache/data/*' \
                        --exclude='storage/framework/sessions/*' \
                        --exclude='storage/framework/views/*' \
                        app bootstrap config database public resources routes storage vendor \
                        artisan composer.json composer.lock .env.example

                    sha256sum "$PACKAGE" > "$PACKAGE.sha256"
                    ls -lh "$PACKAGE_DIR"
                '''
            }
            post {
                success {
                    archiveArtifacts artifacts: 'build/package/*', fingerprint: true
                }
            }
        }

        // Publica no Render chamando o Deploy Hook. Somente na main e só se todos os stages
        // anteriores passaram: falha em testes ou qualidade bloqueia o deploy.
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    expression {
                        def branch = env.BRANCH_NAME ?: env.GIT_BRANCH ?: ''
                        return branch == 'main' || branch == 'origin/main' || branch.endsWith('/main')
                    }
                }
            }
            steps {
                withCredentials([string(credentialsId: 'render-deploy-hook', variable: 'RENDER_DEPLOY_HOOK')]) {
                    sh '''
                        set -eu
                        curl -fsS -X POST --max-time 30 "$RENDER_DEPLOY_HOOK" > /dev/null
                        echo "Deploy disparado no Render"
                    '''
                }
            }
        }

        // Valida GET /up na demo do Render, depois do Deploy. Somente na branch main.
        // Espera o app responder (inclui o build e o cold start do plano gratuito).
        stage('Smoke Test') {
            when {
                anyOf {
                    branch 'main'
                    expression {
                        def branch = env.BRANCH_NAME ?: env.GIT_BRANCH ?: ''
                        return branch == 'main' || branch == 'origin/main' || branch.endsWith('/main')
                    }
                }
            }
            steps {
                sh '''
                    set -eu

                    echo "Smoke test: GET ${DEPLOY_URL}/up"
                    ok=0
                    for i in $(seq 1 30); do
                        code="$(curl -sS -o /tmp/artel-up.body -w '%{http_code}' --max-time 30 "${DEPLOY_URL}/up" || true)"
                        echo "tentativa ${i}: HTTP ${code}"
                        if [ "$code" = "200" ]; then
                            ok=1
                            break
                        fi
                        sleep 10
                    done

                    if [ "$ok" != "1" ]; then
                        echo "Smoke test falhou: ${DEPLOY_URL}/up não retornou HTTP 200"
                        exit 1
                    fi

                    echo "Smoke test OK (${DEPLOY_URL})"
                '''
            }
        }
    }
}
