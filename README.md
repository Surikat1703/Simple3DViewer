# Simple3DViewer

Учебный проект по компьютерной графике: софтварный 3D-просмотрщик на Java и JavaFX.

## Требования

- JDK 17 или новее
- Maven 3.8+

## Сборка и запуск

```bash
mvn clean test
mvn javafx:run
```

Если плагин JavaFX не настроен, приложение можно запустить из IDE через
`com.cgvsu.Main`.

## Структура

- `com.cgvsu.math` — векторы и матрицы
- `com.cgvsu.model` — модель, полигоны, сцена
- `com.cgvsu.objreader` / `com.cgvsu.objwriter` — чтение и запись OBJ
- `com.cgvsu.render_engine` — камера и программный рендер
- `com.cgvsu` — JavaFX-приложение и контроллер интерфейса

## Ветки

- `main` — стабильные версии
- `dev` — интеграция
- `feature/<role>-<name>` — рабочие ветки

Прямые коммиты в `main` и `dev` не выполняются: изменения попадают туда через
слияние готовых feature-веток после прохождения тестов.
