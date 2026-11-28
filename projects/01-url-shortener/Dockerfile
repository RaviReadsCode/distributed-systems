FROM eclipse-temurin:21-jre
LABEL maintainer="Raviraj Kumar Singh"
WORKDIR /url-shortner
COPY /target/url_shortner-0.0.1-SNAPSHOT.jar url-shortner.jar
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "url-shortner.jar" ]