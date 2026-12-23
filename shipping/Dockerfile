FROM maven:3.9-eclipse-temurin-25-alpine AS build
WORKDIR /dist
ADD https://raw.githubusercontent.com/daws-92s/roboshop-documentation/refs/heads/main/artifacts/shipping-v4.zip /tmp/
RUN apk add --no-cache unzip &&  unzip /tmp/shipping-v4.zip -d  /dist/  &&  mvn clean package

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
RUN addgroup -S roboshop && adduser -S -s /sbin/nologin -G roboshop roboshop
COPY --from=build --chown=roboshop:roboshop /dist/target/shipping*.jar  /app/shipping.jar
USER roboshop
EXPOSE 8080
CMD ["java", "-jar", "shipping.jar"]
