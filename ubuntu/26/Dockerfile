<<<<<<< HEAD:ubuntu/26/Dockerfile
FROM eclipse-temurin:25.0.5_8-jdk-resolute
=======
FROM eclipse-temurin:21.0.13.1_2-jdk-noble
>>>>>>> stable-3.14:ubuntu/24/Dockerfile
LABEL org.opencontainers.image.authors="luca.milanesio@gmail.com"

# Add Gerrit packages repository
RUN apt-get update && \
    apt-get -y install gnupg2

RUN gpg --keyserver keyserver.ubuntu.com --recv-keys 55787ed781304950 && \
    gpg --export 55787ed781304950 | tee /etc/apt/keyrings/gerritforge.gpg > /dev/null && \
    chmod 644 /etc/apt/keyrings/gerritforge.gpg
RUN echo "deb [signed-by=/etc/apt/keyrings/gerritforge.gpg] mirror://mirrorlist.gerritforge.com/bionic gerrit contrib" > /etc/apt/sources.list.d/GerritForge.list

RUN apt-get update && apt-get upgrade -y
RUN apt-get -y install sudo

ADD entrypoint.sh /

RUN apt-get -y upgrade && \
    apt-get -y install openjdk-25-jdk && \
    apt-get -y install gerrit=3.15.0-3 && \
    apt-mark hold gerrit && \
    /entrypoint.sh init && \
    bash -c 'rm -f /var/gerrit/etc/{ssh,secure}* && rm -Rf /var/gerrit/{static,index,logs,data,index,cache,git,db,tmp}/*' && \
    chown -R gerrit:gerrit /var/gerrit

# Note that temurin does everything that is needed in order to install JDK but doesn't
# update alternatives for java which is detected during the gerrit install step
# hence it is the only extra step that had to be added
RUN update-alternatives --install /usr/bin/java java $(which java) 2222

USER gerrit

ENV CANONICAL_WEB_URL=
ENV HTTPD_LISTEN_URL=

# Allow incoming traffic
EXPOSE 29418 8080

VOLUME ["/var/gerrit/git", "/var/gerrit/index", "/var/gerrit/cache", "/var/gerrit/db", "/var/gerrit/etc"]

ENTRYPOINT ["/entrypoint.sh"]
