# eclipse-temurin:8-jre
FROM eclipse-temurin@sha256:ce2ef9d2d67a68de5e196d4de9d743327c44a10b57fe02ec39f572c652cacfd3
WORKDIR /app
COPY target/*.war app.war
RUN groupadd --system --gid 65532 nonroot \
    && useradd --system --uid 65532 --gid 65532 --create-home --home-dir /home/nonroot nonroot \
    && chown -R 65532:65532 /app
USER nonroot
ENTRYPOINT ["java", "-jar", "app.war"]
