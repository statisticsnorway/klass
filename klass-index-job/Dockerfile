FROM gcr.io/distroless/java21-debian13@sha256:e5ddc8b22604bf842e43e0e3cc6694da4c3440714749121f024e2ee1d1808539
ENV TZ="Europe/Oslo"
WORKDIR /app
COPY target/*.jar app.jar
USER nonroot
ENTRYPOINT ["java", "-jar", "app.jar"]
