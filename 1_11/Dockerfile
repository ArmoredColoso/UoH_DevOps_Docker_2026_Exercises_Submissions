# Starting from base image amazoncorretto java 8 requested by the app README.md
FROM amazoncorretto:8

# Exposing the application on its default port 8080
EXPOSE 8080

# Define the working directory
WORKDIR /usr/src/app

# Copy the app files

COPY . .

# Build the project
RUN ./mvnw package

# Run the app
CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]
