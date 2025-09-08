
# Stage 1: Build the Spring Boot app using Maven with Java 21
FROM maven:3.9.6-eclipse-temurin-21 AS build
COPY . .
RUN mvn clean package -DskipTests

# Stage 2: Run the built JAR using Java 21
FROM eclipse-temurin:21-jdk-jammy
COPY --from=build /target/Job-Portal-0.0.1-SNAPSHOT.jar Job-Portal.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "Job-Portal.jar"]
