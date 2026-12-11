# Library App

사용자 등록부터 도서 대출·반납까지 구현한 Spring Boot 학습 프로젝트입니다. Spring MVC로 API를 제공하고 Spring Data JPA로 사용자, 도서, 대출 이력을 관리합니다.

## 실행

Java 21이 필요합니다. `local` 프로필은 별도 DB 설치 없이 인메모리 H2를 사용합니다. 데이터는 서버를 재시작하면 초기화됩니다.

```sh
bash gradlew bootRun --args='--spring.profiles.active=local'
```

브라우저에서 [도서 관리 화면](http://localhost:8080/v1/index.html)을 열거나 API로 바로 요청할 수 있습니다.

## API로 대출·반납 따라 하기

로컬 서버를 켠 상태에서 아래 요청을 순서대로 실행합니다.

```sh
curl -fsS http://localhost:8080/user -H 'Content-Type: application/json' \
  -d '{"name":"독자","age":20}'
curl -fsS http://localhost:8080/book -H 'Content-Type: application/json' \
  -d '{"name":"샘플 도서"}'
curl -fsS http://localhost:8080/book/loan -H 'Content-Type: application/json' \
  -d '{"userName":"독자","bookName":"샘플 도서"}'
curl -fsS -X PUT http://localhost:8080/book/return -H 'Content-Type: application/json' \
  -d '{"userName":"독자","bookName":"샘플 도서"}'
```

## 주요 API

| 메서드 | 경로 | 기능 |
| --- | --- | --- |
| GET / POST / PUT / DELETE | `/user` | 사용자 조회·등록·수정·삭제 |
| POST | `/book` | 도서 등록 |
| POST | `/book/loan` | 도서 대출 |
| PUT | `/book/return` | 도서 반납 |

[컨트롤러](src/main/java/com/group/libraryapp/controller)에서 API를, [서비스](src/main/java/com/group/libraryapp/service)에서 대출·반납 규칙을 확인할 수 있습니다. 계산기와 과일 재고 API도 연습용으로 포함되어 있습니다.
