## 장애 대응 시나리오(Fault Injection) 설계 및 테스트

<aside>
💡

**카오스 엔지니어링이란?**

카오스 엔지니어링(Chaos Engineering)이란 분산 컴퓨터 시스템이 예상치 못한 스트레스를 견딜 수 있는지 테스트하는 과정을 말합니다.

</aside>

- 가설을 세우고 통제된 범위에서 장애를 넣는 실험

#### 왜 쓰나요?

> **하나의 네트워크 혹은 공유된 자원으로 묶여 있는 시스템을 분산 시스템**이라고 부르는데, **복잡한 분산 시스템에서는 예상하지 못하는 에러가 종종 발생**하며, 이러한 에러가 발생했을 때, 대처하기 매우 까다롭습니다.
> 

→ 카오스 엔지니어링은 이런 복잡한 분산 시스템에서 에러가 발생하는 부분을 찾는데 매우 유용합니다.

#### 일반 스트레스 테스트와 카오스 엔지니어링의 차이는 무엇인가요?

> 스트레스 테스트는 한 번에 하나 혹은 전체의 컴포넌트를 테스트하고 수정하며, 의도한 방향으로 시스템이 잘 동작하는지를 확인합니다.
> 

→ 반면, 카오스 엔지니어링은 일어날 가능성이 희박하거나, 불분명한 이슈를 찾습니다. 즉, 시스템에 대해 지금까지 알지 못했던 새로운 지식을 얻는 것이 목적입니다.

## 1. 카오스 엔지니어링의 단계

#### (1) 베이스라인 설정

시스템의 정상 상태(steady state)를 정의하는 단계입니다. 일반적인 동작 상태를 정의하고 여기서 벗어나는 상황을 파악해야 합니다.

#### (2) 가설 설정

여러 가지 가능성이 있는 약점들을 생각해 보고, 이를 통해서 가설을 설정하는 단계입니다. 가장 대표적으로, 매우 큰 트래픽 스파이크가 발생할 때, 서버에 어떤 문제가 생길지 생각해 보고, 가설을 세워볼 수 있습니다.

#### (3) 테스트

가설에서 만든 상황을 실제로 테스트하는 단계입니다. 테스트 단계에서 발생하는 문제를 파악하면, 시스템이 가지고 있는 약점을 파악할 수 있습니다.

#### (4) 평가

가설과 실제 테스트 결과를 비교하고, 개선사항을 찾는 단계입니다.

## 2. 피터 도이치의 분산 시스템 8가지 오류

- 분산 시스템을 처음 설계하거나 다루는 엔지니어들이 무의식적으로 저지르기 쉬운 8가지 잘못된 가정(착각)을 의미합니다.

#### (1) 네트워크는 항상 신뢰할 수 있다

> 네트워크는 언제든 장애가 발생하거나 패킷이 손실될 수 있습니다.
> 
- Backend에서 AI API를 호출했지만 연결이 끊김

#### (2) 네트워크 지연은 0이다

> 다른 서버와 통신하면 반드시 일정한 지연이 발생합니다.
> 
- Backend → Redis → RDS → AI API 호출이 누적되면서 응답 지연이 발생

#### (3) 네트워크 대역폭은 무한하다

> 네트워크에서 단위 시간당 전송할 수 있는 데이터양에는 한계가 있습니다.
> 
- 대용량 이미지나 JSON 데이터를 계속 전송하면 네트워크 병목 발생

#### (4) 네트워크는 안전하다

> 내부 네트워크라도 무조건 신뢰할 수 없습니다.
> 
- ECS 내부 통신이나 DB 접근 경로에서 인증·권한 설정이 부족하면 침해 위험 발생

#### (5) 네트워크 토폴로지는 변하지 않는다

> 서버의 위치, IP, 연결 관계는 언제든 변할 수 있습니다.
> 
- ECS Task 재생성으로 Private IP가 변경될 수 있음

#### (6) 관리자는 한 명이다

> 분산 시스템은 여러 팀이나 조직이 관리할 수 있습니다.
> 
- Backend, Cloud, AI, 외부 API까지 관리 정책이 서로 다름

#### (7) 데이터 전송 비용은 0이다

> 네트워크 통신에는 금전적 비용뿐 아니라 CPU, 메모리, 처리 시간 등의 비용이 발생합니다.
> 
- AWS NAT Gateway를 통한 데이터 전송으로 추가 요금 발생

#### (8) 네트워크는 동질적이다

> 모든 시스템이 동일한 환경, 프로토콜, 데이터 형식을 사용하지는 않습니다.
> 
- Java Spring Boot와 Python FastAPI가 서로 다른 데이터 타입과 처리 방식을 사용

## 3. AWS FIS(AWS Fault Injection Service)

- AWS 워크로드에서 오류 주입 실험을 수행할 수 있는 관리형 서비스입니다.

> 오류 주입은 카오스 엔지니어링의 원칙을 기반으로 합니다. 애플리케이션이 어떻게 반응하는지 관찰할 수 있도록 방해 이벤트를 생성하여 애플리케이션에 스트레스를 줍니다. 그런 다음 이 정보를 사용하여 애플리케이션이 예상대로 작동하도록 애플리케이션의 성능과 복원력을 개선할 수 있습니다.
> 

→ AWS FIS는 중단을 발생시키는 템플릿과 특정 조건이 충족되는 경우 실험을 자동으로 롤백하거나 중지하는 등 프로덕션 환경에서 실험을 실행하는 데 필요한 제어 및 가드레일을 제공합니다.

### 3.1 AWS FIS 개념

- AWS FIS를 사용하려면 AWS 리소스에서 실험을 실행하여 장애 조건에서 애플리케이션 또는 시스템이 작동하는 방식에 대한 이론을 테스트합니다. 실험을 실행하려면 먼저 실험 템플릿이 필요합니다. 여기서 실험 템플릿은 실험의 청사진입니다.

#### 작업

작업은 AWS FIS가 실험 중에 리소스에 대해 AWS 수행하는 활동입니다. 미리 구성된 작업 세트를 사용합니다. 각 작업은 실험 중 지정된 기간 동안 또는 실험을 중지할 때까지 실행됩니다. 작업은 순차적을 또는 동시에 (병렬) 실행할 수 있습니다.

#### 대상

대상은 AWS FIS가 실험 중에 작업을 수행하는 하나 이상의 AWS 리소스입니다. 특정 리소스를 선택하거나 태그 또는 상태와 같은 특정 기준에 따라 리소스 그룹을 선택할 수 있습니다.

#### 중지 조건

AWS FIS는 AWS 워크로드에서 실험을 안전하게 실행하는 데 필요한 제어 및 가드레일을 제공합니다. 중지 조건은 Amazon CloudWatch 경보로 정의한 임계값에 도달할 경우 실험을 중지하는 메커니즘입니다. 실험이 실행되는 동안 중지 조건이 트리거되면 AWS FIS는 실험을 중지합니다.

https://docs.aws.amazon.com/ko_kr/fis/latest/userguide/what-is.html#concepts

### 3.2 FIS 정의 및 실험 과정

!image.png

#### 1. Target(대상)

어떤 리소스에 장애를 발생시킬 것인가?

#### 2. Action(동작)

어떤 장애를 발생시킬 것인가?

#### 3. Stop Condition(중단 조건)

어떤 상황에서 실험을 중단할 것인가?

#### 4. Experiment(실험 실행)

장애를 발생시키고 서비스 동작을 관찰

#### 5. Result(결과 분석)

장애 발생 전후를 비교하고 개선점을 찾음

<aside>
🗣

**K6 부하테스트랑 무엇이 다른가요?**

</aside>

| 구분 | k6 부하테스트 | FIS 장애 주입 |
| --- | --- | --- |
| 목적 | 트래픽 처리 성능 검증 | 장애 복원력 검증 |
| 주입 대상 | HTTP 요청, 사용자 부하 | 서버, 네트워크, 컨테이너 등 |
| 예시 | 초당 500개 요청 | ECS Task 강제 종료 |
| 확인 | RPS, p95, 오류율 | 복구시간, 오류율, 가용성, 탐지시간 |
- 동시에도 사용(k6 + FIS) → 가능하다면 중복 실행 지속적인 부하 주입 후 FIS 진행

## 4. KeepGo V2 실험 템플릿

### 4.1 실험템플릿이란?

- 실험 템플릿은 “무엇에, 어떤 장애를, 얼마 동안 넣고, 언제 멈출지”를 적어준 실험 설계도입니다. 한번 만들어 두면 같은 조건으로 몇 번이든 다시 실행할 수 있습니다.
- 개선 전과 개선 후를 같은 조건에서 비교할 수 있습니다.

#### 구성요소

- 설정(description) : 실험 목적 한 줄
- 대상(targets) : 장애를 넣을 리소스와 그 리소스를 고르는 방법
- 액션(actions) : 넣을 장애의 종류, 파라미터, 실행 순서
- 중지 조건(stopConditions) : 이 CloudWatch 경보가 울리면 실험을 멈춘다.
- 실험 역할(roleArn) : FIS가 장애를 넣을 때 쓰는 IAM 역할
- 실험 로그(logConfiguration) : 실험 진행 기록을 CloudWatch Logs에 남긴다
- 태그(tags) : 템플릿 관리용(선택)

### 4.2 실험템플릿 고려사항

#### 중지 조건이 할 수 있는 것과 없는 것

- 경보가 ALARM 상태가 되면 FIS는 실험을 멈춘다. 멈춘 실험은 이어서 재개할 수 없다.
- 지연, 포트 차단 같은 지속형 장애는 실험이 멈추면서 함께 끝난다.
- 태스크 종료, 인스턴스 종료, DB 재부팅 같은 일회성 장애는 이미 일어난 뒤라 되돌릴 수 없다.
- 그래서 일회성 장애는 중지조건보다 대상 개수(count(1))와 실행 시간대로 위험을 줄인다.

#### 템플릿을 만드는 방법

- **시나리오 라이브러리** : AWS가 미리 만든 EC2 · EKS · EBS · AZ 단위 시나리오를 골라 템플릿으로 만듭니다. ECS용 시나리오는 없어서 KeepGo V2에서 그대로 쓰기 어렵습니다
- **직접 구성** : 대상과 액션을 직접 골라 조립합니다.

| 분류 | 시나리오 | 내용 |
| --- | --- | --- |
| EC2 | instance failure / CPU / Memory / Disk / Network Latency | 태그 붙은 인스턴스를 중지하거나 부하를 점점 높임. 중지 외에는 SSM 문서로 실행 |
| EKS | Pod Delete / CPU / Memory / Disk / Network latency | 앱 라벨로 Pod를 고름 |
| EBS | Sustained / Increasing / Intermittent / Descreasing Latency | 볼륨 I/O 지연을 각각 일정하게, 점점 크게, 간헐적으로, 점점 작게 넣음 |
| AZ·리전 | AZ : Appllication Slowdown | AZ 하나의 전원이 나간 상황을 여러 리로스에 한꺼번에 재현 |
|  | Az : Application Slowdown | AZ 내부 리소스 사이에 지연을 넣음 |
|  | Cross-AZ: Traffic Slowdown | AZ 사이 트래픽에 패킷 손실을 넣음 |
|  | Cross-Region:Connectivity | 리전 간 통신과 복제를 끊음 |
| ECS |  | ECS용 시나리오는 라이브러리에 존재하지 않음 |

#### KeepGo 기준

시나리오 라이브러리 정리

직접 구성 시 주의할것

- 중단 조건을 반드시 유지하기 → 5xx 급증이나 비정상 Target 같은 알람을 연결하면, 예상보다 크게 번질 때 자동으로 멈춥니다.
- 권한은 최소로하여서 AWS관리용 정책을 필요한 것만 붙입니다.
- ECS Task 내부 장애는 준비 작업 필요
    - Task Definition에 SSM 에이전트 사이드카 컨테이너가 있어야 합니다.
    - 액션에 따라 pidMode: task 같은 설정이 필요합니다.
    - Fargate에서 네트워크 장애를 쓰려면 Task Definition에 장애 주입 허용 설정이 있어야 합니다.
    - 액션마다 조건이 다르니 공식 문서의 전제 조건 절을 확인해야합니다.
- SSM 문서는 지속 시간이 2개라서 액션 지속 시간과 문서의 DurationSeconds를 같이 맞춰야 합니다.
- 전체 목록은 콘솔이나 aws fis list-actions로 언제든 확인할 수 있습니다. 액션이 계속 추가되는 서비스라 문서에 쓸 때는 날짜를 같이 적어 두는 게 좋습니다.

#### 4.3 실험의 전제 - KeepGo V2 현재 배치

| AZ | 들어 있는 것 |
| --- | --- |
| 2a | AI API(EC2), FE(Fargate), NAT Gateway(외부로 나가는 유일한 출구), Redis |
| 2c | Backend(EC2, 1개 고정), RDS |
- 사용자 경로 : CloudFront → ALB(2a·2c 노드) → FE / Backend
- Backend → AI : 내부 DNS, 평문 HTTP, 다른 AZ
- 외부 API 종류 - Gemini(비용), 구글 로그인, 카카오(월 30만건), LangSmith
- 챗봇 : Backend가 AI를 비동기로 부르고 10초 타임아웃, FE는 1초마다 폴링(한번 코드 확인 해야함)

## 5. 실험 작성

#### PD-1. 네트워크는 신뢰할 수 있다

| 항목 | 내용 |
| --- | --- |
| 예상 | 2개 AZ로 나눴으니 한쪽이 죽어도 서비스는 산다 |
| KeepGo 근거 | AZ는 둘이지만 AI·FE·NAT가 전부 2a에 몰려 있습니다. |
| 대상 | aws:ec2:subnet, 파라미터 availabilityZoneIdentifier=ap-northeast-2a, vpc=keepgo-v2 VPC, ALL → public·app·data 서브넷 3개 |
| 액션 | aws : network : disrupt, scpoce                |
| 가설 | 2c의 Backend가 일부 기능을 계속 제공한다. |
| 관찰 | 기능별 성공률(페이지 , 일반 API, 챗봇, 구글 로그인), FE, AI, Task가 교체될 때 어느 AZ로 가는지 |
| 예상 결과 | 페이지(FE)와 챗봇(AI) 중단. Backend는 살아 있지만 NAT가 2a라 외부 호출(구글 로그인, LangSmith)도 실패 |
| 개선 방향 | AZ마다 NAT, FE, AI 최소 2개(AZ별 1개) |

#### PD-2. 네트워크 지연은 0이다

PD-2A

| 항목 | 내용 |
| --- | --- |
| 예상 | 조금 느려지는 건 장애가 아니다 |
| KeepGo 근거 | ALB 헬스체크가 응답 5초 안에 안 오면 실패, 2번 연속 실패면 대상에서 제외. Backend는 1개뿐이라 빠지는 순간 전체 503입니다. 반대로 컨테이너 헬스체크는 Task 안(localhost)에서 해서 지연의 영향이 없습니다. |
| 대상 | aws:ecs:task, service=keepgo-v2-backend |
| 액션 | aws:ecs:task-network-latency, 대상 범위(sources)를 ALB가 있는 public 서브넷(10.20.0.0/24, 10.20.1.0/24)으로 한정. 지연은 헬스체크 응답이 5초를 넘도록 보정. 5분         |
| 가설 | 느려지기만 하고 서비스는 계속된다 |
| 관찰 |   1. 약 1분 뒤 ALB가 유일한 Backend를 빼서 앱은 살아 있는데 전체 503
  2. ECS는 “ALB 기준 비성장”으로 보고 Task를 교체
  3. 새 Task는 FIS 대상이 아니라서 회복 |
| 예상 결과 | 지연시작 → 첫 503까지 시간, ALB 비정상 판정 시각, ECS 교체 시각, 그동안 컨테이너 헬스체크는 계속 “정상”이었는지(판정 불일치를 확인) |
| 개선 방향 | Backend 2개 이상, 헬스체크 timeout·임계값 조정, 헬스체크 경로를 가볍게 유지 |

PD-2B

| 항목 | 내용 |
| --- | --- |
| 예상 | DB가 조금 느려지면 응답도 조금 느려질 뿐이다 |
| KeepGo 근거 | Hikari 커넥션 풀이 기본값(최대 10개, 대기 30초)이고, Backend 로그에 Open Session In View가 켜져 있다는 경고 후 요청 하나가 끝날 때까지 커넥션을 쥐고 있어서, DB가 느려지면 풀이 빨리 없어집니다. |
| 대상 | aws:ecs:task, service=keepgo-v2-backend |
| 액션 |  aws:ecs:task-network-latency, sources를 data 서브넷(10.20.20.0/2, 10.20.21.0/24로 한정. 50ms → 200ms → 500ms |
| 가설 | 응답 시간이 DB 왕복 수 * 지연만큼만 늘어난다 |
| 관찰 | API별 p95 증가량 / 지연값 = 요청당 DB 왕복 수(쿼리 수 로그 확인), 풀 대기 30초 초과 에러(Connection is not available)가 나오는 단계, 그 단계에서 DB를 안 쓰는 요청까지 느려지는 지 |
| 예상 결과 | 200ms~500ms 단계에서 풀이 바닥나고, 응답이 선형이 아니라 갑자기 꺾이듯 느려지거나 30초 대기 후 실패 |
| 개선 방향 | Open Session In View 끄기, 풀 크기와 대기 시간 조정, 쿼리 수 줄이기 |
| k6 | 로그인 토큰으로 DB를 쓰는 API(내 정보, 목록, 상세)에 초당 10~20건 |

### PD-3. 대역폭은 무한하다 → "회선이 나빠졌을 때 큰 업로드"

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | “10MB 업로드도 금방 끝나고, 다른 요청에 영향을 주지 않는다” |
| 대상 | `aws:ecs:task`, `service=keepgo-v2-backend` |
| 액션 | `aws:ecs:task-network-packet-loss`, `lossPercent=10`, `PT5M` + k6로 10MB 업로드 동시 10건 |
| 가설 | 업로드는 느려져도 성공하고, 일반 API 응답은 유지된다 |
| 관찰 | 업로드 소요 시간, CloudFront 60초 제한에 걸리는 비율(504), 같은 시간대 일반 API p95 |
| 개선 방향 | 브라우저 → S3 직접 업로드(presigned PUT)로 Backend 경로에서 큰 파일 제거 |

### PD-4. 네트워크는 안전하다 → "내부망 경계와 비밀값 경로"

**PD-4a. 경계 점검 (FIS 없이)**

| 시도 | 기대 결과 |
| --- | --- |
| 외부에서 ALB(`api.keepgo.kr`)에 직접 접속 | 타임아웃 |
| FE Task에서 `ai-api:8000` 접속 | 차단 |
| 컨테이너에서 IMDS 접근 | 차단 |
| Task·호스트의 공인 IP | 없음 |

**PD-4b. 비밀값 경로가 끊긴 상태에서 Task 교체**

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | "장애가 나면 ECS가 새 Task로 알아서 복구한다" |
| 대상 | ① `aws:ec2:subnet` app 서브넷 2개 ② `aws:ecs:task` backend |
| 액션 | ① `aws:network:disrupt-connectivity`, `scope=vpc`, `PT6M` ② 1분 뒤 `aws:ecs:stop-task` |
| 가설 | 새 Task가 시작에 실패하고, 차단이 풀리면 자동으로 복구된다 |
| 관찰 | 새 Task 실패 사유(Secret·이미지 조회 실패), 차단 해제 후 복구까지 시간 |
| 개선 방향 | Secrets Manager·ECR용 VPC 엔드포인트(비용과 비교) |

### PD-5. 토폴로지는 바뀌지 않는다 → “AI의 IP가 바뀌면”

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | “AI가 새로 떠도 Backend는 바로 새 AI를 찾는다” |
| 대상 | `aws:ecs:task`, `service=keepgo-v2-ai-api`, `COUNT(1)` |
| 액션 | `aws:ecs:stop-task` |
| 가설 | 새 AI Task가 정상이 되면 10초 안에 챗봇이 회복된다 |
| 관찰 | 새 AI Task가 정상이 된 시각 ~ 챗봇 첫 성공 시각의 차이(DNS TTL 10초 + JVM DNS 캐시 + 커넥션 재사용 효과), 그 사이 Backend 연결 오류 |
| 개선 방향 | JVM DNS 캐시 단축, 연결 실패 시 커넥션 폐기, AI 최소 2개 |

### PD-6. 관리자는 한 명이다 → "관리 주체가 사라지면"

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | “ECS가 항상 호스트를 관리하고, 배포는 언제든 된다” |
| 대상 | `aws:ec2:instance`, Backend가 떠 있는 호스트(실험 직전에 ID 지정) |
| 액션 | `aws:ssm:send-command`, `AWS-RunShellScript`: `systemctl stop ecs` → 5분 대기 → `systemctl start ecs`, `PT6M` |
| 동시 작업 | 실험 중 Backend 강제 재배포 1회, Terraform plan 1회 |
| 가설 | 사용자 요청은 계속 처리되고, 배포만 막혔다가 에이전트가 돌아오면 정상화된다 |
| 관찰 | 사용자 영향, 에이전트 연결 상태, 재배포가 멈추는 방식, 복구 후 drift 여부 |
| 개선 방향 | 관리 주체별 소유 범위 규칙 문서화, 에이전트 끊김 알람 |

### PD-7. 전송 비용은 0이다 → “AZ 경계를 넘는 숨은 의존”

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | "서비스끼리의 통신은 공짜고, 같은 AZ 안에서 끝난다" |
| 대상 | `aws:ec2:subnet`, Backend가 있는 AZ의 app 서브넷 하나 |
| 액션 | `aws:network:disrupt-connectivity`, `scope=availability-zone`(다른 AZ와의 내부 통신만 차단), `PT5M` |
| 가설 | 같은 AZ 안의 의존만 쓰는 기능은 유지된다 |
| 관찰 | 끊기는 기능 목록 = AZ를 넘는 의존 목록 |
| 비용 측정 | 정상 상태 k6 30분 동안 NAT 처리 바이트와 AZ 간 전송량을 재서 월 비용으로 환산 |
| 개선 방향 | 같은 AZ 배치 우선, AZ별 NAT, 비용과 가용성 사이 선택 근거 기록 |

### PD-8. 네트워크는 균일하다 → "실행 환경이 다르면 복구도 다르다"

| 항목 | 내용 |
| --- | --- |
| 깨질 가정 | "어느 서비스든 죽으면 같은 속도로 복구된다" |
| 대상 | ① `aws:ecs:task` frontend(Fargate) ② `aws:ecs:task` backend(EC2) |
| 액션 | ① `aws:ecs:stop-task` → `aws:fis:wait` 5분 → ② `aws:ecs:stop-task` |
| 가설 | 두 서비스의 복구 시간이 비슷하다 |
| 관찰 | 서비스별 중단 시간. `pullStartedAt`, `pullStoppedAt`으로 이미지 받기·ENI 연결·앱 기동 단계를 나눠서 비교 |
| 개선 방향 | 이미지 크기 줄이기, 실행 환경별 최소 Task 수와 헬스체크 기준 조정 |

---

## **5. 실험 작성**

#### **PD-1. 네트워크는 신뢰할 수 있다**

| **항목** | **내용** |
| --- | --- |
| 예상 | 2개 AZ로 나눴으니 한쪽이 죽어도 서비스는 산다 |
| KeepGo 근거 | dev Task는 현재 전부 2c에 있지만, NAT와 Redis가 2a에 하나씩만 있습니다. ECR·Secrets Manager도 NAT를 거칩니다. |
| 대상 | `aws:ec2:subnet`, 파라미터 `availabilityZoneIdentifier=ap-northeast-2a`, `vpc=vpc-0306fb7cd5d39dc7d`, `ALL` → public·app·data 서브넷 3개 |
| 액션 | `aws:network:disrupt-connectivity`, `scope=all`, `PT5M` |
| 중지 조건 | `keepgo-v2-dev-rds-cpu`, `keepgo-v2-dev-backend-memory` |
| 가설 | 2c의 FE·Backend·AI가 일부 기능을 계속 제공한다. |
| 관찰 | 기능별 성공률(페이지, 일반 API, 챗봇, 구글 로그인), Redis 단절이 `/actuator/health`에 주는 영향, ALB 2a 노드로 간 요청의 실패율, Task가 교체될 때 어느 AZ로 가는지 |
| 예상 결과 | 페이지와 DB만 쓰는 API는 유지. Redis 의존 기능과 외부 호출(구글 로그인, Gemini, LangSmith)은 실패. 차단 중 새 Task는 ECR·Secrets Manager에 닿지 못해 시작 실패 |
| 개선 방향 | AZ마다 NAT, FE·AI 최소 2개(AZ별 1개), Redis 장애 시 동작 정의, ECR·Secrets Manager용 VPC 엔드포인트(비용과 비교) |

#### **PD-2. 네트워크 지연은 0이다**

PD-2A

| **항목** | **내용** |
| --- | --- |
| 예상 | 조금 느려지는 건 장애가 아니다 |
| KeepGo 근거 | ALB 헬스체크가 응답 5초 안에 안 오면 실패, 2번 연속 실패면 대상에서 제외(간격 30초). Backend는 1개뿐이라 빠지는 순간 전체 503입니다. 반대로 컨테이너 헬스체크는 Task 안(localhost)에서 해서 지연의 영향이 없습니다. |
| 대상 | `aws:ecs:task`, `cluster=keepgo-v2-dev`, `service=keepgo-v2-dev-backend` |
| 액션 | `aws:ecs:task-network-latency`, `sources=10.30.0.0/24,10.30.1.0/24`(ALB가 있는 public 서브넷으로 한정), `delayMilliseconds=3000`부터 시작해 헬스체크 응답이 5초를 넘도록 보정, `PT5M` |
| 중지 조건 | `keepgo-v2-dev-alb-5xx`(503은 ALB가 내므로 Target 5XX에 잡히지 않고, 앱 에러가 번질 때만 작동). `keepgo-v2-dev-backend-unhealthy`는 예상 증상이라 걸지 않음 |
| 가설 | 느려지기만 하고 서비스는 계속된다 |
| 관찰 | 지연 시작 → 첫 503까지 시간, ALB 비정상 판정 시각, ECS 교체 시각, 그동안 컨테이너 헬스체크는 계속 “정상”이었는지(판정 불일치를 확인) |
| 예상 결과 | 1) 약 1분 뒤 ALB가 유일한 Backend를 빼서 앱은 살아 있는데 전체 503 2) ECS는 “ALB 기준 비정상”으로 보고 Task를 교체 3) 새 Task는 FIS 대상이 아니라서 회복 |
| 개선 방향 | Backend 2개 이상, 헬스체크 timeout·임계값 조정, 헬스체크 경로를 가볍게 유지 |

PD-2B

| **항목** | **내용** |
| --- | --- |
| 예상 | DB가 조금 느려지면 응답도 조금 느려질 뿐이다 |
| KeepGo 근거 | dev의 Hikari 커넥션 풀은 최대 10개(환경 변수로 명시), 대기 시간은 기본값 30초입니다. Backend 로그에 Open Session In View가 켜져 있다는 경고가 있고, 요청 하나가 끝날 때까지 커넥션을 쥐고 있어서 DB가 느려지면 풀이 빨리 없어집니다. |
| 대상 | `aws:ecs:task`, `cluster=keepgo-v2-dev`, `service=keepgo-v2-dev-backend` |
| 액션 | `aws:ecs:task-network-latency`, `sources=10.30.20.0/24,10.30.21.0/24`(data 서브넷으로 한정). `delayMilliseconds` 50 → 200 → 500을 각 `PT5M`씩 순차 실행 |
| 중지 조건 | `keepgo-v2-dev-alb-5xx`(풀 고갈 에러가 3분 이어지면 관찰은 충분하므로 중단), `keepgo-v2-dev-rds-cpu` |
| 가설 | 응답 시간이 DB 왕복 수 * 지연만큼만 늘어난다 |
| 관찰 | API별 p95 증가량 / 지연값 = 요청당 DB 왕복 수(쿼리 수 로그 확인), 풀 대기 30초 초과 에러(Connection is not available)가 나오는 단계, 그 단계에서 DB를 안 쓰는 요청까지 느려지는지 |
| 예상 결과 | 200ms~500ms 단계에서 풀이 바닥나고, 응답이 선형이 아니라 갑자기 꺾이듯 느려지거나 30초 대기 후 실패 |
| 개선 방향 | Open Session In View 끄기, 풀 크기와 대기 시간 조정, 쿼리 수 줄이기 |
| k6 | 로그인 토큰으로 DB를 쓰는 API(내 정보, 목록, 상세)에 초당 10~20건 |

#### **PD-3. 대역폭은 무한하다 → "회선이 나빠졌을 때 큰 업로드"**

| **항목** | **내용** |
| --- | --- |
| 예상 | “10MB 업로드도 금방 끝나고, 다른 요청에 영향을 주지 않는다” |
| KeepGo 근거 | CloudFront의 오리진 읽기 타임아웃이 60초이고, 업로드와 일반 API를 Backend 1개가 함께 처리합니다. |
| 대상 | `aws:ecs:task`, `cluster=keepgo-v2-dev`, `service=keepgo-v2-dev-backend` |
| 액션 | `aws:ecs:task-network-packet-loss`, `lossPercent=10`, `PT5M` + k6로 10MB 업로드 동시 10건 |
| 중지 조건 | `keepgo-v2-dev-alb-5xx`, `keepgo-v2-dev-backend-memory` |
| 가설 | 업로드는 느려져도 성공하고, 일반 API 응답은 유지된다 |
| 관찰 | 업로드 소요 시간, CloudFront 60초 제한에 걸리는 비율(504), 같은 시간대 일반 API p95 |
| 예상 결과 | 업로드 시간이 길어지며 일부가 60초를 넘어 504. 일반 API p95도 함께 증가 |
| 개선 방향 | 브라우저 → S3 직접 업로드(presigned PUT)로 Backend 경로에서 큰 파일 제거 |

#### **PD-4. 네트워크는 안전하다 → "내부망 경계와 비밀값 경로"**

**PD-4a. 경계 점검 (FIS 없이)**

| **시도** | **기대 결과** |
| --- | --- |
| 외부에서 ALB(`api-dev.keepgo.kr`)에 직접 접속 | 타임아웃 |
| FE Task에서 `ai-api.keepgo-v2-dev.internal:8000` 접속 | 차단 |
| 컨테이너에서 IMDS 접근 | 차단 |
| Task·호스트의 공인 IP | 없음 |

**PD-4b. 비밀값 경로가 끊긴 상태에서 Task 교체**

| **항목** | **내용** |
| --- | --- |
| 예상 | "장애가 나면 ECS가 새 Task로 알아서 복구한다" |
| KeepGo 근거 | VPC 엔드포인트가 S3 Gateway뿐이라 Secrets Manager, ECR API, ECS 제어면이 모두 NAT 경로에 의존합니다. |
| 대상 | ① `aws:ec2:subnet` `keepgo-v2-dev-app-0`, `keepgo-v2-dev-app-1` ② `aws:ecs:task` `service=keepgo-v2-dev-backend`, `COUNT(1)` |
| 액션 | ① `aws:network:disrupt-connectivity`, `scope=vpc`, `PT6M` ② `aws:fis:wait` `PT1M` 후 `aws:ecs:stop-task` |
| 중지 조건 | `keepgo-v2-dev-rds-cpu`. Backend 교체는 일회성이라 되돌릴 수 없음 |
| 가설 | 새 Task가 시작에 실패하고, 차단이 풀리면 자동으로 복구된다 |
| 관찰 | 새 Task 실패 사유(Secret·이미지 조회 실패), 호스트의 ECS 에이전트 연결 상태, 차단 해제 후 복구까지 시간 |
| 예상 결과 | 차단 중에는 새 Backend가 뜨지 못해 503. 차단 해제 후 ECS가 재시도해 복구 |
| 개선 방향 | Secrets Manager·ECR용 VPC 엔드포인트(비용과 비교) |

#### **PD-5. 토폴로지는 바뀌지 않는다 → “AI의 IP가 바뀌면”**

| **항목** | **내용** |
| --- | --- |
| 예상 | “AI가 새로 떠도 Backend는 바로 새 AI를 찾는다” |
| KeepGo 근거 | AI는 Task 1개이고 Cloud Map DNS(TTL 10초)로 찾습니다. `CHROMA_PATH=/app/chroma`로 벡터 데이터를 Task 안에 둡니다. |
| 대상 | `aws:ecs:task`, `cluster=keepgo-v2-dev`, `service=keepgo-v2-dev-ai-api`, `COUNT(1)` |
| 액션 | `aws:ecs:stop-task` |
| 중지 조건 | 일회성 장애라 효과 없음. `COUNT(1)`과 dev 한정으로 통제 |
| 가설 | 새 AI Task가 정상이 되면 10초 안에 챗봇이 회복된다 |
| 관찰 | 새 AI Task가 정상이 된 시각 ~ 챗봇 첫 성공 시각의 차이(DNS TTL 10초 + JVM DNS 캐시 + 커넥션 재사용 효과), 그 사이 Backend 연결 오류, Task 교체 후 Chroma 데이터 유실 여부 |
| 예상 결과 | JVM DNS 캐시와 커넥션 재사용 때문에 회복이 TTL 10초보다 늦어지고, 그 사이 챗봇 요청 실패 |
| 개선 방향 | JVM DNS 캐시 단축, 연결 실패 시 커넥션 폐기, AI 최소 2개, Chroma 저장 위치 외부화 |

#### **PD-6. 관리자는 한 명이다 → "관리 주체가 사라지면"**

| **항목** | **내용** |
| --- | --- |
| 예상 | “ECS가 항상 호스트를 관리하고, 배포는 언제든 된다” |
| KeepGo 근거 | dev ECS 호스트는 1대이고 Backend와 AI가 같은 호스트에 있습니다. |
| 대상 | `aws:ec2:instance`, Backend가 떠 있는 호스트(실험 직전에 ID 지정) |
| 액션 | `aws:ssm:send-command`, `AWS-RunShellScript`: `systemctl stop ecs` → 5분 대기 → `systemctl start ecs`, `PT6M` |
| 중지 조건 | 걸지 않음. 중간에 취소되면 에이전트가 꺼진 채 남으므로, 종료 후 `agentConnected=true`를 반드시 확인 |
| 동시 작업 | 실험 중 dev Backend 강제 재배포 1회, Terraform plan 1회 |
| 가설 | 사용자 요청은 계속 처리되고, 배포만 막혔다가 에이전트가 돌아오면 정상화된다 |
| 관찰 | 사용자 영향, 에이전트 연결 상태, 재배포가 멈추는 방식, 복구 후 drift 여부 |
| 예상 결과 | 실행 중인 Backend·AI는 요청을 계속 처리. 재배포는 에이전트가 돌아올 때까지 진행되지 않음 |
| 개선 방향 | 관리 주체별 소유 범위 규칙 문서화, 에이전트 끊김 알람 |

#### **PD-7. 전송 비용은 0이다 → “AZ 경계를 넘는 숨은 의존”**

| **항목** | **내용** |
| --- | --- |
| 예상 | "서비스끼리의 통신은 공짜고, 같은 AZ 안에서 끝난다" |
| KeepGo 근거 | dev는 FE·Backend·AI·RDS가 2c에 있고 Redis와 NAT만 2a에 있어, AZ를 넘는 의존이 드러나기 좋은 배치입니다. |
| 대상 | `aws:ec2:subnet`, Backend가 있는 AZ의 app 서브넷 하나(현재 `keepgo-v2-dev-app-1`, 2c) |
| 액션 | `aws:network:disrupt-connectivity`, `scope=availability-zone`(다른 AZ와의 내부 통신만 차단), `PT5M` |
| 중지 조건 | `keepgo-v2-dev-rds-cpu` |
| 가설 | 같은 AZ 안의 의존만 쓰는 기능은 유지된다 |
| 관찰 | 끊기는 기능 목록 = AZ를 넘는 의존 목록, 2a NAT를 통한 외부 호출 유지 여부, ALB 2a 노드에서 2c Target으로 가는 요청의 실패율 |
| 예상 결과 | Redis 의존 기능 실패, RDS만 쓰는 기능은 유지 |
| 비용 측정 | 정상 상태 k6 30분 동안 NAT 처리 바이트와 AZ 간 전송량을 재서 월 비용으로 환산 |
| 개선 방향 | 같은 AZ 배치 우선, AZ별 NAT, 비용과 가용성 사이 선택 근거 기록 |

#### **PD-8. 네트워크는 균일하다 → "실행 환경이 다르면 복구도 다르다"**


항목 | 내용
-- | --
예상 | "어느 서비스든 죽으면 같은 속도로 복구된다"
KeepGo 근거 | ALB가 정상으로 판정하기까지 FE는 2회(60초), Backend는 5회(150초) 성공이 필요합니다. 실행 환경도 FE는 Fargate, Backend는 EC2로 다릅니다.
대상 | ① aws:ecs:task service=keepgo-v2-dev-frontend(Fargate) ② aws:ecs:task service=keepgo-v2-dev-backend(EC2), 각 COUNT(1)
액션 | ① aws:ecs:stop-task → aws:fis:wait 5분 → ② aws:ecs:stop-task
중지 조건 | 일회성 장애라 효과 없음. COUNT(1)과 dev 한정으로 통제
가설 | 두 서비스의 복구 시간이 비슷하다
관찰 | 서비스별 중단 시간. pullStartedAt, pullStoppedAt으로 이미지 받기·ENI 연결·앱 기동 단계를 나눠서 비교
예상 결과 | Backend의 복구가 FE보다 늦음. 헬스체크 판정 횟수만으로 최소 90초 차이
개선 방향 | 이미지 크기 줄이기, 실행 환경별 최소 Task 수와 헬스체크 기준 조정


## 1. 시나리오 라이브러리

EC2 시나리오

| 시나리오 | 하는 일 |
| --- | --- |
| `EC2 stress: instance failure` | 인스턴스를 중지했다가 시간이 지나면 다시 시작 |
| `EC2 stress: CPU` | CPU 사용률을 단계적으로 올림 |
| `EC2 stress: Memory` | 메모리 사용률을 단계적으로 올림 |
| `EC2 stress: Disk` | 디스크 사용률을 단계적으로 올림 |
| `EC2 stress: Network Latency` | 네트워크 지연을 단계적으로 늘림 |

EKS 시나리오(단, 쿠버네티스 앱 라벨이 붙은 Pod 대상)

| 시나리오 | 하는 일 |
| --- | --- |
| EKS stress: Pod Delete | Pod 삭제. 재생성은 쿠버네티스 설정을 따름 |
| EKS stress: CPU / Memory / Disk / Network latency | Pod에 각각의 부하나 지연을 주입 |

AZ·리전 단위 시나리오(여러 리소스 종류를 한꺼번에 할때)

| 시나리오 | 하는 일 |
| --- | --- |
| **AZ Availability: Power Interruption** | AZ 하나의 전원이 완전히 나간 상황 재현. 그 AZ의 인스턴스 중지, 서브넷 차단, DB 장애 조치, 캐시 노드 중단, 디스크 I/O 정지, 그 AZ에 새 인스턴스를 못 띄우게 하기 등을 묶어서 실행 |
| AZ: Application Slowdown | AZ 하나 안의 리소스 사이 통신에 지연 추가 |
| Cross-AZ: Traffic Slowdown | AZ 사이 트래픽에 패킷 손실 주입 |
| Cross-Region: Connectivity | 다른 리전으로 가는 트래픽 차단 + 리전 간 데이터 복제 일시 중지 |

ECS 시나리오(같은 AZ의 태그 붙은 볼륨)

| 시나리오 | 하는 일 |
| --- | --- |
| EBS: Sustained Latency | 일정한 I/O 지연(기본 500ms)을 계속 |
| EBS: Increasing Latency | 지연을 점점 늘림 (50ms → 15초) |
| EBS: Intermittent Latency | 짧고 큰 지연을 간헐적으로 |
| EBS: Decreasing Latency | 큰 지연에서 점점 줄임 (회복 과정 재현) |

## 2. 대상(Target)

지원하는 리소스 종류

| 분류 | 리소스 종류 |
| --- | --- |
| 컴퓨팅 | `aws:ec2:instance`, `aws:ec2:spot-instance`, `aws:ec2:autoscaling-group`, `aws:lambda:function` |
| 컨테이너 | `aws:ecs:cluster`, `aws:ecs:task`, `aws:eks:cluster`, `aws:eks:nodegroup`, `aws:eks:pod` |
| 스토리지 | `aws:ec2:ebs-volume`, `aws:s3:bucket` |
| 데이터베이스·캐시 | `aws:rds:db`, `aws:rds:cluster`(Aurora), `aws:dynamodb:global-table`, `aws:dsql:cluster`, `aws:elasticache:replicationgroup`, `aws:memorydb:multi-region-cluster` |
| 네트워크 | `aws:ec2:subnet`, `aws:ec2:vpc-endpoint`, `aws:ec2:transit-gateway`, `aws:directconnect:virtual-interface` |
| 스트리밍 | `aws:kinesis:stream` |
| 권한 | `aws:iam:role` (그 역할이 부르는 AWS API에 에러를 주입할 때) |
| 복구 | `aws:arc:zonal-shift-managed-resource` (ARC 존 이동에 등록된 리소스) |

대상을 고르는 방법

| 방법 | 예 | 규칙 |
| --- | --- | --- |
| 리소스 ARN | 특정 인스턴스 하나 | ARN과 태그는 같이 못 써요 |
| 태그 | `Pool=backend` | 태그를 여러 개 쓰면 모두 맞아야 해요(AND) |
| 필터 | `Placement.AvailabilityZone = ap-northeast-2a` | Describe API 결과의 속성 경로로 걸러요. 필터끼리는 AND, 한 필터 안의 값끼리는 OR |
| 파라미터 | ECS Task는 `cluster`·`service`, 서브넷은 `availabilityZoneIdentifier`·`vpc`, EKS Pod는 클러스터·네임스페이스·라벨 | 리소스 종류마다 정해져 있어요 |

고르는 방식 : `ALL`(전부), `COUNT(n)`(무작위 n개), `PERCENT(n)`(무작위 n%, 내림).

- 대상은 실험 시작 시점에 한 번 정해지고 끝까지 유지됩니다.
- 대상을 하나도 못 찾으면 바로 실험이 실패합니다.

## 3. 액션 전체 목록

공통(FIS 자체)

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:fis:inject-api-internal-error` | IAM Role | 그 역할이 부르는 AWS API에 내부 오류(500)를 돌려줌 |
| `aws:fis:inject-api-throttle-error` | IAM Role | 같은 방식으로 호출 제한(Throttling) 에러 |
| `aws:fis:inject-api-unavailable-error` | IAM Role | 같은 방식으로 서비스 이용 불가(503) 에러 |
| `aws:fis:wait` | 없음 | 정해진 시간만큼 대기. 액션 사이에 간격을 둘 때 |
| `aws:cloudwatch:assert-alarm-state` | 없음 | 알람이 기대한 상태인지 확인. 실험 전에 "지금 정상인가"를 검사할 때 |
| `aws:arc:start-zonal-autoshift` | ARC 등록 리소스 | **복구 액션.** 문제 있는 AZ에서 트래픽을 자동으로 빼냄 |

Throttling(스로틀링) : 시스템에 들어오는 요청이나 작업의 처리 속도를 제한하는 기술

→ 요청이 너무 많이 들어와도 시스템이 감당할 수 있는 속도로만 처리하도록 조절하는 것

EC2

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:ec2:stop-instances` | 인스턴스 | 중지 (시간이 지나면 다시 시작하는 옵션) |
| `aws:ec2:terminate-instances` | 인스턴스 | 종료 (되돌릴 수 없음) |
| `aws:ec2:reboot-instances` | 인스턴스 | 재부팅 |
| `aws:ec2:send-spot-instance-interruptions` | Spot 인스턴스 | Spot 회수 예고(2분 전 알림) 후 회수 |
| `aws:ec2:asg-insufficient-instance-capacity-error` | Auto Scaling 그룹 | 그 ASG가 새 인스턴스를 못 띄우게 함(용량 부족 상황) |
| `aws:ec2:api-insufficient-instance-capacity-error` | IAM Role | 그 역할의 인스턴스 생성 요청에 용량 부족 에러 |

ECS

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:ecs:stop-task` | Task | Task 강제 종료 |
| `aws:ecs:drain-container-instances` | 클러스터 | 컨테이너 인스턴스 일부(%)를 DRAINING으로 바꿔 Task를 다른 곳으로 옮김 |
| `aws:ecs:task-cpu-stress` | Task | Task 안에서 CPU 과부하 |
| `aws:ecs:task-io-stress` | Task | 디스크 I/O 과부하 |
| `aws:ecs:task-kill-process` | Task | 특정 프로세스 강제 종료 |
| `aws:ecs:task-network-latency` | Task | 네트워크 지연 추가 |
| `aws:ecs:task-network-packet-loss` | Task | 패킷 손실 |
| `aws:ecs:task-network-blackhole-port` | Task | 특정 포트 트래픽 차단 |

EKS

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:eks:pod-delete` | Pod | Pod 삭제 |
| `aws:eks:pod-cpu-stress` / `pod-memory-stress` / `pod-io-stress` | Pod | CPU·메모리·I/O 과부하 |
| `aws:eks:pod-network-latency` / `pod-network-packet-loss` / `pod-network-blackhole-port` | Pod | 지연·손실·포트 차단 |
| `aws:eks:terminate-nodegroup-instances` | 노드 그룹 | 노드 인스턴스 종료 |
| `aws:eks:inject-kubernetes-custom-resource` | 클러스터 | Chaos Mesh·Litmus 같은 쿠버네티스 카오스 도구의 리소스를 대신 생성 |

네트워크

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:network:disrupt-connectivity` | 서브넷 | 네트워크 ACL을 복제해서 차단 규칙을 붙임. 범위(`scope`)를 고를 수 있어요 (아래 표) |
| `aws:network:disrupt-vpc-endpoint` | VPC 엔드포인트 | 엔드포인트로 가는 트래픽 차단 |
| `aws:network:route-table-disrupt-cross-region-connectivity` | 서브넷 | 다른 리전으로 가는 경로 차단 |
| `aws:network:transit-gateway-disrupt-cross-region-connectivity` | Transit Gateway | Transit Gateway의 리전 간 연결 차단 |
| `aws:directconnect:virtual-interface-disconnect` | Direct Connect 가상 인터페이스 | 온프레미스 전용선 연결 끊기 |

`disrupt-connectivity`의 차단 범위

| scope | 막는 것 |
| --- | --- |
| `all` | 서브넷을 드나드는 모든 트래픽 (같은 서브넷 안의 통신은 허용) |
| `availability-zone` | 다른 AZ 서브넷과의 VPC 내부 통신 |
| `vpc` | VPC를 드나드는 트래픽 |
| `prefix-list` | 지정한 IP 목록으로 가는 트래픽 |
| `s3`, `s3express`, `dynamodb` | 해당 서비스 엔드포인트로 가는 트래픽 |
- 모르는 용어
    
    
    | 용어 | 의미 | 핵심 역할 |
    | --- | --- | --- |
    | Network ACL | 네트워크 접근 제어 목록 | 서브넷의 트래픽 허용/차단 |
    | VPC Endpoint | VPC의 사설 서비스 연결 지점 | 인터넷을 거치지 않고 AWS 서비스에 접근 |
    | NAT Gateway | 네트워크 주소 변환 게이트웨이 | Private 서버의 외부 인터넷 통신 |
    | Transit Gateway | 중앙 네트워크 허브 | 여러 VPC와 네트워크를 연결 |
    | Direct Connect | AWS 전용 네트워크 연결 | 회사 데이터센터와 AWS 연결 |
    | disrupt-connectivity | 연결 방해·중단 | 네트워크 장애를 인위적으로 발생 |

데이터베이스/스토리지/캐시

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:rds:reboot-db-instances` | RDS 인스턴스 | 재부팅 (Multi-AZ면 장애 조치를 강제하는 옵션) |
| `aws:rds:failover-db-cluster` | Aurora 클러스터 | Writer 장애 조치 |
| `aws:ebs:pause-volume-io` | EBS 볼륨 | 디스크 I/O를 완전히 멈춤 |
| `aws:ebs:volume-io-latency` | EBS 볼륨 | I/O 지연 추가 |
| `aws:elasticache:replicationgroup-interrupt-az-power` | ElastiCache | 특정 AZ의 캐시 노드 전원 중단 |
| `aws:dynamodb:global-table-pause-replication` | DynamoDB 글로벌 테이블 | 리전 간 복제 일시 중지 |
| `aws:memorydb:multi-region-cluster-pause-replication` | MemoryDB 멀티 리전 | 리전 간 복제 일시 중지 |
| `aws:dsql:cluster-connection-failure` | Aurora DSQL | 연결 실패 주입 |
| `aws:s3:bucket-pause-replication` | S3 버킷 | 버킷 복제 일시 중지 |

서버리스·스트리밍

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:lambda:invocation-add-delay` | Lambda | 호출 시작을 지연 (콜드스타트·지연 재현) |
| `aws:lambda:invocation-error` | Lambda | 호출을 실패로 처리 |
| `aws:lambda:invocation-http-integration-response` | Lambda | 호출 대신 지정한 HTTP 응답(예: 500)을 돌려줌 |
| `aws:kinesis:stream-provisioned-throughput-exception` | Kinesis | 처리량 초과 에러 |
| `aws:kinesis:stream-expired-iterator-exception` | Kinesis | 만료된 반복자 에러 |

Systems Manager

| 액션 | 대상 | 하는 일 |
| --- | --- | --- |
| `aws:ssm:send-command` | EC2 인스턴스 | 인스턴스에서 SSM 문서(명령)를 실행. **FIS에 없는 장애는 이걸로 만들어요** (예: ECS 에이전트 중지 `systemctl stop ecs`) |
| `aws:ssm:start-automation-execution` | 없음 | SSM Automation 런북 실행. 보안 그룹 변경이나 설정 바꾸기 같은 AWS API 작업을 장애로 만들 때 |

FIS가 미리 만들어 둔 SSM 문서(send-command 용)

지원 OS는 Amazon Linux 2023, Ubuntu, RHEL 8·9, CentOS 9이고, EC2에서만 동작합니다. ECS Task 장애 액션도 내부적으로 이 문서들을 사용합니다.

| 문서 | 하는 일 |
| --- | --- |
| `AWSFIS-Run-CPU-Stress` | CPU 과부하 (stress-ng) |
| `AWSFIS-Run-Memory-Stress` | 메모리 과부하 |
| `AWSFIS-Run-IO-Stress` | 디스크 I/O 과부하 |
| `AWSFIS-Run-Disk-Fill` | 디스크 채우기 |
| `AWSFIS-Run-Kill-Process` | 프로세스 종료(SIGTERM 도는 SIGKILL) |
| `AWSFIS-Run-Network-Latency` | 네트워크 지연(기본 200ms) |
| `AWSFIS-Run-Network-Latency-Sources` | 특정 대상으로 가는 트래픽만 지연(IP, 도메인, AZ, S3 등) |
| `AWSFIS-Run-Network-Packet-Loss` | 패킷 손실 |
| `AWSFIS-Run-Network-Packet-Loss-Source` | 특정 대상만 패킷 손실 |
| `AWSFIS-Run-Network-Blackhole-Port` | 특정 포트·프로토콜 차단(iptables) |

```hcl
시나리오 (미리 만들어 둔 실험 묶음, 예: "EC2 stress: CPU")
 └─ 실험 템플릿 (액션 + 대상 + 중단 조건 + 역할)
     └─ 액션 (예: aws:ssm:send-command)
         └─ SSM 문서 (액션이 인스턴스 안에서 실제로 실행하는 스크립트)
```