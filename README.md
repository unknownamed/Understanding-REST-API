<a id="project-overview-added"></a>

[프로젝트 안내](#project-overview-added) · [기존 README 전체 내용](#original-readme-preserved)

# Understanding REST API

**REST의 제약 조건과 HTTP API 설계를 공부하며 정리한 학습 노트입니다.**

[「그런 REST API로 괜찮은가」 강연](https://www.youtube.com/watch?v=RP_f5dMoHFc)을 보며 작성한 원본 기록과, 읽기 전에 확인할 핵심 개념을 함께 제공합니다.

[강연 시청 노트 전체](#original-readme-preserved) · [Fielding의 REST 정의](https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm)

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

---

<a id="original-readme-preserved"></a>

## 기존 README 전체 내용

# 진정한 REST API를 알아보자

**유튜브 영상 “그런 REST API로 괜찮은가” 를 보고 알게된 내용을 정리하였다.**

[https://www.youtube.com/watch?v=RP_f5dMoHFc](https://www.youtube.com/watch?v=RP_f5dMoHFc) 

### REST가 무엇일까?

REpresentational State Transfer(표현 상태 전이?)의 약자, interoperability 상호의존성(하위 호환성)을 제공하는 방법

### 역사

1. 1991 : WEB의 시작
    
    어떻게 Internet을 활용해 정보를 공유할것인가? 
    
    → HTML로 표현한 문서를 URL을 통해서 식별하고 이를 HTTP(통신 규칙)을 통해서 보내자
    
2. 1994 - 1996 :  HTTP/1.0 Roy T. Fielding이 개발 
    
    HTTP를 WEB에 현재 맞춰서 만들었는데(의존성) 현재의 WEB에 맞춰 규칙을 깨지 않고 개선시킬까?
    
    → HTTP Object Model = REST(1988 Roy T. Fielding의 박사 논문으로써 발표)
    
3. 1988 : XML-RPC(마이크로소프트가 발표) → 향후 SOAP이 됨
4. 2004 : flickr라는 회사 → SOAP형태의 API와 REST 형태의 API 둘다 만들어서 공개

### 왜 REST가 많이 쓰일까?

SOAP 어려워 보임 vs REST 쉬워 보임 → REST의 인기(사용률) 증가

하지만…

REST 표준이 되나 싶었는데 

CMIS의 등장

```jsx
2008 CMIS(CMS를 위한 표준, 여러 회사 참여, REST binding 지원)
```

→ REST를 만든 제작자가 CMIS는 REST가 아니다라고 발언

→ REST API는 반드시 Hypertext-driven이여야 한다고 밝힘

→ REST API는 versioning(고치지 마라 그대로 좋다?) 하지않는게 최고라고 함

### 논문에 기재된 REST의 정의

```jsx
분산 하이퍼미디어 시스템(웹과 같은)을 위한 아키텍쳐 스타일
```

아키텍쳐 스타일 = 제약 조건들의 집합

→ 제약 조건들을 모두 지켜야 REST를 따른다고 할 수 있음

REST 구성 스타일

1. client-server
2. stateless
3. cache
4. uniform interface
5. layered system
6. code-on-demand(옵션임)

현대의 REST API의 경우 → HTTP(TCP?말하는건가?) 규칙만 따라가도 대부분 지켜짐

참고

```jsx
code-on-demand?
서버가 클라이언트에게 코드를 보내면 사용자는 그 코드를 바로 실행가능해야한다(JavaScript를 말하는것임 → 웹에서 실행되는 프로그래밍 언어?)
```

uniform interface의 제약조건

현대의 REST API가 지켜지는 부분

1. identification of resources(URL을 통해 식별가능해야함)
2. manipulation of resources through representations(HTTP메세지에 CRUD를 한다것을 담아서 메세지를 전송하면된다)

현대의 REST API가 안지켜지는 부분

1. self-descriptive message
    
    메세지가 자기를 표현(GET/HTTP/1.1 → 목적지가 없네? 스스로를 표현에 위배됨)
    
2. hateos 
    
    애플리케이션의 상태가 항상 Hyper link를 통해서 전이(바뀜?)가 되어야함 → 이미 link헤더가 표준으로 나와있어야함
    

![image.png](images/image.png)

현대의 REST API가 안지켜지는 부분이 충족된다면? 

메세지만으로도 메세지 안에 기재된 정보들을 타고 타고 얻어서 메세지의 내용만 보고 무슨내용인지 온전히 알수있다면 → 진정한 의미에서 REST가 지켜진다고 하는 것 같다.

### uniform interface가 필요한 이유

→ 독립적 진화(서버와 클라이언트가 각각 업데이트됨)를 위해서 이다. 

→ 서버의 기능이 변경되어도 클라이언트를 업데이트 할 필요가 없다(??왜지) 

→ 실제 예시 웹에서도 이러한 규칙을 지키니 옛날것 내 업데이트안된 브라우저, 예전 HTTP버전, 예전 HTML버전 다 동작은 됨

→ 하위 호환성(상호운용성 interoperability)을 지키기 위해 명세서를 개정하는데 매우 오랜 시간과 노력이 들어감

### REST → 웹의 독립적 진화에 영향을 줌(HTTP와 URI에 영향)

1. Host 헤더 추가(목적지?)
2. 길이 제한 명시 방법(표시 스타일? 414 URI Too Long)
3. URI에서 리소스의 정의가 추상적으로 변경
4. HTTP/1.1 명세 최신판에 REST언급 들어가있음
5. 사실 HTTP제작자와 URI제작자가 같은 사람임(제작자 중 한명)

**REST는 성공했다!!**

### 하지만 REST API는 성공했나?

제작자는 현재의 REST API가 REST를 잘 안지킨다고 생각 

모든 웹에서 동작되는 API들이 꼭 REST API여야함? 

 REST 제작자는 아니라고함(시스템 전체 통제가능 or 진화 관심없으면 (업그레이드 관심없음) 괜찮다) → 제작자는 현재 사용되는 REST API를 이런 단어말고 다른 단어를 써줬으면함(진짜 REST API아니다 라고 주장)

### 진짜 REST를 만족하는 진정한 REST API를 만들수 있을까?

HTML은 진정한 REST API를 만드는데 걸림돌이 되지 않는다. 

HTML 명세서가 존재(self-description 만족)하며,  HTML의 a(anchor)태그가 상태전이를 담당해준다(hateos 만족)

Json은 문법은 무슨 의미인지 파악가능 

하지만, 값이 무슨 의미를 가지는지 실제로 알수가 없음(불완전)

→ 필수적으로 api 명세서 필요, 상태 전이가 존재하지않음(json은 링크가 없음)

![image.png](images/image%201.png)

![image.png](images/image%202.png)

### self-descriptive와 hateos가 독립적 진화에 도움되는 이유

1. self-descriptive의 경우
    
    언제든 메세지만 존재하면 해석가능함
    
2. hateoas
    
    애플리케이션 상태전이의 latebinding(링크가 동적 변경가능?→ 그때 그때 상황따라 바뀜?, 진짜 페이지 들어가봐야 링크 뭐있는지 안다(약간 나무위키 하위문서 느낌인가))
    

### 실제 self-descriptive를 만족 시키는 방법

1. Media type → IANA(모든 미디어 타입이 등록되어 있는 문서? 사이트?)
    
    단점 
    
    1. 매번 정의 해주어야함(없다면?)
    
    ![image.png](images/image%203.png)
    
2. Profile을 이용하는 방법 ←링크를 걸어서 명세서를 연결한다.
    
    단점 
    
    1. 클라이언트가 RFC 문서(프로토콜들이 정의된 문서?)에 정의된 Link 헤더와 Profile을 이해해야함
    
    1. content negotiation이 불가함??

hateoas를 만족 시키는 방법

1. data로써 link를 넣기
    
    단점 : 어딘가(media type이나 profile)에는 link에 대해서 정의 해주어야함 or 기존 명세서들 활용 → 기존 API를 내가 현재 사용 목적에 맞게 변경을 해주는것이 필요?(정확하지 않음)
    

참고 → URI란? 

```jsx
URI(Uniform Resource Identifier) : 인터넷상의 정보, 서비스, 파일 등 다양한 자원을 고유(유일성 보장)하게 식별하는 표준 형식, URL과 URN을 포괄하는 개념

URL(Uniform Resource Locator) : 웹 자원의 위치(Address)→ 파일 경로가 바뀌면 바뀜

URN(Uniform Resource Name) : 자원의 고유 이름(Name) → 제품의 시리얼 번호? 나의 주민등록번호? 같은것 (파일의 경로에 따라 바뀌지 않음 → 이름이니깐)

```