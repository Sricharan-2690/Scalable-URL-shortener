FROM eclipse-temurin:17-jdk-alpine AS build
WORKDIR /app
COPY . .
# Convert line endings of gradlew to Unix style just in case
RUN dos2unix gradlew || true
RUN chmod +x gradlew
RUN ./gradlew build -x test

FROM eclipse-temurin:17-jre-alpine
COPY --from=build /app/build/libs/urlshortening-0.0.1-SNAPSHOT.jar /URLShortening.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","/URLShortening.jar"]