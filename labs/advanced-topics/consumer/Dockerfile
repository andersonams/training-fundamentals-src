FROM eclipse-temurin:11-jdk AS builder

WORKDIR /home/gradle/project

RUN apt-get update \
    && apt-get install -y --no-install-recommends wget unzip ca-certificates \
    && update-ca-certificates \
    && wget https://services.gradle.org/distributions/gradle-5.2.1-bin.zip -O /tmp/gradle.zip \
    && unzip /tmp/gradle.zip -d /opt \
    && ln -s /opt/gradle-5.2.1/bin/gradle /usr/local/bin/gradle \
    && rm /tmp/gradle.zip \
    && rm -rf /var/lib/apt/lists/*

ENV GRADLE_OPTS="-Dhttps.protocols=TLSv1.2 -Djdk.tls.client.protocols=TLSv1.2"

COPY build.gradle ./
COPY src ./src

RUN gradle build

FROM eclipse-temurin:11-jre

COPY --from=builder /home/gradle/project/build/distributions/project.tar /app/

WORKDIR /app

RUN tar -xvf project.tar

WORKDIR /app/project

WORKDIR /app/project

CMD ["java", "-classpath", "lib/*", "clients.VehiclePositionConsumer"]