# Two Spring Boot examples

Small Java 17 teaching projects from 2023. One follows an exception through Spring MVC. The other follows a chat message from one browser tab to another.

## Which exception handler wins?

[StatusController](spring-exception-handling/src/main/java/pl/milton/controller/StatusController.java) has a [controller-specific handler](spring-exception-handling/src/main/java/pl/milton/controller/exception/StatusExceptionHandler.java) with higher priority than the [application-wide fallback](spring-exception-handling/src/main/java/pl/milton/controller/exception/ApplicationDefaultExceptionHandler.java). The [MockMvc tests](spring-exception-handling/src/test/java/pl/milton/controller/StatusControllerTest.java) check the status codes and error bodies.

| Request | What happens | HTTP |
| --- | --- | ---: |
| `GET /ok` | The controller returns a status object. | 200 |
| `GET /notFound` | The controller returns an empty response. | 404 |
| `GET /unauthorized` | The local handler catches `IllegalStateException`. | 401 |
| `GET /customException` | The local handler maps `ApiUnstableException` to JSON. | 409 |
| `GET /unhandledException` | The fallback handles the remaining runtime exception. | 500 |

With JDK 17, use the Gradle wrapper from the repository root.

```sh
./gradlew :spring-exception-handling:test
./gradlew :spring-exception-handling:bootRun --args='--server.address=127.0.0.1'
```

In another terminal, try `curl -i http://localhost:8080/customException`. The 401 case demonstrates exception mapping. The application has no login flow.

## How does a message reach both tabs?

Stop the first example before starting the [chat room](portfolio-chat-room/readme.md). They both use port 8080.

```sh
./gradlew :portfolio-chat-room:bootRun --args='--server.address=127.0.0.1'
```

Open [localhost:8080](http://localhost:8080) in two tabs and select **Connect** in each. Enter a name, send a message from one tab and watch it appear in both.

![One tab sends a message to /app/chat. The Spring controller returns it to /topic/general/messages, where both tabs are subscribed.](docs/chat.svg)

These examples are for local study. The chat accepts a display name from the browser and keeps no message history. The HTTP example deliberately returns exception details.
