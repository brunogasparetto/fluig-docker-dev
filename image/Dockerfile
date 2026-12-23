FROM ubuntu:26.04 AS builder

ARG FLUIG
ARG TZ
ARG SERVER_NAME
ARG DB_DATABASE
ARG DB_HOST
ARG DB_USER
ARG DB_PASSWORD
ARG NODE_INSTALL
ARG SOLR_INSTALL
ARG LS_TYPE
ARG LS_HOST
ARG LS_PORT
ARG SOLR_JDK
ARG JAVA_XMS
ARG JAVA_XMX
ARG JAVA_OPTS

ENV DEBIAN_FRONTEND=noninteractive \
    FLUIG=$FLUIG \
    TZ=$TZ \
    NODE_INSTALL=$NODE_INSTALL \
    SOLR_INSTALL=$SOLR_INSTALL \
    SOLR_JDK=$SOLR_JDK \
    JAVA_XMS=$JAVA_XMS \
    JAVA_XMX=$JAVA_XMX \
    SERVER_NAME=$SERVER_NAME \
    DB_HOST=$DB_HOST \
    DB_DATABASE=$DB_DATABASE \
    DB_USER=$DB_USER \
    DB_PASSWORD=$DB_PASSWORD \
    LS_TYPE=$LS_TYPE \
    LS_HOST=$LS_HOST \
    LS_PORT=$LS_PORT \
    LANG=pt_BR.UTF-8 \
    LANGUAGE=pt_BR:pt:en \
    LC_ALL=pt_BR.UTF-8 \
    JAVA_TOOL_OPTIONS=$JAVA_OPTS

WORKDIR /tmp/build

COPY . /tmp/build

RUN test -f /tmp/build/installer/jdk-64/bin/java \
    && apt-get update \
# Instala dependência do Fluig e lib para MySQL
    && apt-get install -y --no-install-recommends \
        fontconfig \
        gettext-base \
        locales \
    && apt-get clean \
# Configura o timezone
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
    && echo $TZ > /etc/timezone \
    && locale-gen pt_BR.UTF-8 \
# Configura o CMD
    && mv /tmp/build/start-container /usr/local/bin/start-container \
    && chmod +x /usr/local/bin/start-container \
# Configura o Conector Java MySQL
    && mkdir -p /usr/share/java \
    && mv mysql-connector-j-8.4.0.jar /usr/share/java/mysql-connector-j-8.4.0.jar \
    && chmod 644 /usr/share/java/mysql-connector-j-8.4.0.jar \
# Indica o install.conf e alias de log de acordo com a versão do Fluig
    && if [ "$FLUIG" = "2.0" ]; then \
        envsubst < /tmp/build/install-2.0.template.conf > /tmp/build/install.conf; \
        sed -i 's#LOG_FILE=""#LOG_FILE="/opt/fluig/appserver/standalone/log/server.log"#g' /usr/local/bin/start-container; \
    else \
        envsubst < /tmp/build/install-1.8.template.conf > /tmp/build/install.conf; \
        sed -i 's#LOG_FILE=""#LOG_FILE="/opt/fluig/appserver/domain/servers/fluig1/log/server.log"#g' /usr/local/bin/start-container; \
    fi \
# Executa a instalação do Fluig
    && cd /tmp/build/installer \
    && chmod +x ./jdk-64/bin/java \
    && ./jdk-64/bin/java -cp fluig-installer.jar com.fluig.install.ExecuteInstall /tmp/build/install.conf \
# Parametriza os endereços do Fluig de acordo com a versão
    && if [ "$FLUIG" = "2.0" ]; then \
        sed -i 's#<inet-address .*#<any-address/>#g' /opt/fluig/appserver/standalone/configuration/standalone.xml; \
    else \
        sed -i 's#<inet-address .*#<any-address/>#g' /opt/fluig/appserver/domain/configuration/domain.xml; \
    fi \
# Trata a não instalação do RealTime
    && if [ "$NODE_INSTALL" = "false" ]; then \
        sed -i 's/service fluig_RealTime --full-restart/# service fluig_RealTime --full-restart/g' /usr/local/bin/start-container; \
        sed -i 's/service fluig_RealTime stop/# service fluig_RealTime stop/g' /usr/local/bin/start-container; \
    fi \
# Trata a não instalação do Indexador
    && if [ "$SOLR_INSTALL" = "false" ]; then \
        sed -i 's/service fluig_Indexer --full-restart/# service fluig_Indexer --full-restart/g' /usr/local/bin/start-container; \
        sed -i 's/service fluig_Indexer stop/# service fluig_Indexer stop/g' /usr/local/bin/start-container; \
    fi \
# Limpa a pasta do fluig
    && rm -f /opt/fluig/solr.zip /opt/fluig/apache-cxf.zip /opt/fluig/openoffice.zip \
    && find /opt/fluig -maxdepth 1 -type f -name '*.zip' -delete \
    && rm -rf /opt/fluig/jdk-64/jmods /opt/fluig/jdk-64/man /opt/fluig/jdk-64/lib/src.zip \
    && rm -rf /opt/fluig/node/include \
    && rm -rf /opt/fluig/appserver/docs \
    && rm -rf /opt/fluig/apache-cxf/docs /opt/fluig/apache-cxf/samples \
    && if [ -d /opt/fluig/OpenOffice-linux-64 ]; then \
        find /opt/fluig/OpenOffice-linux-64 -type d -name help -prune -exec rm -rf {} +; \
        rm -rf /opt/fluig/OpenOffice-linux-64/readmes \
               /opt/fluig/OpenOffice-linux-64/licenses \
               /opt/fluig/OpenOffice-linux-64/uninstalldata; \
    fi \
# Cria a pasta de runtime
    && mkdir -p /runtime-fs/etc/init.d /runtime-fs/etc/default /runtime-fs/etc/systemd/system /runtime-fs/usr/share/java \
    && cp -a /etc/init.d/fluig* /runtime-fs/etc/init.d/ 2>/dev/null || true \
    && cp -a /etc/default/fluig* /runtime-fs/etc/default/ 2>/dev/null || true \
    && cp -a /etc/systemd/system/fluig* /runtime-fs/etc/systemd/system/ 2>/dev/null || true \
    && cp -a /usr/share/java/mysql-connector-j-8.4.0.jar /runtime-fs/usr/share/java/ \
# Remove a pasta da instalação
    && cd / \
    && rm -rf /tmp/build /tmp/install.log \
    && true

# -------------------------------------------------------------------------------------------------

# Imagem de Runtime

FROM ubuntu:26.04

ARG TZ
ARG JAVA_OPTS

ENV DEBIAN_FRONTEND=noninteractive \
    FLUIG_CONFIG_SERVER_ADDRESS_PUBLIC=0.0.0.0 \
    FLUIG_CONFIG_SERVER_ADDRESS_MANAGEMENT=127.0.0.1 \
    FLUIG_CONFIG_SERVER_ADDRESS_UNSECURE=0.0.0.0 \
    TZ=$TZ \
    LANG=pt_BR.UTF-8 \
    LANGUAGE=pt_BR:pt:en \
    LC_ALL=pt_BR.UTF-8 \
    PATH="/opt/fluig/jdk-64/bin:${PATH}" \
    JAVA_TOOL_OPTIONS=$JAVA_OPTS

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates \
        tzdata \
        locales \
        fontconfig \
        fonts-dejavu-core \
        libfreetype6 \
        libaio1t64 \
        init-system-helpers \
        lsb-base \
        lsof \
        procps \
        psmisc \
        libx11-6 \
        libxext6 \
        libsm6 \
        libice6 \
        libcups2t64 \
    && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime \
    && echo "$TZ" > /etc/timezone \
    && locale-gen pt_BR.UTF-8 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/fluig /opt/fluig
COPY --from=builder /runtime-fs/ /
COPY --from=builder --chmod=755 /usr/local/bin/start-container /usr/local/bin/start-container

RUN mkdir -p /opt/fluig-volume \
    && chmod 777 /opt/fluig-volume \
    && chmod 755 /etc/init.d/fluig \
    && if [ -f /etc/init.d/fluig_Indexer ]; then chmod 755 /etc/init.d/fluig_Indexer; fi \
    && if [ -f /etc/init.d/fluig_RealTime ]; then chmod 755 /etc/init.d/fluig_RealTime; fi \
    && test -x /opt/fluig/jdk-64/bin/java \
    && true

WORKDIR /opt/fluig

EXPOSE 8080 7777 8888 8000 8983 9990

CMD ["start-container"]
