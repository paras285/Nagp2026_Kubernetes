FROM eclipse-temurin:21-jre-alpine
COPY target/employee-api.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]