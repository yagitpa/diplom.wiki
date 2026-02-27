## Локальный запуск

1. Убедитесь, что установлены:
   - Java 11
   - Maven
   - PostgreSQL (или Docker)

2. Создайте базу данных (например, `ads_db`) и пользователя.

3. Скопируйте `application.properties` и отредактируйте параметры подключения к БД:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/ads_db
   spring.datasource.username=postgres
   spring.datasource.password=12345
   ```
4. Соберите приложение:
```bash
mvn clean package
```

5. Запустите:
```bash
java -jar target/ads-0.0.1-SNAPSHOT.jar
```
Приложение будет доступно по адресу http://localhost:8080.
Swagger UI: http://localhost:8080/swagger-ui.html

## Запуск в Docker (опционально)
Вы можете собрать Docker-образ и запустить контейнер с приложением и PostgreSQL.

Пример Dockerfile:

```dockerfile
FROM openjdk:11-jre-slim
COPY target/ads-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

Сборка образа:
```bash
docker build -t ads-platform
```

Запуск контейнера с передачей параметров БД (например, через переменные окружения):
```bash
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/ads_db \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=12345 \
  ads-platform
```

## Настройка для production
- Измените `spring.datasource.url`, `username`, `password` на production-значения.
- Установите `spring.jpa.hibernate.ddl-auto=validate` (уже установлено).
- Настройте пути для хранения изображений (`app.image.avatar-dir`, `app.image.ad-dir`) — убедитесь, что директории существуют и доступны для записи.
- Для повышения безопасности рекомендуется отключить Basic Auth в пользу более надёжного механизма (например, JWT), но в рамках диплома оставлено как есть.
- Настройте логирование для production (например, вывод в файл).

## Переменные окружения

Вы можете переопределить любые свойства через переменные окружения, например:
- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `APP_IMAGE_AVATAR_DIR`
- `APP_IMAGE_AD_DIR`
- `SERVER_PORT` (по умолчанию 8080)