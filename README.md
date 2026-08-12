# demo — Hello Spring Boot

스프링 부트로 만든 아주 간단한 GET 요청 서버입니다.
`/hello` 로 GET 요청을 보내면 문자열 한 줄을 돌려줍니다.

## 요구 사항

- JDK 21
- Gradle은 설치할 필요 없습니다 (Gradle Wrapper 포함, 9.5.1)

## 실행 방법

프로젝트 루트에서:

```bash
# Windows
gradlew.bat bootRun

# macOS / Linux
./gradlew bootRun
```

서버가 뜨면 기본 포트 8080에서 대기합니다.

## 요청해 보기

브라우저에서 <http://localhost:8080/hello> 를 열거나, 터미널에서:

```bash
curl http://localhost:8080/hello
```

응답:

```
Hello, Spring Boot!
```

## API

| 메서드 | 경로     | 응답                    |
| ------ | -------- | ----------------------- |
| GET    | `/hello` | `Hello, Spring Boot!`   |

## 프로젝트 구조

```
src/main/java/com/example/demo/
├── DemoApplication.java   # 스프링 부트 시작점 (main)
└── HelloController.java   # GET /hello 를 처리하는 컨트롤러
src/main/resources/
└── application.properties # 애플리케이션 설정
```

## 기술 스택

- Spring Boot 4.1.0 (spring-boot-starter-webmvc)
- Java 21
- Gradle (Wrapper)
