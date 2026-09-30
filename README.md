# Understanding REST API

**REST의 제약 조건과 HTTP API 설계를 공부하며 정리한 학습 노트입니다.**

[「그런 REST API로 괜찮은가」 강연](https://www.youtube.com/watch?v=RP_f5dMoHFc)을 보며 작성한 원본 기록과, 읽기 전에 확인할 핵심 개념을 함께 제공합니다.

[강연 시청 노트 전체](docs/viewing-notes.md) · [Fielding의 REST 정의](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

## 핵심 개념

REST는 분산 하이퍼미디어 시스템의 **아키텍처 스타일**입니다. HTTP 메서드를 CRUD에 대응시키거나 JSON을 반환하는 것만으로 모든 제약을 충족했다고 판단할 수는 없습니다.

| 제약 | 살펴볼 질문 |
| --- | --- |
| Client–Server | 사용자 인터페이스와 데이터 저장 책임이 분리되어 있는가? |
| Stateless | 요청마다 처리에 필요한 맥락을 전달하는가? |
| Cache | 응답의 캐시 가능 여부를 표현하는가? |
| Uniform Interface | 공통 인터페이스의 제약을 따르는가? |
| Layered System | 구성 요소가 직접 접하는 계층을 통해 통신하는가? |
| Code on Demand | 필요에 따라 실행 코드를 전달하는가? (선택 제약) |

Uniform Interface에는 자원 식별, 표현을 통한 자원 조작, 자기 서술적 메시지, 애플리케이션 상태를 이끄는 하이퍼미디어라는 네 가지 제약이 있습니다. 위 요약은 [Fielding 논문 5장](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)을 기준으로 정리했습니다.

## 노트에서 다룬 내용

- 웹과 REST의 관계
- REST 제약 조건과 Uniform Interface
- Self-descriptive messages와 HATEOAS
- API를 설명할 때 확인해야 할 부분

원본 시청 노트에는 당시 이해한 설명과 그림이 남아 있습니다. 개념을 다시 확인할 때는 논문의 정의와 함께 읽습니다.

## 관련 구현 실습

- [Django REST Framework APIView](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework)
- [ModelViewSet과 Router 리팩터링](https://github.com/unknownamed/Django-REST-Framework-Refactoring)
- [Spring Boot 운동 기록 API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot)
