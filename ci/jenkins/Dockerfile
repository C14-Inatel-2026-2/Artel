# Jenkins do Artel: imagem oficial + ferramentas que o Jenkinsfile exige no agente
# (PHP 8.4 com pdo_sqlite/mbstring/dom/xml, Composer, curl e PCOV para cobertura).
FROM jenkins/jenkins:lts

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        composer \
        curl \
        php-bcmath \
        php-cli \
        php-curl \
        php-mbstring \
        php-pcov \
        php-sqlite3 \
        php-xml \
        php-zip \
        unzip \
    && rm -rf /var/lib/apt/lists/*

USER jenkins
