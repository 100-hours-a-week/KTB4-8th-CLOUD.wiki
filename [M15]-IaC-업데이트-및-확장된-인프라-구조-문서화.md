# [M15] IaC 업데이트 — V1 → V2

## 1. 변경 요약

| 구분 | V1 (`Terraform-v1`) | V2 (`Terraform-v2`) |
| --- | --- | --- |
| 네트워크 | 기존 Default VPC 조회 | 신규 VPC `10.20.0.0/16`, 2 AZ × Public/App/Data 6개 서브넷 |
| 진입점 | Public EC2 (Nginx, 80/443) | Public ALB(API) + CloudFront/S3(정적 웹) |
| 컴퓨팅 | 기존 EC2 1대 import + Docker Compose | ECS on EC2, ASG 3개(Backend / SSE / Worker) + Capacity Provider |
| 앱 실행 | `compose.yaml.tftpl`을 user-data로 기동 | Task Definition 4개 + ECS Service 4개 |
| 큐 | DB가 Job Queue 겸용 | SQS Standard 3개 + DLQ |
| 캐시 | 없음 | ElastiCache Redis 단일 노드 (TLS) |
| DB | `keepgo-db-v1` (micro) | 같은 DB를 V2 state로 이관, `db.t4g.small` / gp3 100GB |
| 배포 | Recreate | ECS 롤링(min 100% / max 200%) + Circuit Breaker 자동 롤백 |
| 확장 | 수동 Scale-Up | 서비스별 Target Tracking + ASG 자동 확장 + 예약 확장 |
| 운영 접속 | SSH 인바운드 규칙 존재 | SSH 없음, SSM Session Manager만 사용 |
| State | `v1/prod/terraform.tfstate` | `v2/prod/terraform.tfstate` (같은 버킷, 별도 key) |

V1 코드·state·EC2·EIP는 V2로 복사하거나 다시 import하지 않는다. 관리권을 넘기는 대상은 **RDS 하나뿐**이다.

## 2. 파일별 역할

Terraform은 폴더 안의 `.tf`를 하나의 root module로 읽는다. 실행 순서는 파일 순서가 아니라 리소스 참조 관계로 정해진다.

| 파일 | 역할 | 주요 리소스 |
| --- | --- | --- |
| `version.tf` | Terraform `>= 1.11`, AWS provider `~> 6.0` 버전 제한 | `terraform {}` |
| `backend.tf` | 원격 state 위치. V1과 같은 S3 버킷, V2 전용 key, S3 native lock(`use_lockfile`) | `backend "s3"` |
| `providers.tf` | 서울 리전, 계정 고정, 공통 태그. **호스트 그룹·서비스 사양·Secret 매핑의 단일 정의(locals)** | `provider`, `locals.pools`, `locals.services` |
| `variables.tf` | 외부 입력과 검증 규칙(인증서 ARN, 이미지 SHA, 확장 목표, 일정 등) | `variable` |
| `terraform.tfvars.example` | 입력값 예시. 자동 로딩되지 않으며 `-var-file`로 지정 | — |
| `main.tf` | 리소스 없음. 전체 구성 안내와 실행 전제 정리 | — |
| `network.tf` | VPC, 서브넷 6개, IGW, NAT 1개, 라우팅, S3 Gateway Endpoint, SG 8개, ALB·리스너·경로 규칙, 정적 웹 S3 + CloudFront(OAC, SPA 함수) | `aws_vpc`, `aws_lb`, `aws_cloudfront_distribution` 등 |
| `compute.tf` | ECS Cluster, Launch Template, ASG 3개, Capacity Provider, ASG 예약 확장 | `aws_ecs_cluster`, `aws_autoscaling_group`, `aws_ecs_capacity_provider` |
| `user-data.sh.tftpl` | ECS 호스트 부팅 스크립트. 클러스터 등록, 호스트 그룹 속성 지정, Task의 IMDS 접근 차단. 앱 설치·Secret 없음 | — |
| `services.tf` | Task Definition 4개, ECS Service 4개, AI API용 Cloud Map 내부 DNS, 서비스별 환경변수 계약 | `aws_ecs_task_definition`, `aws_ecs_service` |
| `database.tf` | RDS 목표 사양(이관 대상), Redis 서브넷·파라미터 그룹·복제 그룹 | `aws_db_instance`, `aws_elasticache_replication_group` |
| `messaging.tf` | SQS 3개 + DLQ, TLS 강제 정책, (선택) EventBridge Scheduler 알림 발송 Task | `aws_sqs_queue`, `aws_scheduler_schedule` |
| `iam.tf` | 호스트 Role(그룹별), Task Execution Role, 앱 Task Role(서비스별 최소 권한) | `aws_iam_role`, `aws_iam_role_policy` |
| `registry-secret.tf` | SSE·Worker ECR 신규 생성(불변 태그, 푸시 시 스캔), Secrets Manager 항목 5개(값은 Terraform 밖에서 입력) | `aws_ecr_repository`, `aws_secretsmanager_secret` |
| `adoption.tf` | 기존 리소스 조회와 편입. Backend·AI ECR 조회, ECS 최적화 AMI 조회, RDS `import` | `data`, `import` |
| `observability.tf` | 로그 그룹, CloudWatch 경보, ECS 서비스 자동 확장 정책, 예약 확장 | `aws_cloudwatch_metric_alarm`, `aws_appautoscaling_policy` |
| `outputs.tf` | ALB DNS, CloudFront, DB/Redis 엔드포인트, 큐 URL, ECR, Secret ID, Role ARN 출력(비밀값 제외) | `output` |
| `.terraform.lock.hcl` | provider 버전(6.67.0)과 해시 고정. **커밋 대상** | — |
| `.terraform/` | `init`이 내려받은 provider 캐시. **커밋 제외** | — |

### 설계 원칙

- **사양은 한 곳에서 정의**: 인스턴스 타입·Task CPU/메모리·확장 범위는 `providers.tf`의 `locals`에만 둔다. 리소스는 `for_each`로 이 값을 읽는다.
- **비밀값은 state에 넣지 않음**: Secret은 메타데이터만 만들고 값은 콘솔이나 운영 절차로 입력한다. 비밀번호·API 키를 받는 변수를 만들지 않는다.
- **변경 가능한 이미지 태그 금지**: `image_tags`는 7~40자리 commit SHA만 허용한다.
- **실수로 삭제되지 않게 보호**: RDS, 웹 S3, ECR, Secret에 `prevent_destroy`를 건다. ALB와 RDS는 삭제 방지를 켠다.

## 3. 실행 절차

V2는 두 단계로 적용한다.

**1단계 — 인프라 준비 (`enable_services = false`)**
1. V1 state에서 RDS 관리권을 해제한다(실제 DB는 유지). state는 먼저 백업한다.
2. `rds_state_handoff_confirmed = true`로 바꾸고 `terraform plan`에서 RDS 변경 내용(사양, VPC 이동)을 검토한다.
3. `apply`하면 VPC, ALB, ECS 호스트, Redis, SQS, Secret 항목, CloudFront가 생성된다.
4. Secret 값 입력, 앱 DB 계정 생성, DB 마이그레이션, 이미지 push를 진행한다.

**2단계 — 서비스 기동 (`enable_services = true`)**
1. `image_tags`(4개 SHA), `api_origin`, `container_health_commands`(AI/Worker)를 입력한다.
2. `apply`하면 Task Definition, Service, 자동 확장 정책, 서비스 경보가 생성된다.
3. 이후 배포는 이미지 SHA를 바꾸고 `plan`/`apply` → ECS 롤링 배포 순서로 진행한다.

> `enable_services = false`는 비용 스위치가 아니다. EC2, NAT, ALB, RDS, Redis는 1단계부터 과금된다.

## 4. 검증

| 항목 | 방법 | 결과 |
| --- | --- | --- |
| 포맷 | `terraform fmt -check` | 통과 |
| 정적 검증 | `terraform init -backend=false && terraform validate` | 통과(경고 없음) |
| 평가 검증 | AWS에 연결하지 않는 mock provider로 `terraform test`(서비스 ON/OFF, 주요 설정값 assert) | 4/4 통과 |
| 실제 plan | 운영 계정 `terraform plan` | **미실행** — RDS 이관 후 진행 |

## 5. Terraform 범위 밖 (앱·운영 책임)

- Outbox 발행, 멱등 처리, 처리 성공 후 SQS 메시지 삭제
- SSE Heartbeat(ALB idle 120초보다 짧게), 재접속 후 누락 알림 재조회
- Redis Key TTL, Redis 장애 시 DB fallback
- AI/SSE 커스텀 지표(`ActiveRequestsPerTask`, `ActiveConnectionsPerTask`)를 60초마다 발행
- DNS 전환, React 빌드 업로드, CloudFront 무효화, CI/CD OIDC 권한

# KeepGo V2 — 확장된 인프라 구조

## 1. 전체 구조

```
사용자
 ├─ 정적 웹 ── CloudFront (TLS, 캐시, SPA 라우팅) ── S3 (비공개, OAC)
 └─ API/실시간 ── Public ALB (443, 80→443 리다이렉트)
                   ├─ /api/*    → keepgo-backend ──(Cloud Map DNS)──→ keepgo-ai-api
                   ├─ /events/* → keepgo-sse
                   └─ 그 외     → 404

keepgo-backend ── RDS MySQL (서비스 데이터 · Job 원장 · Outbox)
               ├─ Redis (캐시 · 임시 상태 · Pub/Sub)
               └─ Outbox 발행 → SQS (sync / analysis / notification)
                                   ↓
                             keepgo-worker ── 외부 API (YouTube, Gemini, 지도) via NAT
                                   ├─ 결과 → RDS
                                   └─ 진행률·완료 → Redis Pub/Sub → keepgo-sse → 사용자

EventBridge Scheduler (1시간) → 알림 발송 Task → DB 조회 → SQS notification
```

## 2. 네트워크

| 계층 | CIDR (AZ-a / AZ-c) | 배치 | 인터넷 경로 |
| --- | --- | --- | --- |
| Public | `10.20.0.0/24`, `10.20.1.0/24` | ALB, NAT Gateway | IGW |
| Private App | `10.20.10.0/24`, `10.20.11.0/24` | ECS EC2 호스트 | NAT 1개(AZ-a) |
| Private Data | `10.20.20.0/24`, `10.20.21.0/24` | RDS, Redis | 없음 |

- S3 Gateway Endpoint를 App 라우팅에 연결해, ECR 이미지 레이어 다운로드가 NAT를 거치지 않게 한다.
- NAT는 비용 때문에 1개만 둔다. NAT 장애 시 두 AZ 모두 외부 API 호출이 끊기는 것을 운영 한계로 기록한다.

### 보안 그룹 (서비스별 분리, SG 참조 방식)

| 대상 | 허용 소스 | 포트 |
| --- | --- | --- |
| ALB | 0.0.0.0/0 | 80, 443 |
| Backend | ALB SG | 8080 |
| SSE | ALB SG | 8080 |
| AI API | Backend SG | 8000 |
| RDS | Backend, Worker SG | 3306 |
| Redis | Backend, SSE, Worker SG | 6379 |
| 호스트 / Worker | 인바운드 없음 | — |

ECS는 `awsvpc` 모드라 Task마다 별도 ENI와 SG를 갖는다. 같은 EC2에 있어도 Backend와 AI API의 네트워크 권한은 분리된다.

## 3. 컴퓨팅 — ECS on EC2

### 호스트 그룹 (ASG + Capacity Provider)

| 그룹 | 인스턴스 | 평시 | 최대 | 배치 서비스 |
| --- | --- | --- | --- | --- |
| backend | `c7i.large` | 1 | 10 | keepgo-backend, keepgo-ai-api |
| sse | `t3.medium` | 1 | 6 | keepgo-sse |
| worker | `t3.medium` | 1 | 10 | keepgo-worker, 알림 발송 Task |

- AMI: Amazon Linux 2023 ECS 최적화. 디스크는 gp3 30GB(암호화). IMDSv2 필수, hop limit 1.
- Task를 놓을 자리가 부족하면 Capacity Provider가 EC2를 추가한다(목표 사용률 100%, 한 번에 1~2대). 축소는 Task를 먼저 다른 호스트로 옮긴 뒤 진행한다.
- 이 인스턴스들은 ENI가 3개라 **호스트당 Task 2개**까지만 놓을 수 있다. CPU가 남아도 ENI가 모자라면 EC2가 추가된다.

### 서비스

| Service | CPU / 메모리(상한·예약) | 포트 | 노출 | Task 범위 |
| --- | --- | --- | --- | --- |
| keepgo-backend | 1 vCPU / 1536·1024 MiB | 8080 | ALB `/api/*` | 1~4 |
| keepgo-ai-api | 0.5 vCPU / 768·512 MiB | 8000 | 내부 DNS `ai-api.keepgo-v2.internal` | 1~4 |
| keepgo-sse | 0.5 vCPU / 1024·512 MiB | 8080 | ALB `/events/*` | 1~4 |
| keepgo-worker | 1 vCPU / 1536·1024 MiB | — | 없음 (SQS 소비) | 1~4 |

배치 규칙: AZ 분산을 우선하고, 그다음 메모리 기준으로 촘촘히 채운다. 종료 유예(stopTimeout)는 120초다.

## 4. 데이터 계층

| 구성 | 사양 | 주요 설정 |
| --- | --- | --- |
| RDS MySQL 8.4 | `db.t4g.small`, gp3 100GB(최대 1TB 자동 증가) | Single-AZ, 백업 7일, 삭제 방지, 관리자 비밀번호는 RDS가 관리 |
| ElastiCache Redis 7.1 | `cache.t4g.small` × 1 | TLS 필수, 저장 시 암호화, `volatile-lru`, `reserved-memory-percent` 25% |
| SQS Standard × 3 | sync / analysis / notification | Long polling 20초, Visibility 300초, 보관 4일 |
| DLQ × 3 | 각 큐 전용 | 5회 실패 시 이동, 보관 14일 |

- 모든 SQS 큐에 TLS가 아닌 요청을 거부하는 정책을 건다.
- Redis는 유실돼도 복구 가능한 데이터만 담는다. 모든 Key에 TTL을 둔다.

## 5. 권한과 비밀값

| Role | 대상 | 권한 |
| --- | --- | --- |
| Host Role × 3 | EC2 호스트 | ECS 등록, SSM 접속만 (앱 Secret·SQS 권한 없음) |
| Execution Role × 4 | ECS Agent | 자기 ECR pull, 자기 로그 그룹 쓰기, (Backend/Worker) DB 계정 Secret 주입 |
| Task Role × 4 | 앱 코드 | 자기 Secret 조회, `KeepGo/V2` 지표 발행. Backend: SQS 발행. Worker: SQS 수신·삭제·Visibility 변경 |

- Secret: `keepgo/v2/prod/{database, google-oauth, jwt, gemini, maps}`. 값은 Terraform state에 저장되지 않는다.
- Task는 호스트 IMDS에 접근할 수 없어(`ECS_AWSVPC_BLOCK_IMDS`) 호스트 Role을 빌려 쓸 수 없다.

## 6. 자동 확장

```
Application Auto Scaling (Task 수) → Capacity Provider (EC2 수)
```

| 서비스 | 지표 | 초기 목표 |
| --- | --- | --- |
| Backend | `ALBRequestCountPerTarget` + `ECSServiceAverageCPUUtilization` | 분당 600 요청 / CPU 60% |
| AI API | `KeepGo/V2 ActiveRequestsPerTask` (앱이 발행) | Task당 동시 10건 |
| SSE | `KeepGo/V2 ActiveConnectionsPerTask` (앱이 발행) | Task당 1,000 연결 |
| Worker | (3개 큐 대기 메시지 합) ÷ 실행 중 Task 수 | Task당 10건 |

- 확장 대기는 60초, 축소 대기는 300초다. 정책이 여러 개면 하나라도 넘으면 늘리고, 모두 내려가야 줄인다.
- 예약 확장: 알려진 이벤트 전에 ASG(호스트)를 먼저 늘리고, 그다음 서비스 최소 Task를 올린다. 상승·복귀 일정을 함께 정의한다.
- 목표값은 실측 전 시작값이다. 부하 테스트 후 조정한다.

## 7. 배포와 복구

| 항목 | 설정 |
| --- | --- |
| 배포 방식 | ECS 롤링, 정상 Task 100% 유지 + 최대 200%까지 추가 기동 |
| 실패 처리 | Deployment Circuit Breaker → 이전 버전 자동 롤백 |
| ALB Health Check | 30초 간격, 5회 성공 시 투입, 2회 실패 시 제외 |
| 연결 정리 | Deregistration delay 300초 (SSE 연결 정리 시간) |
| Health Check 유예 | 기동 후 180초 (Backend/SSE) |
| AI/Worker 상태 확인 | 컨테이너 healthCheck 명령 (ALB 없음) |
| 이미지 | commit SHA 태그만 허용, 신규 ECR은 불변 태그 |

## 8. 관측

- 로그: `/keepgo/v2/{backend, ai-api, sse, worker}`, 30일 보관. 알림 발송 Task는 Backend 로그 그룹의 `notification-dispatch` 스트림에 쌓인다.

| 경보 | 조건 |
| --- | --- |
| SQS 처리 지연 | 가장 오래된 메시지 > 300초 |
| DLQ 유입 | 메시지 > 0 |
| 서비스 메모리 | > 85% |
| ALB 비정상 Task | Backend/SSE UnHealthyHostCount > 0 |
| ALB 5xx | 분당 > 10 |
| RDS | CPU > 80%, 여유 스토리지 < 10GiB |
| Redis | 메모리 사용률 > 80% |
| Scheduler DLQ | 메시지 > 0 |

경보는 3분 연속 조건을 넘으면 울린다. 알림 대상(`alarm_action_arns`)을 지정하지 않으면 상태 기록만 남는다.

## 9. 가용성 한계 (수용한 위험)

| 단일 장애 지점 | 영향 | V2에서의 판단 |
| --- | --- | --- |
| RDS Single-AZ | DB 장애 시 전체 중단 | 짧은 중단 허용, 백업 7일 |
| Redis 단일 노드 | 캐시·실시간 이벤트 중단, DB 부하 증가 | 앱이 DB fallback |
| NAT 1개 | 외부 API 호출 전체 중단 | 비용 우선 |
| 평시 Task 1개 | 장애 시 ECS가 교체할 때까지 중단 | 피크에는 예약 확장으로 2개 이상 |

V2는 **중단 가능성을 수용하면서 확장과 복구를 자동화하는 단계**다.

# KeepGo V2 — 확장된 인프라 구조

## 1. 전체 구조

```
사용자
 ├─ 정적 웹 ── CloudFront (TLS, 캐시, SPA 라우팅) ── S3 (비공개, OAC)
 └─ API/실시간 ── Public ALB (443, 80→443 리다이렉트)
                   ├─ /api/*    → keepgo-backend ──(Cloud Map DNS)──→ keepgo-ai-api
                   ├─ /events/* → keepgo-sse
                   └─ 그 외     → 404

keepgo-backend ── RDS MySQL (서비스 데이터 · Job 원장 · Outbox)
               ├─ Redis (캐시 · 임시 상태 · Pub/Sub)
               └─ Outbox 발행 → SQS (sync / analysis / notification)
                                   ↓
                             keepgo-worker ── 외부 API (YouTube, Gemini, 지도) via NAT
                                   ├─ 결과 → RDS
                                   └─ 진행률·완료 → Redis Pub/Sub → keepgo-sse → 사용자

EventBridge Scheduler (1시간) → 알림 발송 Task → DB 조회 → SQS notification
```

## 2. 네트워크

| 계층 | CIDR (AZ-a / AZ-c) | 배치 | 인터넷 경로 |
| --- | --- | --- | --- |
| Public | `10.20.0.0/24`, `10.20.1.0/24` | ALB, NAT Gateway | IGW |
| Private App | `10.20.10.0/24`, `10.20.11.0/24` | ECS EC2 호스트 | NAT 1개(AZ-a) |
| Private Data | `10.20.20.0/24`, `10.20.21.0/24` | RDS, Redis | 없음 |

- S3 Gateway Endpoint를 App 라우팅에 연결해, ECR 이미지 레이어 다운로드가 NAT를 거치지 않게 한다.
- NAT는 비용 때문에 1개만 둔다. NAT 장애 시 두 AZ 모두 외부 API 호출이 끊기는 것을 운영 한계로 기록한다.

### 보안 그룹 (서비스별 분리, SG 참조 방식)

| 대상 | 허용 소스 | 포트 |
| --- | --- | --- |
| ALB | 0.0.0.0/0 | 80, 443 |
| Backend | ALB SG | 8080 |
| SSE | ALB SG | 8080 |
| AI API | Backend SG | 8000 |
| RDS | Backend, Worker SG | 3306 |
| Redis | Backend, SSE, Worker SG | 6379 |
| 호스트 / Worker | 인바운드 없음 | — |

ECS는 `awsvpc` 모드라 Task마다 별도 ENI와 SG를 갖는다. 같은 EC2에 있어도 Backend와 AI API의 네트워크 권한은 분리된다.

## 3. 컴퓨팅 — ECS on EC2

### 호스트 그룹 (ASG + Capacity Provider)

| 그룹 | 인스턴스 | 평시 | 최대 | 배치 서비스 |
| --- | --- | --- | --- | --- |
| backend | `c7i.large` | 1 | 10 | keepgo-backend, keepgo-ai-api |
| sse | `t3.medium` | 1 | 6 | keepgo-sse |
| worker | `t3.medium` | 1 | 10 | keepgo-worker, 알림 발송 Task |

- AMI: Amazon Linux 2023 ECS 최적화. 디스크는 gp3 30GB(암호화). IMDSv2 필수, hop limit 1.
- Task를 놓을 자리가 부족하면 Capacity Provider가 EC2를 추가한다(목표 사용률 100%, 한 번에 1~2대). 축소는 Task를 먼저 다른 호스트로 옮긴 뒤 진행한다.
- 이 인스턴스들은 ENI가 3개라 **호스트당 Task 2개**까지만 놓을 수 있다. CPU가 남아도 ENI가 모자라면 EC2가 추가된다.

### 서비스

| Service | CPU / 메모리(상한·예약) | 포트 | 노출 | Task 범위 |
| --- | --- | --- | --- | --- |
| keepgo-backend | 1 vCPU / 1536·1024 MiB | 8080 | ALB `/api/*` | 1~4 |
| keepgo-ai-api | 0.5 vCPU / 768·512 MiB | 8000 | 내부 DNS `ai-api.keepgo-v2.internal` | 1~4 |
| keepgo-sse | 0.5 vCPU / 1024·512 MiB | 8080 | ALB `/events/*` | 1~4 |
| keepgo-worker | 1 vCPU / 1536·1024 MiB | — | 없음 (SQS 소비) | 1~4 |

배치 규칙: AZ 분산을 우선하고, 그다음 메모리 기준으로 촘촘히 채운다. 종료 유예(stopTimeout)는 120초다.

## 4. 데이터 계층

| 구성 | 사양 | 주요 설정 |
| --- | --- | --- |
| RDS MySQL 8.4 | `db.t4g.small`, gp3 100GB(최대 1TB 자동 증가) | Single-AZ, 백업 7일, 삭제 방지, 관리자 비밀번호는 RDS가 관리 |
| ElastiCache Redis 7.1 | `cache.t4g.small` × 1 | TLS 필수, 저장 시 암호화, `volatile-lru`, `reserved-memory-percent` 25% |
| SQS Standard × 3 | sync / analysis / notification | Long polling 20초, Visibility 300초, 보관 4일 |
| DLQ × 3 | 각 큐 전용 | 5회 실패 시 이동, 보관 14일 |

- 모든 SQS 큐에 TLS가 아닌 요청을 거부하는 정책을 건다.
- Redis는 유실돼도 복구 가능한 데이터만 담는다. 모든 Key에 TTL을 둔다.

## 5. 권한과 비밀값

| Role | 대상 | 권한 |
| --- | --- | --- |
| Host Role × 3 | EC2 호스트 | ECS 등록, SSM 접속만 (앱 Secret·SQS 권한 없음) |
| Execution Role × 4 | ECS Agent | 자기 ECR pull, 자기 로그 그룹 쓰기, (Backend/Worker) DB 계정 Secret 주입 |
| Task Role × 4 | 앱 코드 | 자기 Secret 조회, `KeepGo/V2` 지표 발행. Backend: SQS 발행. Worker: SQS 수신·삭제·Visibility 변경 |

- Secret: `keepgo/v2/prod/{database, google-oauth, jwt, gemini, maps}`. 값은 Terraform state에 저장되지 않는다.
- Task는 호스트 IMDS에 접근할 수 없어(`ECS_AWSVPC_BLOCK_IMDS`) 호스트 Role을 빌려 쓸 수 없다.

## 6. 자동 확장

```
Application Auto Scaling (Task 수) → Capacity Provider (EC2 수)
```

| 서비스 | 지표 | 초기 목표 |
| --- | --- | --- |
| Backend | `ALBRequestCountPerTarget` + `ECSServiceAverageCPUUtilization` | 분당 600 요청 / CPU 60% |
| AI API | `KeepGo/V2 ActiveRequestsPerTask` (앱이 발행) | Task당 동시 10건 |
| SSE | `KeepGo/V2 ActiveConnectionsPerTask` (앱이 발행) | Task당 1,000 연결 |
| Worker | (3개 큐 대기 메시지 합) ÷ 실행 중 Task 수 | Task당 10건 |

- 확장 대기는 60초, 축소 대기는 300초다. 정책이 여러 개면 하나라도 넘으면 늘리고, 모두 내려가야 줄인다.
- 예약 확장: 알려진 이벤트 전에 ASG(호스트)를 먼저 늘리고, 그다음 서비스 최소 Task를 올린다. 상승·복귀 일정을 함께 정의한다.
- 목표값은 실측 전 시작값이다. 부하 테스트 후 조정한다.

## 7. 배포와 복구

| 항목 | 설정 |
| --- | --- |
| 배포 방식 | ECS 롤링, 정상 Task 100% 유지 + 최대 200%까지 추가 기동 |
| 실패 처리 | Deployment Circuit Breaker → 이전 버전 자동 롤백 |
| ALB Health Check | 30초 간격, 5회 성공 시 투입, 2회 실패 시 제외 |
| 연결 정리 | Deregistration delay 300초 (SSE 연결 정리 시간) |
| Health Check 유예 | 기동 후 180초 (Backend/SSE) |
| AI/Worker 상태 확인 | 컨테이너 healthCheck 명령 (ALB 없음) |
| 이미지 | commit SHA 태그만 허용, 신규 ECR은 불변 태그 |

## 8. 관측

- 로그: `/keepgo/v2/{backend, ai-api, sse, worker}`, 30일 보관. 알림 발송 Task는 Backend 로그 그룹의 `notification-dispatch` 스트림에 쌓인다.

| 경보 | 조건 |
| --- | --- |
| SQS 처리 지연 | 가장 오래된 메시지 > 300초 |
| DLQ 유입 | 메시지 > 0 |
| 서비스 메모리 | > 85% |
| ALB 비정상 Task | Backend/SSE UnHealthyHostCount > 0 |
| ALB 5xx | 분당 > 10 |
| RDS | CPU > 80%, 여유 스토리지 < 10GiB |
| Redis | 메모리 사용률 > 80% |
| Scheduler DLQ | 메시지 > 0 |

경보는 3분 연속 조건을 넘으면 울린다. 알림 대상(`alarm_action_arns`)을 지정하지 않으면 상태 기록만 남는다.

## 9. 가용성 한계 (수용한 위험)

| 단일 장애 지점 | 영향 | V2에서의 판단 |
| --- | --- | --- |
| RDS Single-AZ | DB 장애 시 전체 중단 | 짧은 중단 허용, 백업 7일 |
| Redis 단일 노드 | 캐시·실시간 이벤트 중단, DB 부하 증가 | 앱이 DB fallback |
| NAT 1개 | 외부 API 호출 전체 중단 | 비용 우선 |
| 평시 Task 1개 | 장애 시 ECS가 교체할 때까지 중단 | 피크에는 예약 확장으로 2개 이상 |

V2는 **중단 가능성을 수용하면서 확장과 복구를 자동화하는 단계**다.