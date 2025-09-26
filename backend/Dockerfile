# Stage 1: Build the application using Maven
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN ./mvnw dependency:go-offline
COPY src ./src
RUN ./mvnw package -DskipTests

# Stage 2: Create the final, smaller, runnable image
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
# Copy the executable JAR from the builder stage
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
# Command to run the application
ENTRYPOINT ["java", "-jar", "app.jar"]