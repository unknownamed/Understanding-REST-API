# REST API 학습 노트

**REST의 제약 조건과 HTTP API 설계를 공부하며 정리한 학습 노트입니다.**

[「그런 REST API로 괜찮은가」 강연](https://www.youtube.com/watch?v=RP_f5dMoHFc)을 보며 작성한 원본 기록과, 읽기 전에 확인할 핵심 개념을 함께 제공합니다.

[강연 시청 노트 전체](LEARNING-NOTES.md) · [Fielding의 REST 정의](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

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

## 글 하나를 수정하는 요청으로 읽는 REST

게시글 `/posts/7/`을 예로 들면, 주소는 대상 자원을 가리키고 `GET`과 `PATCH`는 각각 읽기와 부분 수정을 나타냅니다. 한 글을 조회하는 데 성공한 경우, 입력 검증에서 실패한 경우, 이미 삭제한 ID를 찾는 경우는 호출한 클라이언트가 서로 다르게 처리해야 합니다. 같은 JSON 형식을 쓰더라도 응답 상태와 표현에 담긴 정보가 중요한 이유입니다.

이 노트의 주제인 **균일한 인터페이스**를 살펴보려면 한 단계 더 질문할 수 있습니다. 응답을 받은 클라이언트가 다음에 가능한 동작을 표현 속 링크나 제어 정보에서 발견할 수 있는지, 아니면 모든 경로를 사전에 알고 있어야 하는지입니다. 구현 실습의 CRUD 예시는 주소·메서드·응답을 읽는 데 쓰고, REST 제약의 의미는 강연 노트와 원전에서 확인할 수 있습니다. [강연 학습 기록](LEARNING-NOTES.md) · [실제 게시글 요청 처리](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework/blob/main/blog/views.py)

## 관련 구현 실습

- [Django REST Framework APIView](https://github.com/unknownamed/Simplifying-code-with-Django-REST-Framework)
- [ModelViewSet과 Router 리팩터링](https://github.com/unknownamed/Django-REST-Framework-Refactoring)
- [Spring Boot 운동 기록 API](https://github.com/unknownamed/Implementing-a-simple-REST-API-with-Spring-Boot)
