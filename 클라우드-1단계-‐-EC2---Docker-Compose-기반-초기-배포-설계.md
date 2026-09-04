# 1. KeepGo V1 문제 정의

### → 누구의 어떤 문제를 해결할 것인가

현대 사회에서 사용자들은 YouTube를 통해 많은 콘텐츠를 소비한다. 여기에는 맛집, 카페, 기간 한정 팝업, 전시, 여행지 소개 등 장소·이벤트와 관련된 콘텐츠도 포함된다.

하지만 많은 콘텐츠를 소비하다 보니 이를 다시 확인하지 않고 잊어버리는 경우가 많다.

관심 있는 장소를 기억하고 있더라도 실제 방문으로 이어지는 과정에는 추가적인 노력이 필요하다. 장소를 저장한 경우에도 시간이 지나면 왜 해당 장소를 저장했는지 기억하지 못하는 경우가 있다.

실제 방문하려는 시점에는 다음과 같은 정보도 다시 확인해야 한다.

```
- 영업 여부
- 휴무일
- 위치
- 메뉴
- 이벤트 운영 기간
- 예약 필요 여부
- 현장 방문 가능 여부
```

- 따라서 사용자가 원하는 것은 다음과 같다.

> **선택은 자신의 취향 안에서 하고 싶지만, 탐색·검증·일정 구성은 직접 하고 싶지 않다.**
> 

KeepGo는 이러한 문제를 해결하기 위해 사용자가 SNS에서 보여준 관심을 장소·이벤트 데이터로 정리하고, 이를 실제 외출 일정으로 연결한다.

> **SNS에서 쌓인 사용자의 관심을 실제 외출 일정으로 바꿔주는 서비스**
> 

또는,

> **사용자의 취향과 최근 관심사를 바탕으로 실제 방문 가능한 외출 일정을 추천하는 서비스**
> 

KeepGo의 핵심 가치는 단순히 장소를 저장하는 것이 아니라,

**검색 → 저장 → 정보 확인 → 후보 비교 → 일정 구성**

과정에서 발생하는 사용자의 노력을 줄이는 것이다.

## 2. V1 사용자 정의

### YouTube 콘텐츠 소비 특성

KeepGo V1의 초기 핵심 사용자는 YouTube Shorts를 많이 시청하며 맛집, 카페, 팝업스토어, 전시, 여행지 등에 관심이 많거나 이러한 콘텐츠를 자주 소비하는 20~30대 사용자로 정의한다.

이들은 콘텐츠를 보면서 좋아요와 같은 가벼운 반응은 남기지만, 이후 해당 장소를 다시 검색하거나 별도로 정리하여 실제 방문 일정으로 만드는 데에는 적극적이지 않은 사용자다.

> **즉, 콘텐츠 소비에는 적극적이지만, 이후의 검색·정리·계획에는 상대적으로 낮은 관여도를 보이는 사용자**를 초기 핵심 사용자로 본다.
> 

### → 사용자가 KeepGo에서 원하는 것

사용자는 모든 일정을 직접 구성하고 싶어하지 않는다.

지역, 시간, 테마 등 그날 외출의 방향을 결정하는 조건은 직접 정하되, 이후의 장소 탐색, 후보 비교, 정보 확인, 일정 구성은 서비스가 대신해주기를 기대한다.

따라서 KeepGo의 사용자 경험은 다음과 같은 방향을 가진다.

> **사용자는 방향을 정하고, KeepGo가 실제 외출 일정으로 구성한다.**
> 

사용자는 추천 결과 하나를 그대로 따르기보다는 여러 후보를 비교한 뒤 마음에 드는 장소나 코스를 선택하려는 성향도 가진다.

따라서 사용자는 탐색 노동은 줄이고 싶지만 최종 선택권은 유지하고 싶어한다.

### → 좋아요가 기준인 이유

KeepGo가 좋아요를 초기 입력으로 선택한 이유는 사용자가 이미 자연스럽게 수행하는 행동이고, 별도의 저장·분류 작업을 요구하지 않기 때문이다. KeepGo는 좋아요 전체를 방문 의도로 간주하지 않고, 장소·이벤트 콘텐츠만 선별한 뒤 사용자가 추천 과정에서 제외하거나 수정할 수 있도록 한다.

YouTube 좋아요는 KeepGo의 최종 가치 그 자체라기보다는,

> **사용자의 추가 행동을 최소화하면서 관심 데이터를 확보하기 위한 입력 수단**으로 활용한다.
> 

다만 좋아요는 영상의 출연자, 음악, 편집 등 장소와 무관한 이유로도 남길 수 있다.

따라서 KeepGo는 좋아요 전체를 방문 의도로 간주하지 않고 장소·이벤트 콘텐츠만 선별한 뒤, 사용자가 추천 과정에서 제외하거나 수정할 수 있도록 한다.

### → 왜 사용자들이 KeepGo를 사용할까?

사용자는 좋아요를 다시 정리하거나 장소를 별도로 검색하지 않아도 기존 YouTube 활동을 기반으로 방문 후보와 외출 코스를 받을 수 있기 때문에 KeepGo를 사용한다.

KeepGo는 콘텐츠를 기억하고 다시 찾는 수고 뿐 아니라 장소 정보 확인과 동선 구성까지 줄여준다.

사용자가 원하는 것은 완전히 새로운 장소를 처음부터 찾는 것이 아니라,

> **이전에 자신이 관심을 보였던 장소들 중 현재 상황에 맞는 장소와 일정을 편하게 추천받는 것**이다.
> 

### → 추천에 대한 사용자 기대

사용자가 KeepGo의 추천을 긍정적으로 평가하는 가장 중요한 요소는 자신의 취향이 잘 반영되는 것이다.

반면 다음 정보가 틀릴 경우 서비스에 대한 신뢰가 떨어진다.

- 휴무 정보 - 코스단계에서 거름
- 위치 - 원래 하기로함
- 폐업 여부 -장소검증에서 거름
- 이벤트 방문 방식 -추가 사항

따라서 KeepGo에서 사용자 만족을 만드는 요소와 신뢰를 유지하는 요소를 다음과 같이 볼 수 있다.

- **취향 적합성 → 사용자 만족**
- **사실 정보의 정확성 → 서비스 신뢰**

사용자는 자신의 취향에 맞는 장소를 추천받아야 실제 방문 단계로 넘어가며, 실제 방문 단계에서는 영업 여부, 위치, 이벤트 방문 방식 등의 정보가 정확해야 한다.

### → 예상 사용자 행동

사용자는 YouTube Shorts에는 거의 매일 좋아요를 남길 수 있다.

반면 KeepGo는 매일 사용하는 서비스보다는 친구와의 약속, 데이트 등 실제 외출 계획이 필요한 상황에서 사용할 가능성이 높다.

초기 사용자 행동 가설은 다음과 같다.

- KeepGo 사용 빈도: 주 2~3회
- 주요 사용 시점: 약속 약 이틀 전 저녁
- 한 번의 접속에서 추천을 여러 번 요청
- 여러 추천 후보를 비교한 뒤 마음에 드는 코스를 선택
- 추천 코스를 선택한 후 상세정보 확인
- 실제 이동 단계에서는 Google 지도 링크 등을 통해 외부 지도 서비스 이용

따라서 KeepGo는 사용자가 장시간 머무르는 서비스라기보다,

> **짧은 시간 동안 여러 차례 추천 요청이 집중되는 세션에 가까울 것으로 본다.**
> 

## 3. V1에서 인프라 담당자들이 해결해야 하는 문제

### → 핵심 기능

KeepGo V1의 핵심 사용자 기능은 **챗봇 기반 외출 코스 추천이다.**

YouTube 좋아요 수집, 콘텐츠 분석, 장소·이벤트 구조화는 추천에 사용할 데이터를 구축하기 위한 과정이다.

따라서 인프라에서는 핵심 추천 기능이 정상적으로 서비스될 수 있는 구조를 우선적으로 고려한다.

### → 팀이 운영 가능한 수준 유지

현재 KeepGo는 초기 사용자 약 140명을 대상으로 검증하는 단계이며, 클라우드 담당자 2명이 인프라를 구축하고 운영한다. 

프로젝트 개발 기간은 약 3개월이며, 서비스 핵심 기능에서 외부 API 의존성이 높다.

따라서 V1에서는 높은 확장성을 위한 복잡한 구조보다 직접 이해하고 배포·모니터링·장애 복구를 수행할 수 있는 수준의 인프라를 우선한다.
사용자와 트래픽이 증가하여 현재 구조로 요구사항을 만족하기 어려워질 경우 이후 단계에서 확장 구조를 검토한다.

#### → 외부 API 의존성

KeepGo의 주요 기능은 다음과 같은 외부 API에 의존한다.

- YouTube 관련 API
- 외부 AI API
- 지도/장소 관련 API

따라서 내부 서버의 자원 부족뿐만 아니라 외부 API의 응답 지연, 호출 실패, Rate Limit 등의 문제도 서비스에 영향을 줄 수 있다.

특히 AI 분석 결과가 유실될 경우 다시 분석하는 과정에서 외부 AI API 호출 비용과 처리 시간이 발생한다.

#### → 사전 서비스 특성 정의

- 초기 사용자는 약 140명 규모이다.
- 결제·의료·금융·긴급/비상 서비스가 아니다.
- 일시적인 접속 장애가 즉각적인 금전 손실로 연결되지는 않는다.
- OAuth 정보와 사용자별 분석 결과가 유실되면 재동기화와 사용자 불편이 발생한다.
- YouTube 원본 데이터는 다시 가져올 수 있지만 대화와 추천 기록은 완전히 복원하기 어렵다.
- AI 분석 결과가 유실될 경우 재처리 과정에서 외부 AI API 비용과 시간이 다시 발생한다.

이러한 서비스 특성을 바탕으로 KeepGo V1은 초기 검증 단계의 추천 서비스이므로 완전한 무중단과 다중화는 V1의 최우선 요구사항은 아니라고 판단하였다.

그러나 사용자 연동 정보, 동기화 상태, 분석 결과의 유실은 대규모 재처리와 외부 AI API 비용이 발생하므로 복구 가능성은 상대적으로 중요하다.

#### → 데이터 및 기능 중요도

| 데이터/기능 | 중요 포인트 |
| --- | --- |
| 휴무·위치·폐업·방문방식 | 정확성 최우선 — 틀리면 추천 신뢰 훼손 |
| 사용자 연동 정보·동기화 상태 | 보존/복구 중요 — 유실 시 전체 재동기화 가능 |
| AI 분석 결과 | 보존/복구 중요 — 재분석 비용·시간 발생 |
| 좋아요 동기화 처리 속도 | 즉시성 낮음 — 늦어도 최종 완료되면 됨 |
| 서비스 자체 가용성 | 초기에는 짧은 중단 허용 |

**사용자 플로우**

```
1. YouTube에서 가고 싶은 장소나 콘텐츠를 발견한다.
2. 회원가입 또는 로그인을 완료한다.
3. 챗봇을 통해 여행·데이트·행사 방문 코스를 생성한다.
4. 방문 전 저장한 코스를 다시 확인한다.
5. 실제 여행이나 행사 방문에 활용한다.
첫사용자 포함 평균 대표값을 10분으로 잡는다.
#YouTube에서 영상을 시청하고 좋아요를 누르는 시간은 포함하지 않는다.
#실제 여행이나 행사 방문에 활용은 포함하지 않는다.

예상시간
회원가입·로그인 - 30초 ~ 2분
YouTube 계정 연동 및 동기화 - 30초 ~ 2분
챗봇 대화 - 3분 ~ 5분
챗봇 코스 생성 - 1분 30초 ~ 3분
결과 확인 및 수정 2분 ~ 5분
합계 5분~17분
첫 사용자 : 약 12분
기존 사용자 : 약 8분
```

| Workload | V1 특징 |
| --- | --- |
| 일반 Client HTTP | 낮은 RPS |
| YouTube Sync | 로그인 시 발생, 최초 Sync가 가장 큼 |
| AI 콘텐츠 분석 | Sync 1건이 여러 Shorts 분석으로 증폭 |
| AI 추천 | 호출 빈도는 낮지만 외부 AI 응답 대기 존재 |
| PostgreSQL | Sync는 Write-heavy, 추천은 Read-heavy |

---

```yaml
본 문서는 지금부터 "배포"에 대한 과정을 서술하고 있습니다. 
기술보다는 상황과 서비스에 맞는 과정을 문서에서 정의하고 있습니다.
```

## 4. 클라우드 선택 및 세팅

### On-Premise vs Cloud

**On-Premise** - 조직이 서버, 스토리지, 네트워크, 보안 장비 등을 자체 데이터센터나 사내 서버실에 직접 구축 · 운영하는 방식

- 장점
    - 데이터와 시스템 완전 통제 가능
    - 맞춤형 보안 환경 구성 가능
    - 인터넷 연결 없이도 내부망에서 서비스 가능
- 단점
    - 초기 구축 비용이 매우 높음
    - 유지보수 및 업그레이드에 인력 · 시간 소요
    - 확장성 제한

**Cloud(Off-Premise)** - 사업자가 보유한 데이터센터와 인터넷을 통해 서버, 스토리지, 네트워크 등의 IT자원을 필요한 만큼 빌려 사용하는 방식
AWS, Azure, GCP같은 클라우드 서비스
스타트업이라는 환경에서 2명이 인프라 담당자이기 때문에 초기 구축 비용과 인력 · 시간 소요, 확장성 제한이라는 단점이 모두 안 맞기 때문에 Cloud를 선택하였다.

**하이브리드 클라우드** - 핵심 데이터는 온프레미스(프라이빗 클라우드)에 저장하고, 트래픽이 갑자기 몰리거나 일시적인 작업에는 퍼블릭 클라우드를 활용
→ 위와 같은 이유로 사내 서버를 둘 여유가 없으며 AWS나 GCP같은 클라우드 서비스를 사용할 예정. 또한 서비스 특성상 보안에 취약한 정보가 적어서 따로 고려하지 않음.
Public Cloud의 접근 제어, 암호화 및 네트워크 격리를 통해 보호가 가능한 수준으로 상정

#### 정리하기

> KeepGo는 빠른 V1 검증과 변경이 중요하고, 물리 인프라를 직접 통제해야하는 요구가 없다. On-Premise를 선택하면 서버 구매, 공인 네트워크, 장애, 백업을 소수 인원이 직접 운영해야한다. 따라서 물리 인프라 구축 부담을 줄이고 필요한 자원을 빠르게 변경할 수 있는 Cloud를 선택한다.
> 

### Cloud 선택

- 고려사항
    - 팀의 기존 숙련도
    - 보유 크레딧과 만료일
    - 필요한 서비스 제공 여부
    - 예상 월 비용
    - 외부 API와의 연계
    - 기술 지원과 문서

| 판단 기준 | AWS | GCP | 서비스 기준 |
| --- | --- | --- | --- |
| 팀 숙련도 | 기존 사용 경험 보유 | 처음 사용하는 서비스 |  |
| 추가 학습 필요 | AWS |  |  |
| 현재 크레딧 | $200(6개월) | $300 90일동안 사용 | 둘 다 가능 |
| 필요한 서비스 제공 여부 |  |  |  |
| Compute | EC2 제공 | Compute Engine 제공 | 둘 다 가능 |
| DB | RDS 제공 |  |  |
| MySQL, PostgreSQL 지원 | Cloud SQL 제공 |  |  |
| MySQL, PostgreSQL 지원 | 둘 다 가능 |  |  |
| 외부 API와의 연계 |  |  |  |
| Gemini API | 외부 API로 호출 | Vertex AI, BigQuery | 둘 다 가능 |
|  |  |  | Vertex는 머신러닝 학습 지원이며, BigQuery는 큰데이터 처리 및 분석에서 강점이기에 서비스에는 큰 메리트가 없는 것으로 판단 |
| GoogleMap API | 외부 API로 호출 | 외부 API로 호출 | 둘 다 가능 |
| 기술 지원과 문서 | 최상 | 상 | 둘 다 가능 |

#### 가격 비교

- AWS EC2 t3.medium (2vCPU, 4GB RAM) → 약 $33/월
- GCP e2-mudium (2vCPU, 4GB RAM) → 약 $31/월

비용측면에서는 GCP가 우세하지만 이것을 서비스 확장성과 생태계까지 고려

#### 결론

AWS와 GCP 모두 KeepGo V1의 요구사항을 충족하며, 현재 규모에서는 기능과 비용 차이가 의사결정을 바꿀 만큼 크지 않다. 

따라서 팀의 기존 경험과 학습과 초기 운영 위험을 줄이는 **AWS를 선택해 핵심서비스를 빠르게 출시한다.** 이후 실제 비용과 AI 처리 요구사항이 증가해 다른 클라우드의 이점이 명확해지면 이전 또는 일부 워크로드 분리를 재검토한다.

- 국내 클라우드 플랫폼은 고려 안 하는가? (NAVER, 가비아, 카카오 클라우드)
    - 국내 클라우드 플랫폼도 검토 결과, 모든 후보가 KeepGo V1 운영에 필요한 기본 기능을 제공
    - 동일한 사양을 기준으로 월간 비용을 비교(인스턴스마다 CPU 성능과 과금 방식, 스토리지·네트워크 포함 범위가 다릅니다)
    `카카오 59,040원` - KakaoCloud 서비스 요금
    `네이버 73,630원` - NAVER CLOUD PLATFORM 요금계산기
    (2vCPU, 4GB RAM) 기준

> 따라서 새로운 플랫폼을 학습하고 운영 체계를 검증할 만큼의 명확한 비용적·기술적 이점이 확인되지 않아 V1에서는 AWS를 선택하였다.
> 

### 서비스 규모

> KeepGo V1은 최대 순간 동시 사용자 14명과 약 0.14 burst RPS를 가정하므로 단일 EC2로 시작한다. 다만 핵심 부하는 Client 요청량이 아니라 YouTube Sync로 인해 발생하는 다수의 AI 분석 작업이다. 따라서 Backend 요청과 Worker 작업을 분리해 관찰하고, 실제 작업량과 대기열이 증가할 경우 Worker 분리, SQS, 다중 EC2 및 Auto Scaling을 재검토한다.
> 

## 5. 애플리케이션 구성요소 결정

#### 주요 결정사항

- 사용자 요청 경로는 **Frontend → Backend API → AI FastAPI**로 구성한다.
- Frontend는 AI FastAPI를 직접 호출하지 않는다.
- Backend와 AI는 **동일 PostgreSQL**을 사용한다.
- YouTube Shorts 분석은 일반 HTTP 요청과 분리하여 **AI Worker**가 담당한다.
- 챗봇 및 코스 추천은 사용자가 결과를 기다리는 일반 HTTP 요청이므로 **AI FastAPI**에서 처리한다.
- YouTube, Gemini, Grounding, Map/Place/Route API는 내부 실행 구성요소가 아닌 **외부 의존성**으로 분류한다.
- 분석 대상 수에는 별도의 상한을 두지 않지만, AI Worker의 동시 처리량은 제한한다.
- Gemini API는 요청 1회당 최대 10개 영상을 처리하므로 Worker는 분석 대상을 **최대 10개 단위 Batch**로 구성한다.
- Worker 내부에서는 여러 Batch를 병렬 처리할 수 있으며, 실제병렬 작업 갯수는 Gemini API 제한과 PoC/부하테스트 결과를 기준으로 결정한다

#### Worker 분리 근거

YouTube 동기화 한 번으로 여러 Shorts 분석 작업이 발생하며, 분석 완료까지 사용자가 화면에서 대기할 필요가 없다. 

분석 건수에 별도의 상한을 두지 않기 때문에 최초 동기화 사용자나 좋아요가 많은 사용자의 경우 한 번의 동기화로 대량의 분석 작업이 생성될 수 있다. 따라서 사용자 요청을 처리하는 AI FastAPI와 장시간 콘텐츠 분석을 담당하는 AI Worker를 분리한다.

초기에는 별도 메시지 브로커를 추가하지 않고 PostgreSQL이 서비스 데이터 저장소와 분석 작업 상태 저장소 역할을 함께 수행하는 방식을 사용한다.
이후 다음과 같은 상황이 발생하면 SQS 등의 Queue 도입을 검토한다.

- Worker의 반복적인 작업 조회 및 상태 갱신이 PostgreSQL의 일반 서비스 쿼리에 유의미한 부하를 발생시키는 경우
- Worker를 여러 개로 확장하면서 작업 Claim 및 분배 관리가 복잡해지는 경우
- 재시도, 지연 재처리, 실패 작업 격리 등의 기능을 애플리케이션에서 직접 관리하는 비용이 증가하는 경우
- 분석 작업 규모 증가로 서비스 데이터 저장과 작업 Queue 역할을 하나의 PostgreSQL이 함께 담당하는 것이 부담이 되는 경우

### 고려사항

1. HTTP 요청에서 전부 처리
2. 사용자가 화면을 나가도 분석이 계속되어야 한다는 서비스 요구사항에 맞지않음. 오래걸리는 작업 특성 상 사용자를 화면에 기다리게할 수 없다,
3. FastAPI 내부 Background Task
    1. AI API와 분석 작업이 같은 실행 환경에 묶이기 때문에 대량 분석이 실행되면 추천/챗봇 요청과 자원을 같이 사용한다.
    2. 추천 기능은 우리 서비스의 필수 기능이기 때문에 영향을 받아서는 안된다.
    3. 그래서 작업 복구, 장애 격리, 동시처리 제어 면에서 문제가 있다고 판단했다.
4. **별도 Worker**
    1. 서비스 요구사항에 적절한 대신 운영 복잡도가 증가한다.
    2. 클라우드 인원 2명이 별도로 있는 팀의 특성상 감수 가능한 정도이고, 서비스 요구사항이 더 중요함.

**얻는 것**

- 사용자가 화면을 나가도 분석 지속
- AI API와 장시간 분석의 생명주기 분리
- 동기화 작업 폭증이 추천 API에 미치는 영향 감소
- 실패 작업 상태/재시도 관리 용이
- Worker 동시 실행량을 따로 제한 가능
- 나중에 Worker만 확장 가능

**감수하는 것**

- 프로세스/컨테이너 하나 추가
- 작업 상태 관리 필요
- API ↔ Worker 간 작업 전달 방식 필요
- 배포 및 모니터링 대상 증가

---

## 6. AWS 인프라 선택

#### VPC

V1환경에서 단일 EC2 사용하기 때문에 별도의 Public/Private subnet을 설계하지 않고 Default VPC를 사용한다.

ALB, NAT Gateway, Bastion Host, Auto Scaling Group, 다중 EC2는 우선순위에서 내려간다.

추후 확장에서 퍼블릭 서브넷과 프라이빗 서브넷을 나눠서 배치한다.

#### IAM

Root는 인프라 담당자만 공유하고 팀원별 작업·로그 권한 제공

| 팀원 | 작업 | 권한 |
| --- | --- | --- |
| 클라우드 | 같은 인프라 작업을 실행
root 계정 공유 | `admin` |
| AI , 풀스텍 | IAM 사용자 등록
로그 확인 | `CloudWatchLogsReadOnlyAccess` |

#### 보안그룹

vpc가 디폴트이기 때문에 Public EC2와 RDS 접근 범위를 최소화한다. 

Nginx HTTP 80/HTTPS 443 포트 사용 `0.0.0.0/0` → 모든 사용자 허용

| 보안 그룹 | 프로토콜 | 포트 | 접근 소스 | 용도 |
| --- | --- | --- | --- | --- |
| `keepgo-ec2-sg` | TCP | 80 | `0.0.0.0/0` | HTTP 요청 수신 및 HTTPS 리다이렉트 |
|  | TCP | 443 | `0.0.0.0/0` | HTTPS 서비스 요청 |
|  | TCP | 22 | 관리자 고정 IP만 혀용 | 서버 관리용 SSH |

8080, 8000 같은 Backend/AI Port는 외부에 안열음

keepgo-rds-sg의 5432 포트는 keepgo-ec2-sg에서만 접근할 수 있도록 설정

#### Route53

현재 단일 EC2에 단순 DNS 연결만 필요하다. 

단일 EC2에 빠른 배포를 진행 → DNS 레코드가 적음

Route53은

- AWS에서 DNS를 한번에 관리
- Terraform 등으로 DNS 설정을 자동화해야할때
- 복잡한 Routing 정책이나 Health check가 필요할때

Elastic IP로 주소를 고정하고 Route53으로 호스팅하려고 했으나 가비아로 호스팅을 진행 → DNS는 가비아가 관리하고, Route 53 기반 DNS 관리는 사용하지 않는다.

무료도메인이 아니라 가비아로 진행하는 이유는 서비스차원에서 사용자의 쉬운 이용을 위해서 입니다.

- 사용자가 기억하고 접속하기 쉬움
- Google OAuth 운영 Callback 주소를 안정적으로 유지
- 서비스 신뢰도 확보
- 서버 변경 시에도 사용자에게 동일한 주소 제공
- 비용이 크지않음

!image.png

#### **EC2**

**T3**는 burstable instance

KeepGo V1

- 평상시 트래픽 작음
- 접속이 특정 시간에 몰릴 가능성 있음
- AI 연산 자체는 외부 Gemini 수행
- Worker는 대부분 외부 API I/O 대기
- 지속적으로 CPU 많이 사용하는 서비스가 아님

**`t3.large`**

| 구성 | 초기 Memory Budget | 추정 기준 |
| --- | --- | --- |
| Nginx | 64~128 MiB | 정적 파일 + Reverse Proxy, 낮은 CCU. Nginx의 연결당 메모리 구조가 작음 |
| Spring Boot | 1~1.5 GiB | JVM Heap 외 Metaspace, Code Cache, Thread Stack 등 Non-Heap 필요. Paketo JVM Memory Calculator  참고 |
| FastAPI | 256~512 MiB | 단일 Process, 로컬 모델·영상 적재 없음, 외부 API I/O 중심 |
| AI Worker | 512 MiB~1 GiB | 로컬 모델 없음, concurrency 제한, 외부 API I/O 중심 |
| Host 사용 영역 | 별도 추정 필요 | Linux, Docker, CloudWatch Agent, filesystem cache 등이 실제 사용하는 메모리 |
|  | 3~4 |  |
- 초기 사용자를 기반으로 예상 workload를 산정한 결과 일반 API Peak가 낮고,
- 부하가 큰 AI 분석은 Worker 동시 처리량을 제한할 수 있으며 로컬 AI 모델을 실행하지 않는다.
- Nginx, Backend, AI API, AI Worker, PostgreSQL을 t3.large 한 대에서 처리할 수 있다고 판단하였다.
- 현재 workload를 단일 인스턴스가 수용할 수 있는 상황에서 Application과 DB를 별도 EC2로 분리하면 네트워크, Host, 모니터링 및 DB 서버 관리 대상만 증가하므로, 빠른 MVP 개발 단계에서는 운영 경계를 최소화하는 단일 EC2 구성을 선택한다.
    - 단일 EC2를 빠르게 재구성할 수 있는 동일한 운영 방식으로 통일하기 위해서 컨테이너화
    - Private DB 별도 운영 시 SSM 접속, ECR 이미지 pull, CloudWatch 전송을 위해 NAT Gateway 또는 VPC Endpoint 구성이 추가될 수 있다.
- 대신 Application과 DB의 자원 격리 및 독립 확장이 불가능하고 Host 중단 시 두 구성요소가 함께 영향을 받는 한계를 감수한다.

- **EBS 사이징**
    - EC2의 OS, Docker Image, 로그 저장에 필요. gp3 30GB . 
    이미지 올리다보면 금방 참.배포하면서 이전 이미지 레이어가 누적될 수 있다.  운영 여유를 확보하는것이 좋음
    - 배포 스크립트/CD 과정에서 오래된 이미지 정리 정책 설정
    - 디스크 사용률을 모니터링하고 70~80% 수준에 도달하면 EBS 확장을 검토

#### ACM

단일 EC2환경에서 ALB를 따로 설정하지 않았기 때문에 HTTPS로 처리한다.

하지만 CloudFront를 사용한다면 필요

#### EIP

고정 IP로 세팅한다. EC2를 공개하고 도메인을 연결

- 비용이 같음. 초기 ec2사이징을 바꾸거나 옮길 가능성이 있으므로 하지 않을 이유가 딱히 없음

#### S3

사용자에게 받을 파일이 없으며 프론트측에서도 받을 정적파일이 프로필 사진변경밖에 없다.

#### CloudWatch

인프라담당자말고도 소수 운영 인원이 애플리케이션·워커 로그를 확인해야한다.

#### ECR

ECR은 AWS내에서 제한 없이 안정적인 이미지 제공이 가능하다. 태그 방식을 사용하여서 롤백 기능을 활성화한다. 추후에 ECS, EKS등의 확장성을 위해서 V1에 구축

- 학습비용이 크지않음
- 애플리케이션 이미지를 Private Repository로 관리
- EC2 IAM Role을 사용해 별도 Docker Hub 비밀번호 없이 Image Pull
- AWS 계정 안에서 이미지 접근 권한 통합 관리
- 동일 Region의 ECR과 EC2 사이 데이터 전송 비용 없음
- 배포 Image의 버전과 Rollback 대상 관리
- EC2에 GHCR용 장기 Credential을 별도로 관리하지 않아도 된다.

**태그 방식**

keepgo-backend:<commit-sha>
keepgo-ai:<commit-sha>

식으로 latest 쓰지말기 현재 어떤 코드가 운영 중인지 추적하고 이전 Image로 rollback할 수 있게 하기 위해서

- ECR에서는 Lifecycle Policy를 적용하여 최근 배포 이미지 일부만 유지하고, EC2에서는 배포 과정에서 사용하지 않는 Docker Image를 주기적으로 정리한다. 최근 이미지 일부는 Rollback을 위해 보존한다.

#### ElasticCache

V1환경에서는 사용하지 않음. 캐시가 필요할 규모가 아님

#### ELB

로드밸런서는 단일 EC2 환경에서 필요하지 않음

#### CloudFront

사용하지 않음 → 배포할 정적파일이 적고 글로벌 CDN요구가 없음. 국내에서 활동

- 배포할 정적 파일과 미디어가 적음
- S3 정적 호스팅을 사용하지 않음
- 트래픽 규모가 작음
- 단일 EC2의 Nginx로 충분히 제공 가능
- CDN의 구성 이점보다 운영/비용적 손실이 더 큼

S3도 없음

#### API Gateway

Nginx로 컨테이너 환경에 직접 리버스 프록시를 구축해 라우팅

단일 EC2에서 Nginx가 외부 요청 진입과 Backend, AI API 라우팅을 처리할 수 있으며, 별도의 API 관리 인증 요구가 없다.

#### DB배치 선택

```yaml
은총알은 없다고 생각합니다. 상황의 제약
우연적 복합성 - 문제는 간단하지만 해결하면서 발생하는 불필요한 복잡성
저희 상황에서는 "스타트업", "빠른 배포", "비용"을 뽑을 수 있습니다.

비용을 최우선으로 하는 저희는 RDS를 사용하는 것은 논리적으로 맞지 않습니다.
하지만 2가지 관점에서 보겠습니다.
- RDS의 관리 편의성 -> 클라우드 2명이서 가능하지만 결국 도구/반복작업 
-> 도구로 축소 가능
프로젝트 기간이 약 2개월인 상황에서
두 명의 인프라 담당자가 반복적으로 관리해야 할 별도 운영 대상이 된다고 생각합니다..
```

결론 : 단일 인스턴스에 배치하며 별도의 컨테이너만 운용하는 방식으로 V1에서는 배포한다. 

- 클라우드 인원이 2명으로 모두 인프라에 참여
- 우리의 서비스는 잠깐 멈춘다고 큰일이 있지는 않다
- 최악의 상황인 중복/누락/부분 저장은 결국 애플리케이션 로직 문제
- 지금 빠른 배포가 목적이고 우선사항은 비용

→ 이러한 상황에서 DB는 EBS에 연결하여 운영하는 걸로 한다. DB는 별로의 컨테이너만 두고 같은 인스턴스에 배치한다. 

---

```yaml
이제 AWS 인프라 설계까지 끝났습니다. 
이제 저희는 자연스러운 흐름으로 도커를 활용해 배포를 진행하겠습니다.
도커를 사용하면서 정해야할 것들을 나열하겠습니다.
```

## 7. Docker

AWS 인프라를 구축 후에 빠른 배포를 위해서 도커를 선택

현재 서비스는 Nginx, Frontend, Backend, AI API, Worker로 각자 다른 역할과 실행환경을 가져갑니다. 저희는 스타트업 환경에서 빠르고 편하게 배포하기 위해서 도커 이미지로 패키징을 하여 실행하기로 했습니다. 

지금 서비스의 상황에 맞게 서로 충돌 방지와 롤백 및 재배포의 편의성을 가져가기 위해서 이미지를 나누었습니다.

| 요소 | 이미지 | 컨테이너 |
| --- | --- | --- |
| Nginx, Frontend | keepgo-web | web Container |
| backend | keepgo-back | backend Container |
| Ai API | keepgo-api | ai-api Container |
| Worker | keepgo-worker | ai-worker Container |

```yaml
컨테이너 구성과 무엇을 이미지화할지는 완료하였습니다. 
이제 본격적으로 배포에 있어서 필요한 것은 규칙이라고 생각합니다. 
```

#### **Docker Network — 단일 Network 사용**

단일 EC2의 Docker Compose 기본 Network를 사용하여 Nginx, Backend, AI API, Worker가 Service Name 기반으로 내부 통신한다. 현재 Container 수가 적고 별도의 Network 격리가 필요한 요구사항이 없어 Network를 추가로 분리하지 않는다

**Container 간 통신**

- Nginx → Backend: `http://backend:8080`
- Backend → AI API: `http://ai-api:8000`
- Backend / AI Worker → RDS: RDS Endpoint의 `5432` 포트 사용

외부 진입 — Nginx 단일 진입점

#### Secret 관리

결론 : DB 자격 증명과 외부 서비스 API 키 등 민감 정보를 AWS Secrets

- PostgreSQL 사용자 이름 및 비밀번호
- Google OAuth Client Secret
- Gemini API Key
- JWT 서명 키
- 지도 API Key

```yaml
- 관리 대상이 V1이라 절대적인 비용이 적습니다.
- 이후 다른 분야의 팀원들이 공유하고 운영을 이어받을 가능성도 고려했습니다.
- 무엇보다 AWS의 의존성이 크기 때문에 선택하였습니다.
-> .env파일을 수정하기 위해 담당자가 서버에 접속하지 않아도 됩니다.
-> 시크릿 관리 위치를 하나로 통일
```

EC2 IAM Role을 ECR에 사용할 예정이라  SSM 사용.Secret 관리도 AWS에 통합한다.

V1에서는 자동 Rotation 요구가 없음, 멀티리전 없음, 시크릿 갯수 적음, 하지만 
AWS 문서도 DB Credential, API Key, Token 같은 시크릿에 Secrets Manager 사용을 권장

비용차이는 월 3달러 정도

유출 시 외부 API 비용 발생이나 서비스 장애로 이어질 수 있는 중요 Secret을 관리한다. Parameter Store보다 비용은 발생하지만 Secret 수가 적어 비용 영향이 작고, Secret 관리에 특화된 기능과 향후 Rotation 확장성을 고려하여 Secrets Manager를 사용한다.

### Docker compose 작성

```yaml
도커 이미지를 정했고, 배포에 필요한 규칙들까지 정했습니다. 
저희 서비스에서 도커 컴포즈는 필수 기술은 아닙니다. 
- 하지만, 각각 4개의 컨테이너를 실행해도 서비스는 동작하지만 
KeepGo를 Compose 파일 하나로 실행 조건을 고정하려고 합니다.
```

### 서비스의 현재 상황

```yaml
EC2 1대
- Nginx + React
- Spring Boot Backend
- AI FastAPI
- AI Worker

외부
- RDS PostgreSQL
```

2명의 인프라 담당자가 있기 때문에 같은 방식으로 배포를 하고 싶고, 배포에 있어서 다른 조건들을 가지고 있는 컨테이너들을 한번에 실행하고 싶습니다.

#### compose.yaml

```yaml
- 한 대의 EC2에서 4개의 컨테이너를 실행이 가능하며 외부에서만 Nginx가 공개가능합니다.
그에 따라 Backend와 AI 서비스는 내부 Docker 내부에서만 통신이 가능합니다.
- GitSHA 이미지 태그를 필수 환경변수로 받아 잘못된 버전 배포를 줄입니다.
```

```yaml

name: keepgo-v1

services:
  nginx:
    platform: linux/amd63

    image: "${AWS_ACCOUNT_ID:?export AWS_ACCOUNT_ID first}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-nginx:${NGINX_IMAGE_TAG:?export NGINX_IMAGE_TAG first}"

    init: true

    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    ports:
      - "80:80"
      - "443:443"

    networks:
      - web

    depends_on:
      backend:
        condition: service_healthy

    volumes:
      - "/opt/keepgo/tls:/etc/nginx/tls:ro"

    logging:
      driver: awslogs
      options:
        awslogs-region: "ap-northeast-2"
        awslogs-create-group: "false"
        awslogs-group: "/keepgo/v1/nginx"
        awslogs-stream: "nginx-${NGINX_IMAGE_TAG:?export NGINX_IMAGE_TAG first}"

  backend:
    platform: linux/amd64

    image: "${AWS_ACCOUNT_ID:?export AWS_ACCOUNT_ID first}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-backend:${BACKEND_IMAGE_TAG:?export BACKEND_IMAGE_TAG first}"

    init: true

    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    expose:
      - "8080"

    networks:
      - web
      - service

    environment:
      SPRING_PROFILES_ACTIVE: prod
      AWS_REGION: "ap-northeast-2"
      AWS_DEFAULT_REGION: "ap-northeast-2"
      DB_SECRET_ID: "keepgo/prod/database"
      GOOGLE_OAUTH_SECRET_ID: "keepgo/prod/google-oauth"
      MAPS_SECRET_ID: "keepgo/prod/maps"
      JWT_SECRET_ID: "keepgo/prod/jwt"
      AI_API_BASE_URL: "http://ai-api:8000"

    logging:
      driver: awslogs
      options:
        awslogs-region: "ap-northeast-2"
        awslogs-create-group: "false"
        awslogs-group: "/keepgo/v1/backend"
        awslogs-stream: "backend-${BACKEND_IMAGE_TAG:?export BACKEND_IMAGE_TAG first}"

  ai-api:
    platform: linux/amd64

    image: "${AWS_ACCOUNT_ID:?export AWS_ACCOUNT_ID first}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-ai:${AI_IMAGE_TAG:?export AI_IMAGE_TAG first}"

    command: uvicorn app.main:app --host 0.0.0.0 --port 8000

    init: true

    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    expose:
      - "8000"

    networks:
      - service

    environment:
      AWS_REGION: "ap-northeast-2"
      AWS_DEFAULT_REGION: "ap-northeast-2"
      DB_SECRET_ID: "keepgo/prod/database"
      GEMINI_SECRET_ID: "keepgo/prod/gemini"
      MAPS_SECRET_ID: "keepgo/prod/maps"

    logging:
      driver: awslogs
      options:
        awslogs-region: "ap-northeast-2"
        awslogs-create-group: "false"
        awslogs-group: "/keepgo/v1/ai-api"
        awslogs-stream: "ai-api-${AI_IMAGE_TAG:?export AI_IMAGE_TAG first}"

  ai-worker:
    platform: linux/amd64

    image: "${AWS_ACCOUNT_ID:?export AWS_ACCOUNT_ID first}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-ai:${AI_IMAGE_TAG:?export AI_IMAGE_TAG first}"

    command: python -m app.worker

    init: true

    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    networks:
      - service

    environment:
      AWS_REGION: "ap-northeast-2"
      AWS_DEFAULT_REGION: "ap-northeast-2"
      DB_SECRET_ID: "keepgo/prod/database"
      GEMINI_SECRET_ID: "keepgo/prod/gemini"
      MAPS_SECRET_ID: "keepgo/prod/maps"
      WORKER_BATCH_SIZE: "10"
      WORKER_CONCURRENCY: "1"

    stop_grace_period: 60s

    logging:
      driver: awslogs
      options:
        awslogs-region: "ap-northeast-2"
        awslogs-create-group: "false"
        awslogs-group: "/keepgo/v1/ai-worker"
        awslogs-stream: "ai-worker-${AI_IMAGE_TAG:?export AI_IMAGE_TAG first}"

networks:
  web:
    name: keepgo-web
    driver: bridge

  service:
    name: keepgo-service
    driver: bridge
```

### 장점 및 한계점

```smalltalk
저희 KeepGo V1은 EC2 1대와 RDS로 분리한 구조입니다.
또한, Docker Compose로 애플리케이션을 운영하고 있습니다.
```

- 장점
1. 구조가 단순하다는 장점
    - 스타트업 환경에서 다른 팀원들도 쉽게 이해할 수 있고 배포, 장애 확인, 비용 부분에서 추적이 쉽다고 생각합니다.
2. 초기 비용이 낮음
    - ALB, EKS, 다중 EC2 등을 최대한 고려하지 않아 고정적으로 나가는 지출이 적어 비용적인 측면에서 이점이 있다고 생각합니다.
3. RDS를 미리 사용하여서 얻는 편의성
    - V1부터 적용함으로써 얻는 편의성을 챙기고 V2, V3를 대비하여서 팀 프로젝트의 규모와 환경의 변화에서 확장성을 미리 챙겼다는 이점이 있습니다.
4. 컨테이너별 실행 단위 분리
    - 각 구성 컨테이너를 각각 시작 · 중지 · 재배포할 수 있습니다.
5. Secret을 이미지에서 분리
    - DB 비밀번호와 API Key등을 이미지와 Compose파일에 조회할 수 있게 하지 않고 Secret Manager에서 조회하기 때문에 최소한의 보안을 챙겼습니다.
- 한계

```smalltalk
구조적인 요소 및 확장성과 서비스의 규모가 커졌을 때의 한계로 정의하였습니다. 
```

1. 가장 중요한 한계는 단일 EC2라고 생각합니다.
    - EC2 장애나 재부팅이 발생하면 전체로 퍼지는 구조라서 만일 장애가 발생한다면 모두 중단이 됩니다. 물론 저희 서비스에서 잠깐의 중단은 수용하기로 하였지만 기본적인 서비스 측면에서 큰 취약점이라고 생각합니다.
    - 이것은 배포 후에 모니터링을 해봐야 알 수 있는 가정이지만 저희 서비스가 규모가 커졌을때, 단일 EC2에 AI Worker가 생각보다 자원할당을 많이 하여서 서비스 간 자원 경합을 생각해봐야할 것 같습니다.
2. 자동 수평 확장 불가
    - 저희 서비스가 배포 후에 규모가 커졌을 때, 혹은 어떠한 이벤트로 사용자가 많아 트래픽이 몰렸을 때 컨테이너와 EC2가 수평확장이 불가능 한 것도 한계라고 생각됩니다.
3. Single-AZ RDS 
    - 비용과 편리성 사이의 저울질 결과가 Single-AZ입니다. 저희 서비스에서 발생 가능성이 있는 풀스텍 팀원들의 실수가 발생하였을 때 DB를 사용하는 모든 기능이 중단될 가능성이 있습니다.
4. Default VPC와 Public EC2
    - 인터넷에 직접 노출된 EC2로 운영합니다. 이것은 명확하게 네트워크 격리와 추후 저희 서비스의 확장성에 있어서 한계라고 생각됩니다.

## 아키텍처

- 오늘 시간이 적게 주어져 아키텍처는 간단하게 그려 구성만 확인하고 2단계 방향성을 피드백받기 위해 그 다음 내용 부터 작성하였습니다. 차후 수정하겠습니다.
- 컨테이너 경계, 보안그룹 추가하면 될까요?

```
                          User
                            │
                         HTTPS
                            │
                      Gabia DNS
                            │
                           EIP
                            │
                 ┌──── Internet Gateway ────┐
                 │                          │
┌──────────────────── AWS Cloud ──────────────────────┐
│ Region: ap-northeast-2                              │
│                                                     │
│  ┌──────────────── Default VPC ──────────────────┐  │
│  │                                               │  │
│  │       ┌──────────── EC2 ──────────────┐       │  │
│  │       │                               │       │  │
│  │       │       Docker Compose          │       │  │
│  │       │                               │       │  │
│  │       │ Nginx + React                 │       │  │
│  │       │       │                       │       │  │
│  │       │       ▼                       │       │  │
│  │       │ Spring Boot Backend           │       │  │
│  │       │       │                       │       │  │
│  │       │       ▼                       │       │  │
│  │       │ AI FastAPI                    │       │  │
│  │       │                               │       │  │
│  │       │ AI Worker                     │       │  │
│  │       └──────┬───────────┬────────────┘       │  │
│  │              │           │                    │  │
│  │              └─────┬─────┘                    │  │
│  │                    │ 5432                     │  │
│  │                    ▼                          │  │
│  │        ┌─────────────────────────┐            │  │
│  │        │ Amazon RDS PostgreSQL   │            │  │
│  │        │ Service Data            │            │  │
│  │        │                         │            │  │
│  │        └─────────────────────────┘            │  │
│  │                                               │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│ ECR              Secrets Manager       CloudWatch   │
└─────────────────────────────────────────────────────┘

           │                           │
           ▼                           ▼

      Google / YouTube          Gemini / Map APIs
```