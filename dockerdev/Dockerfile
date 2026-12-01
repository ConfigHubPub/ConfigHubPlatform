FROM        eclipse-temurin:8-jdk-alpine

RUN         apk update && apk add --no-cache \
                bash \
                curl \
                gettext \
                less \
                mariadb-client \
                net-tools \
                postgresql-client \
                py3-pip \
                python3 \
                tcpdump \
                vim \
                wget \
            && pip3 install --break-system-packages supervisor \
            && mkdir /var/log/supervisord \
            && rm /bin/sh && ln -s /bin/bash /bin/sh
            # Fixes a bug where /bin/sh on alpine can't do <<<.

RUN         curl -s https://api.github.com/repos/ConfigHubPub/ConfigHubPlatform/releases/latest \
               | grep browser_download_url \
               | grep -o http.*\.tar\.gz \
               | wget -qi - \
            # Gets the latest ConfigHubPlatform release .tar.gz from github
            && tar -xzvf confighub-*.tar.gz \
            && rm confighub-*.tar.gz \
            && mv confighub-* confighub

ARG         DB_VERSION=1.9.3
RUN         wget -O ConfigHubDBManager.jar -q \
               https://github.com/ConfigHubPub/Database-Manager/releases/download/v${DB_VERSION}/ConfigHubDBManager-${DB_VERSION}.jar

COPY        ./docker/layer /
COPY        ./dockerdev/layer /

EXPOSE      80 443

ENTRYPOINT  ["/initdev.sh"]
