FROM gcr.io/distroless/java21-debian13@sha256:29750d2a367acdc928604e0e188e7ca8025ee29b0e6d19eae15a72e4e43dc8fe
ENV TZ="Europe/Oslo"
WORKDIR /app
COPY target/*.jar app.jar
USER nonroot
ENTRYPOINT ["java", "-jar", "app.jar"]
