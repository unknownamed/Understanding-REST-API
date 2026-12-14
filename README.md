# REST API 학습 노트

「그런 REST API로 괜찮은가」 강연을 보며 REST의 제약 조건과 HTTP API 설계를 정리한 학습 노트입니다.

| 제약 | 살펴볼 질문 |
| --- | --- |
| Client–Server | 사용자 인터페이스와 데이터 저장 책임이 분리되어 있는가? |
| Stateless | 요청마다 처리에 필요한 맥락을 전달하는가? |
| Cache | 응답의 캐시 가능 여부를 표현하는가? |
| Uniform Interface | 공통 인터페이스의 제약을 따르는가? |
| Layered System | 구성 요소가 직접 접하는 계층을 통해 통신하는가? |
| Code on Demand | 필요에 따라 실행 코드를 전달하는가? (선택 제약) |

REST는 HTTP 메서드를 CRUD에 대응시키는 방식이 아니라 분산 하이퍼미디어 시스템의 아키텍처 스타일입니다. Uniform Interface에는 자원 식별, 표현을 통한 자원 조작, 자기 서술적 메시지, 애플리케이션 상태를 이끄는 하이퍼미디어(HATEOAS)가 있습니다. 위 표는 [Fielding 논문 5장](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)을 기준으로 정리했습니다.

`REST` · `HTTP`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026-05 (첫 커밋 기준) |
| 형태 | 개인 학습 정리 |

## 노트에서 다룬 내용

- REST의 정의와 웹의 역사 (1991년 웹의 시작, HTTP/1.0, XML-RPC·SOAP, REST)
- REST 제약 조건과 Uniform Interface
- Self-descriptive message와 HATEOAS
- API를 설명할 때 확인할 부분

## 예: 글 하나를 수정하는 요청

게시글 `/posts/7/`에서 주소는 대상 자원을 가리키고, `GET`은 읽기, `PATCH`는 부분 수정을 나타냅니다. 조회 성공, 입력 검증 실패, 이미 삭제된 ID는 응답 상태가 서로 달라야 클라이언트가 구분해 처리할 수 있습니다. 한 걸음 더 나아가 응답을 받은 클라이언트가 다음에 할 수 있는 동작을 표현 속 링크에서 찾을 수 있는지가 Uniform Interface의 질문입니다. 구현 예는 [게시글 요청 처리 코드](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework/blob/main/blog/views.py)에서 볼 수 있습니다.

## 구조

```text
.
├── README.md
├── LEARNING-NOTES.md        강연 시청 노트 원문
├── docs/viewing-notes.md    이전 README
└── images/                  노트에 쓴 그림
```

## 참고

- [「그런 REST API로 괜찮은가」 강연](https://www.youtube.com/watch?v=RP_f5dMoHFc)
- [Fielding의 REST 정의](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)
- 관련 구현 실습: [Django REST Framework APIView](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework) · [ModelViewSet과 Router](https://github.com/unknownamed/Django-REST-Framework-Refactoring) · [Spring Boot 운동 기록 API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot)
