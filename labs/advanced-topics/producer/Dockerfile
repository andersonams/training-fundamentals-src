FROM cnfltraining/vp-producer:v2 AS original

FROM eclipse-temurin:11-jre

WORKDIR /app/project

COPY --from=original /app/project /app/project

CMD ["java", "-classpath", "lib/*", "clients.VehiclePositionProducer"]