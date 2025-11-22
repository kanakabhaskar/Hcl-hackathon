FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninterative

RUN apt-get update && \
    apt-get install -y openjdk-17-jdk maven && \
    apt-get clean

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Expose the port your service runs on
EXPOSE 8080

CMD ["sh", "-c", "java -jar target/$(ls target | grep .jar)"]