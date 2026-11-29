FROM eclipse-temurin:21-jre
LABEL maintainer="Raviraj Kumar Singh"
WORKDIR /url-shortner
RUN apt-get update && apt-get install -y curl \
	&& rm -rf /var/lib/apt/lists/*
COPY /target/url_shortner-0.0.1-SNAPSHOT.jar url-shortner.jar
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
	CMD curl -fsS http://localhost:8080/actuator/health || exit 1
ENTRYPOINT [ "java", "-jar", "url-shortner.jar" ]