## 컨트롤러와 설정파일 (Example Controller , Config)
먼저 `EngineIoServer`를 설정하는 클래스 파일을 생성합니다.

`EngineIoServer` 인스턴스를 사용하여 `SocketIoServer`의 새 인스턴스를 만듭니다.

```java
@Configuration
public class ServerConfig {

    @Bean
    public EngineIoServer engineIoServer() {
        EngineIoServer engineIoServer = new EngineIoServer();
        SocketIoServer socketIoServer = new SocketIoServer(engineIoServer);
        return engineIoServer;
    }
}
```

이후 들어오는 HTTP 연결을 처리하기 위한 컨트롤러를 생성하고, HTTP 요청을 받을 때 `EngineIoServer` 클래스의 `handleRequest` 메소드를 호출합니다.

```java
@Controller
public class Controller {
    private final EngineIoServer eEngineIoServer;

    public Controller(EngineIoServer eEngineIoServer) {
        this.eEngineIoServer = eEngineIoServer;
    }

    @RequestMapping(value = "/socket.io/*")
    public void service(HttpServletRequest req, HttpServletResponse res) throws IOException {
        eEngineIoServer.handleRequest(request, response);
    }
}
```

<br>

## 네임스페이스 생성 (Create namespace)

네임스페이스를 만들거나 검색하려면 `SocketIoServer`에서 `namespace` 메소드를 호출합니다.

따라서 설정파일에서 다음과 같이 네임스페이스를 설정합니다.

```java
SocketIoNamespace namespace = socketIoServer.namespace("/");
```

<br>

## 연결 듣기 (Listening for connections)

new connections를 수신하려면 `SocketIoNamespace`의 `connection` 이벤트에 수신기를 연결합니다.

```java
namespace.on("connections", new Emitter.Listener() {
    @Override
    public void call(Object... args) {
        SocketIoSocket socket = (SocketIoSocket) args[0];
        // Do something with socket
    }
});
```

위 코드를 람다식으로 바꾸면 다음과 같습니다.

```java
namespace.on("connections", args -> {
    SocketIoSocket socket = (SocketIoSocket) args[0];
    // Do something with socket
});
```

<br>

## 클라이언트의 메시지 수신 (Listening for message from client)

`SocketIoSocket`에 이벤트 리스너를 연결하여 클라이언트에서 이벤트를 수신합니다.

```java
// Attaching to 'message' event
socket.on("message", args1 -> {
    System.out.println("message : " + Arrays.toString(args1));
    // Arguments from client available in 'args1'
});
```

<br>

## 클라이언트에게 메시지 보내기 (Sending message to client)

`SocketIoSocket` 에서 `send` 메소드를 호출하여 원격 클라이언트에 이벤트를 보냅니다.

```java
// 인수 'bar arg', 1과 함께 'message' 이벤트 보내기
socket.send("message", "bar arg",1);
```

<br>

## 방에 메시지 방송 (Broadcasting message to room)

`SocketIoNamespace`에서 `broadcast` 메소드를 호출하여 모든 원격 클라이언트들에게 이벤트를 방송(broadcast)합니다.

```java
// 'bar arg` 인수가 있는 'message' 이벤트를 'room' 방으로 방송합니다.
namespace.broadcast("room", "message", "bar arg");
```

# 전체 예제 코드

## `SocketServerConfig.java`
```java
@Configuration
public class SocketServerConfig {

    @Bean
    public EngineIoServer engineIoServer() {
        EngineIoServer engineIoServer = new EngineIoServer();
        SocketIoServer socketIoServer = new SocketIoServer(engineIoServer);

        // 네임스페이스 생성
        SocketIoNamespace namespace = socketIoServer.namespace("/");

        // new connections를 수신하기 위해 connection 이벤트 연결
        namespace.on("connection", args -> {
            SocketIoSocket socket = (SocketIoSocket) args[0];

            // "message" 이벤트 연결
            socket.on("message", args1 -> {
                // Arugments from client available in 'args1'
                System.out.println("message : " + Arrays.toString(args1));
            });

            // "message" 이벤트를 'bar arg' 와 1 이라는 인수를 보냄
            socket.send("message", "bar arg", 1);
        });

        // 'bar arg' 인수가 있는 'message' 이벤트를 'room' 방에 방송
        namespace.broadcast("room", "message", "bar arg");

        return engineIoServer;
    }
}
```

<br>

## SocketController

```java
@Controller
public class SocketController {

    private final EngineIoServer mEngineIoServer;

    public SocketController(EngineIoServer mEngineIoServer) {
        this.mEngineIoServer = mEngineIoServer;
    }

    @RequestMapping(value = "/socket.io/*")
    public void connect(HttpServletRequest request, HttpServletResponse response) throws IOException {
        mEngineIoServer.handleRequest(request, response);
    }
}
```

<br>

# 테스트

Socket.IO를 테스트 할 수 있는 사이트로 들어간다. [(링크)](https://www.piesocket.com/socketio-tester)

<img width="550" alt="image" src="https://user-images.githubusercontent.com/80039556/203831822-94a42d21-507c-4256-b59c-9254ef841a61.png">

Spring Boot를 실행시키고 http://localhost:8080 으로 연결을 시도한다.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/80039556/203831857-bc77b799-23a6-42c9-88d2-e55c5e142c7e.png">

연결 성공이 정상적으로 출력되고, 'message' 이벤트로 값은 'bar arg'를 바로 받게된다.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/80039556/203832274-3225736f-d2bc-416c-ad32-278b61a6492d.png">

'message' 이벤트로 'Spring Boot Test'를 보내본다.

<img width="257" alt="image" src="https://user-images.githubusercontent.com/80039556/203832339-02d50788-d99c-4a34-806c-3afd89db1ce2.png">

서버에서 정상적으로 받아서 출력하게 된다.

