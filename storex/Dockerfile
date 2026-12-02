# ---------- Stage 1: build file jar bằng Gradle ----------
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app

# Copy gradle wrapper trước để tận dụng cache khi chỉ sửa code
COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
RUN chmod +x gradlew && ./gradlew dependencies --no-daemon > /dev/null 2>&1 || true

COPY src ./src
RUN ./gradlew bootJar -x test --no-daemon

# ---------- Stage 2: image chạy gọn nhẹ ----------
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/build/libs/storex-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
