Проект покрыт юнит- и интеграционными тестами. Для запуска всех тестов выполните:

```bash
mvn clean test
```

## Структура тестов
- `src/test/java/ru/skypro/homework/service/` — юнит-тесты сервисов с использованием моков.
- `src/test/java/ru/skypro/homework/controller/` — интеграционные тесты контроллеров, которые поднимают контекст Spring и проверяют реальные HTTP-запросы/ответы.
- `src/test/java/ru/skypro/homework/repository/` — тесты репозиториев, проверяющие корректность работы JPA-запросов.
- `src/test/java/ru/skypro/homework/AbstractIntegrationTest.java` — базовый класс для интеграционных тестов, настраивающий Testcontainers и временные директории для изображений.

## Testcontainers
Для интеграционных тестов используется Testcontainers. При запуске тестов автоматически поднимается Docker-контейнер с PostgreSQL. Это гарантирует, что тесты выполняются в изолированном окружении, максимально приближенном к реальному.

Конфигурация Testcontainers находится в AbstractIntegrationTest:
- Образ: `postgres:15`
- Параметры подключения динамически передаются в Spring через `@DynamicPropertySource`.
- Отключён Ryuk (`TESTCONTAINERS_RYUK_DISABLED=true`) для совместимости с CI.

## Тестирование работы с изображениями
Для тестирования загрузки и получения изображений используются временные директории, создаваемые Testcontainers (или через `@TempDir` в юнит-тестах). Это гарантирует, что файлы не засоряют проект и удаляются после тестов.

Пример из `UserControllerIntegrationTest`:

```java
@Test
void updateUserImage_ShouldReturnOk() throws Exception {
    // ...
    String filename = Paths.get(updated.getImage()).getFileName().toString();
    Path expectedPath = Paths.get(avatarDir).resolve(filename);
    assertThat(expectedPath).exists();
    assertThat(Files.readAllBytes(expectedPath)).isEqualTo(imageContent);
}
```

## Отчёты о тестировании
После выполнения тестов отчёты доступны в `target/surefire-reports/`. Если какие-то тесты упали, можно посмотреть детали в XML-файлах.
Отчет о покрытии тестами доступен в [HTML-формате](https://htmlpreview.github.io/?https://github.com/yagitpa/diplom/blob/main/htmlReport/index.html).

## Непрерывная интеграция (GitHub Actions)
В проекте настроен CI с помощью GitHub Actions (файл `.github/workflows/main.yml`). При каждом пуше в ветку `main` или создании Pull Request запускается сборка и тестирование. В CI также используется Testcontainers, поэтому Docker должен быть доступен на раннере.