# WebSocket chat room

Open two tabs and follow a message through Spring’s in-memory broker. [Run the example](../README.md#how-does-a-message-reach-both-tabs) with JDK 17 and the Gradle wrapper.

1. [The browser](src/main/resources/static/app.js) connects to `/chat-room-websocket` using SockJS and subscribes to `/topic/general/messages`.
2. Sending a message publishes a STOMP frame to `/app/chat`. [WebSocketConfig](src/main/java/com/milton/chat/config/WebSocketConfig.java) routes the `/app` prefix to application code.
3. [ChatController](src/main/java/com/milton/chat/controller/ChatController.java) returns the message to the topic. Each connected client renders the author and content as text.

This example accompanied my Polish article *Portfolio Juniora – interaktywny chat*.
