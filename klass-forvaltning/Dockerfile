# eclipse-temurin:8-jre
FROM eclipse-temurin@sha256:a3004be8af9de358fb952d3535a3c3475d16d32430b9dff29f91a6fb8f9c8677
WORKDIR /app
COPY target/*.war app.war
RUN groupadd --system --gid 65532 nonroot \
    && useradd --system --uid 65532 --gid 65532 --create-home --home-dir /home/nonroot nonroot \
    && chown -R 65532:65532 /app
USER nonroot
ENTRYPOINT ["java", "-jar", "app.war"]
