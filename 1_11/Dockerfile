FROM amazoncorretto:8-al2

WORKDIR /java-app

COPY mvnw* .

COPY pom.xml ./pom.xml

COPY . .

RUN chmod 744 mvnw

RUN ./mvnw package

EXPOSE 8080

CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]






