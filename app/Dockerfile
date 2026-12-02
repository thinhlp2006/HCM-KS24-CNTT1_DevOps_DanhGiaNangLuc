FROM gradle:8-jdk17 AS build
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle --no-daemon build

FROM eclipse-temurin:17-jre-alpine
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
WORKDIR /app
RUN addgroup -S shopgroup && adduser -S shop -G shopgroup
COPY --from=build /app/build/libs/shoplite.jar ./shoplite.jar
USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "shoplite.jar"]