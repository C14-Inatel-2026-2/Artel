# CI/CD e deploy

A pipeline do Artel roda no **Jenkins** (`Jenkinsfile` na raiz) e publica no Render a partir da `main`. O auto-deploy do Render está desligado: o Jenkins só aciona o deploy depois que qualidade, testes e pacote passam (veja [Deploy no Render](#deploy-no-render)).

```text
Build → Quality → Testes e Cobertura → Package → Deploy → Smoke Test (Deploy e Smoke Test somente na main)
```

| Etapa | O que faz |
|---|---|
| Build | `composer validate`, `composer install`, `.env` e `key:generate` |
| Quality | Laravel Pint (`--test`), Larastan (`phpstan analyse`) e `composer audit` |
| Testes e Cobertura | PHPUnit com PCOV, relatórios JUnit e de cobertura |
| Package | `composer install --no-dev`, caches de produção e pacote `.tar.gz` com `sha256` |
| Deploy | `POST` no Deploy Hook do Render (credencial `render-deploy-hook`). Só na `main` e só se todas as etapas anteriores passaram |
| Smoke Test | `GET /up` em `https://artel-id7v.onrender.com`, esperando HTTP 200 (até ~5 min, por causa do build e do cold start do Render) |

Qualquer falha interrompe as etapas seguintes.

## Jenkins

O servidor local é descrito em [`ci/jenkins/README.md`](https://github.com/C14-Inatel-2026-2/Artel/blob/main/ci/jenkins/README.md).

- Plugins: Pipeline, Git, JUnit e Coverage.
- O agente precisa de PHP 8.4 (`pdo_sqlite`, `mbstring`, `dom`, `xml`), Composer, `curl` e PCOV ou Xdebug.
- Publica JUnit, cobertura Cobertura e HTML, e arquiva o pacote.
- Os stages Deploy e Smoke Test rodam somente na `main`. As outras branches param no Package.
- O Deploy exige a credencial **Secret text** `render-deploy-hook` (Manage Jenkins → Credentials) com a URL do Deploy Hook do Render (Settings → Deploy Hook).

!!! note "Sem status no GitHub"
    O Jenkins roda localmente e não reporta o resultado aos commits e PRs. Ele consulta o GitHub por `pollSCM`, pois o GitHub não alcança um Jenkins em `localhost`.

### Subir o Jenkins local

Pré-requisito: Docker e Docker Compose.

1. Suba o servidor a partir da raiz do repositório:

    ```bash
    docker compose -f ci/jenkins/compose.yml up -d
    ```

2. Abra [http://localhost:8080](http://localhost:8080) e obtenha a senha inicial:

    ```bash
    docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
    ```

3. No assistente inicial, escolha **Install suggested plugins** e crie o usuário administrador.
4. Em **Manage Jenkins → Plugins**, confirme os plugins **Pipeline**, **Git**, **JUnit** e **Coverage**.
5. Garanta as ferramentas no agente que executa o job (`agent any`: por padrão, o próprio controller). A imagem `jenkins/jenkins:lts` pura não traz PHP, Composer nem PCOV; por isso `ci/jenkins/Dockerfile` já instala PHP 8.4, Composer, `curl` e PCOV, e o `compose.yml` a constrói (`--build`).

### Criar o job apontando para o repositório

1. **New Item → Multibranch Pipeline** (ou **Pipeline**, se for rodar só uma branch), com o nome `artel`.
2. Em **Branch Sources → Git**, informe `https://github.com/C14-Inatel-2026-2/Artel.git`.
3. Em **Build Configuration**, mantenha **by Jenkinsfile** com o caminho `Jenkinsfile`.
4. Salve e use **Scan Multibranch Pipeline Now** (ou **Build Now**). O `Jenkinsfile` usa `pollSCM` (a cada ~2 min), então novos commits disparam o build sem webhook; também dá para disparar manualmente.
5. Acompanhe pela visão **Stage View** ou **Open Blue Ocean / Pipeline Overview**. O build da `main` executa os seis estágios. As demais branches terminam no *Package*.

Os relatórios ficam em **Artifacts** do build (`build/reports/`, `build/package/`), e as abas **Tests** e **Coverage** mostram o JUnit e a cobertura.

### Evidências

Build **#6** da pipeline no Jenkins local, com todos os estágios até o *Package* verdes. Os gráficos à direita mostram os **256 testes** passando (*Test Result Trend*) e a **cobertura de linhas de 97,25%** (*Code Coverage Trend*).

![Stage View do Jenkins: Build, Quality, Testes e Cobertura e Package verdes no build #6](img/ci/stage-view.png)

Os builds #1 a #5, em vermelho, são as falhas encontradas e corrigidas na pipeline (formatação e tipagem no *Quality* e erros no *Package*).

!!! note "Smoke Test"
    Os estágios Deploy e Smoke Test só rodam na branch `main`, por isso aparecem vazios neste build, executado em uma branch de correção.

## Deploy no Render

A demo pública roda no Render, em **https://artel-id7v.onrender.com**. O repositório inclui um [`render.yaml`](https://github.com/C14-Inatel-2026-2/Artel/blob/main/render.yaml) (Blueprint) com o app em Docker e um Postgres, ambos no plano gratuito. O app usa Postgres no Render (`DB_CONNECTION=pgsql`) porque o disco do plano gratuito é efêmero e apagaria o SQLite a cada reinício.

1. Crie uma conta em [render.com](https://render.com) e conecte o GitHub.
2. **New → Blueprint**, selecione o repositório e a branch `main`.
3. Confirme os recursos `artel` (web) e `artel-db` (Postgres) e clique em **Apply**.
4. Aguarde o build. Teste com `GET /up`. Depois disso, os novos deploys são disparados pelo Jenkins (stage Deploy), pois o `autoDeploy` está desligado. Para isso, copie a URL em **Settings → Deploy Hook** do serviço e cadastre no Jenkins como credencial **Secret text** com ID `render-deploy-hook`.

!!! warning "Limites do plano gratuito"
    - O serviço **dorme após 15 minutos sem acesso**; a primeira requisição leva de 30 a 60 segundos. Abra o app alguns minutos antes de uma apresentação.
    - O Postgres gratuito **expira 30 dias após a criação**, e só pode existir um por conta.
    - O disco do serviço é efêmero. Dados ficam apenas no Postgres.

!!! warning "Ambiente de demonstração"
    A API pública exige login e restringe o acesso aos grupos do usuário, mas é um ambiente de demonstração. Não use dados reais nesse ambiente.

O container sobe com [`docker/entrypoint.sh`](https://github.com/C14-Inatel-2026-2/Artel/blob/main/docker/entrypoint.sh): ajusta a porta (`PORT`), roda `php artisan migrate --force` e inicia o Apache. Configuração versionada em `render.yaml` e `Dockerfile`.
