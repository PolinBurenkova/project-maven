# project-maven

Учебный проект JavaRush: исполняемый fat-JAR с игрой `RacerGame` на JavaFX и игровом движке `com.javarush:desktop-game-engine:1.0`.

## Требования

- JDK 18.0.1 (`JAVA_HOME` должен указывать на него)
- Apache Maven 3.8+

## Сборка

Движок лежит в `lib/desktop-game-engine.jar` и устанавливается в локальный Maven-репозиторий плагином
`maven-install-plugin` на фазе `validate`. Так как Maven разрешает зависимости проекта раньше фазы
`validate`, на машине, где движок ещё не установлен, один раз выполните:

```bash
mvn validate
```

После этого собирайте проект обычной командой:

```bash
mvn clean install
```

В результате в `target/` появится fat-JAR `project-maven-1.0.jar`, внутри которого в папке `lib/`
лежат все зависимости.

## Запуск

Из командной строки (JAR содержит всё необходимое):

```bash
java -jar target/project-maven-1.0.jar
```

Через Maven:

```bash
mvn javafx:run
```

> JAR содержит платформенно-зависимые библиотеки JavaFX, поэтому собранный на Windows JAR
> рассчитан на Windows с Java 18.
