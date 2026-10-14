# [M15] IaC 업데이트 및 확장된 인프라 구조 문서화

## IaC 업데이트

<aside>
🗣

4단계 설계 문서를 바탕으로 정한 V2 구조를 Terraform으로 옮겼습니다. V1 IaC는 단일 EC2와 Docker Compose를 관리하는 구성이었습니다. V2 IaC 에서는 서비스 분리, 자동 확장, 무중단 배포, 네트워크 계층 분리를 코드로 정의합니다.

</aside>

### 1. V1 대비 V2 변경점 요약

| 구분 | V1(Terraform-v1) | V2(Terraform-v2) |
| --- | --- | --- |
| 네트워크 | 기본 Default VPC | 신규 VPC 10.20.0.0/16
2AZ x Public/App/Data 6개 서브넷 |
| 진입점 | Public EC2 (Nginx, 80/443) | Public ALB(API) + CloudFront/S3(정적웹) |
| 컴퓨팅 | EC2 1대 + Docker Compose | ECS on EC2 + ASG |
| 큐 | DB가 Job Queue 겸용 | SQS Standard 3개 + DLQ |
| 캐시  | 없음 | Elastic Redis |
| DB | keepgo-db-v1(micro) | 같은 DB를 V2 state로 이관 |
| 배포  | Recreate | ECS 롤링 |

→ 관리권을 넘기는 대상은 RDS 하나

---

### 2. 작업 배경

<aside>
🗣

`V1 IaC에서 왜 그대로 확장하지 않았나요?`

네트워크 : V1은 기존 Default VPC를 조회해 사용했습니다. Default VPC에는 Public 서브넷만 있어서 앱과 DB를 Private으로 옮길 수 없다.

컴퓨팅 : V1은 기존 EC2 1대를 import해 관리했습니다. 고정된 리소스라 자동 확장과 교체를 표현할 수 없었습니다.

앱 실행 : V1은 Compose로 서버 안에 컨테이너를 실행하였는데, 서버가 여러 대가 되면 같은 버전을 맞추고 장애 서버를 교체하는 일을 사람이 해야합니다.

→ 따라서 V1 코드를 수정하는 대신, 별도 디렉터리와 별도 state로 V2를 새로 작성할 예정입니다.

`단순히 V1 코드를 변경하면 모두 가능한 것들 아닌가요?`

모두 가능합니다. 하지만 제가 이런 방식을 선택한 것은 바로 기존 운영 서비스의 안정성을 확보하기 위해서 입니다. 위의 3가지 이유는 바로 기존 리소스를 건드렸을 때 교체와 삭제 과정에서 운영 인프라에 영향이 생기기 때문입니다. 따라서 V2 state를 별도로 관리하여 개별적으로 구축하고 검증한 뒤 점진적 이사하기 위해서 입니다.

</aside>

의문점 - DB를 옮기는 방법

| 방법 | DB 중단 | 데이터 복사 |
| --- | --- | --- |
| 기존 RDS의 VPC 변경 | 발생 | 불필요 |
| 스냅샷으로 신규 RDS 복원 | 전환 시 발생 가능 | 필요 |
| AWS DMS + CDC | 최소화 가능 | 자동 복제 |

Terraform 관점에서 V1과 V2의 State를 분리하면서, 기존 RDS의 데이터와 리소스 소유권을 어떻게 관리할 것인지 고민해보기

#### 2.1 제외 사항

| 항목 | 담당 |
| --- | --- |
| Secret 실제 값 입력 | 담당자 작업 |
| 도메인 DNS 전환, ACM 인증서 발급 | 담당자 작업 |
| CloudFront 캐시 무효화 | CI/CD |
| 배포 Role과 권한, 배포 workflow | CI/CD(기존 권한 및 작업) |
| Outbox, Redis TTL | 애플리케이션 |

#### 2.2 작성 원칙

- **설계 문서 및 개발 1:1 대응** : 문서와 개발하면서 다르게 정한 부분은 기록합니다.
- **사양은 한 곳에서 관리** : V1 Terraform과 같이 providers.tf에서 관리
- **비밀값은 코드와 state에서 제외** : Secret값은 저장 항목(목록)만 만들고 Terraform 밖에서 처리합니다.
- **중요 값 보호** : RDS, S3, ECR, Secret에는 prevent_destory를 걸어 보호합니다.
- **plan** : 반드시 plan전에 한번 더 확인과 유효성 검사를 진행하여서 apply 전에 막는 것을 목표로 합니다.

### 3. 기존 리소스 처리 방침

| 리소스 | 처리 | 비고 |
| --- | --- | --- |
| Terraform state | 같은 S3 버킷, 별도 key | 같은 리소스를 두 state가 관리하면서 서로의 변경을 되돌리기 위해서 |
| v1 EC2 · EIP | 편입하지 않음 | 전환 후 V1 쪽에서 정리하기(사양이 다르기 때문에) |
| RDS | 추후 결정 | 추후 결정 |
| Backend · AI ECR | 조회 전용 | 운영 CI가 관리하는 곳이라 V2가 선점하는 것을 방지 |
| SSE | 신규 생성 | 신규 서비스 |
| Secret | V2 전용 이름으로 신규 생성 | 여유가 있다면 분리해서 진행 |
| 리소스 이름 | `keepgo-v2-리소스명` | ‘’ |

### 4. 적용 절차(변경 사항 수정)

서비스는 Secret, DB 계정, 이미지가 준비돼야 뜰 수 있다. 그래서 인프라와 서비스를 두 단계로 나눠 적용한다.

1단계 : 인프라 준비(enable_service = false)

1. V1 state 백업 후 RDS 관리권 해제
2. rds_state_handoff_confirmed = true, ACM 인증서 ARN 입력
3. terraform plan 검토(특히 RDS 변경 내용) 후 apply
4. Secret 값 입력, DB 앱 계정 생성, 마이그레이션, 이미지 push

2단계 : 서비스 기동(enable_service = true)

1. 이미지 SHA 4개, api_origin, AI·Worker 헬스체크 명령 입력
2. apply로 Task Definition, Service, 자동 확장 정책, 서비스 경보 생성
3. 이후 배포는 이미지 SHA 변경 → plan/apply → ECS 롤링 배포

> enable_service = false는 비용을 끄는 스위치가 아니다. EC2, NAT, ALB, RDS, Redis는 1단계부터 과금된다.
> 

### 5. 사전 준비물

| 항목 | 필요 시점 | 비고 |
| --- | --- | --- |
| 서울 리전 ACM 인증서(API 도메인) | 1단계 | 검증 완료 |
| us-east-1 ACM 인증서(웹 도메인) | 1단계 | 없으면 CloudFront로 |
| V2 state key 접근 권한 | 1단계 | 실행 Role에 Get/Put, lock 파일 권한 |
| V1 RDS 관리권 해체 | 1단계 | state 백업 선행 |
| Secret 값 5종 | 2단계 | database, goolge-oauth, jwt, gemini, maps |
| 4개 서비스 이미지(commit SHA) | 2단계 | SSE·Worker는 신규 ECR |
| AI·Worker 헬스체크 명령 | 2단계 | 이미지 안에서 실제로 동작하는 명령 |

#### 고려사항

1. 프론트엔드 호스팅 방식 - 정적 S3 + CloudFront로 제공. 
2. Worker와 SSE는 아직 코드가 없음(담당: BE)
    - 설계·테라폼 : keepgo-worker, keepgo-sse를 별로 이미지 · 별도 ECR로 둔다.
3. Stateless화 - 복제본 2개 시
    - BE Caffeine 캐시 - Task마다 캐시가 따로라 배포할 때마다 로그아웃되고, Task 간 결과가 다름 - Redis
    - BE /app/uploads 로컬 저장 - 다른 Task나 교체된 Task에서 파일이 사라짐- S3
4. RDS VPC 이동과 전환 순서가 출돌함
    - 테라폼은 이관할 때 RDS를 새 V2 VPC의 서브넷 그룹으로 옮깁니다. 옮기는 순간 V1 EC2(Default VPC)에서 DB로 가는 경로가 없어져 V1 서비스가 중단됩니다.
    - 결정할 것
        1. 사양 변경 후에 VPC 이동은 최종 전환 때
        2. V1 Default VPC와 V2 VPC를 Peering으로 잠시 연결합니다.
5. 배포 실행 - 테라폼 : Task Definition의 이미지 SHA를 Terraform 변수로 관리합니다. 배포 = plan/apply
    - 결정할 것
        1. CD가 Manifest 값을 tfvars로 넘겨 terraform apply를 실행합니다.
        2. CD가 ECS를 직접 갱신하고, Terraform은 이미지 변경을 무시합니다.
6. Secret 전달 방식
    - 테라폼 : DB 계정만 ECS가 환경변수로 넣습습니다. 나미지는 *_SECRET_ID만 넘기고 서비스가
    - 실제 BE : AWS SDK가 없습니다. 그래서 Secret ID를 받아도 아무것도 하지 않습니다.
7. 환경 변수 명이 서로 다름
    
    
    | 테라폼이 넣는 값 | 앱이 실제로 읽는 값 |
    | --- | --- |
    | AI_API_BASE_URL | AI_SERVER_API_ADDRESS |
    | GOOGLE_OAUTH_SECRET_ID | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
    | MAPS_SECRET_ID | `VWORLD_API_KEY` / AI: 네이버 지도 키 (**지도 API가 BE와 AI에서 다름**) |
    | GEMINI_SECRET_ID | `PRING_PROFILES_ACTIVE` = prod / sse / worker’ |
8. ALB 경로와 로그인 흐름
    - ALB는 /api/*와 /events/*만 전달하고 나머지는 404응답 표현
9. SSE 인증
    - 브라우저 기본 EventSource는 Authoization 헤더를 보낼 수 없습니다.

### HCL 작성

1. `variables.tf`

KeepGo V2 인프라가 외부에서 어떤 설정값을 받아서 동작할지 정의한 입력 명세서

```hcl
variable "aws_account_id" {
    type = string
    default = "602601433533"

    validation {
        condition = var.aws_account_id == "602601433533"
        error_message = "KeepGo 계정 602601433533만 지원합니다."
    }
}
```

`plan에서 검사하는데 왜 condition으로 검사를 하나요?`

검사는 plan에서 하는 건 맞지만 condition은 plan에게 “무엇을 검사할지” 알려주고, error_message는 그 검사가 실패했을 때 “왜 실패했는지” 알려주는 것입니다.

`그냥 resource로 구조를 정의하면 되는데 왜 variable이란 변수를 선언하나요?`

바로 차이는 값을 어디에서 관리하냐의 차이입니다. 오히려 작은 프로젝트는 이해하기 쉬울수도 있습니다. 하지만 dev/prod를 나누는 순간 코드 자체를 수정해야합니다. 그래서 변수는 리소스를 만들기 위해 반드시 필요한 것이 아니라, 리소스 코드와 설정값을 분리하기 위해 사용하는 것입니다.

**2. `security.tf`**

각 서비스별 SG 보안그룹을 정의합니다. 애플리케이션 계층의 outbound 통신은 Private Subnet의 Route Table과 NAT Gateway를 통해 수행합니다.

```
locals {
  # 대상 SG ← 출발 SG : 포트
  sg_ingress = {
    backend-from-alb = { target = "backend", source = "alb", port = local.service_ports.backend }
    ai-from-backend  = { target = "ai-api", source = "backend", port = local.service_ports.ai-api }
    rds-from-backend = { target = "rds", source = "backend", port = 3306 }
  }
}
```

`왜 IP 대역이 아니라 보안 그룹을 출발지로 지정하나요?`

ECS Task는 뜰 때마다 IP가 바뀝니다. 보안 그룹을 출발지로 지정하면 IP와 상관없이 “Backend SG를 가진 Task만 DB에 접근”처럼 역할 기준으로 허용할 수 있습니다.

`ALB는 왜 0.0.0.0/0이 아니라 CloudFront만 허용하나요?`

웹과 API를 CloudFront 한 도메인으로 묶었기 때문입니다. AWS가 관리하는 CloudFront IP 목록(prefix list)만 허용해서 인터넷에서 ALB로 직접 들어오는 경로를 막습니다.

**3. `alb.tf`**

API 요청을 받는 Public ALB를 정의합니다. 경로별로 Backend·SSE Target Group에 전달하고, 정의되지 않은 경로는 404로 응답합니다.

```
locals {
  listener_rules = {
    sse     = { priority = 10, paths = ["/events/*"] }
    backend = { priority = 20, paths = ["/api/*", "/oauth2/*", "/login/oauth2/*", "/public/*"] }
  }
}
```

`기본 응답을 왜 404로 두나요?`

규칙에 없는 경로가 Backend로 흘러가지 않게 하기 위해서입니다. 허용한 경로만 앱에 도달합니다.

`idle_timeout은 왜 120초인가요?`

SSE처럼 연결을 오래 유지하는 요청이 중간에 끊기지 않게 하기 위해서입니다. 앱의 heartbeat 간격은 이보다 짧아야 합니다.

**4. `cdn.tf`**

CloudFront 한 도메인에서 경로로 요청을 나눕니다. 페이지는 비공개 S3에서, `/api/*` 등은 ALB에서 응답합니다.

```
dynamic "ordered_cache_behavior" {
  for_each = local.api_paths
  content {
    path_pattern             = ordered_cache_behavior.value
    target_origin_id         = "api"
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer.id
  }
}
```

`API 경로는 왜 캐시를 끄나요?`

API 응답에는 사용자별 데이터가 들어 있습니다. 캐시하면 A 사용자의 응답이 B 사용자에게 보일 수 있어서, 캐시를 끄고 헤더·쿠키를 그대로 ALB로 넘깁니다.

`S3는 왜 비공개인데 접근이 되나요?`

OAC(Origin Access Control)로 CloudFront만 S3를 읽을 수 있게 했습니다. S3 주소로 직접 접근하면 거부됩니다.

**5. `outputs.tf`**

다음 계층과 CI, 팀원이 사용할 식별자(VPC, ALB, 큐 주소, Redis 주소, 배포 Role 등)를 출력합니다.

```
output "queues" {
  value = {
    urls = { for key, queue in aws_sqs_queue.main : key => queue.url }
    dlqs = { for key, queue in aws_sqs_queue.dlq : key => queue.url }
  }
}
```

`output은 왜 필요한가요?`

`terraform output`만으로 콘솔을 뒤지지 않고 값을 확인할 수 있습니다. CI에 넣을 배포 Role ARN이나 BE에 전달할 큐 주소를 여기서 꺼냅니다. 비밀값 자체는 출력하지 않고 Secret의 ARN만 출력합니다.

**6. `versions.tf`**

Terraform과 AWS Provider의 버전 범위를 고정합니다.

```
terraform {
  required_version = ">= 1.11.0, < 2.0.0"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}
```

`버전을 왜 고정하나요?`

팀원마다 버전이 다르면 같은 코드로도 plan 결과가 달라질 수 있습니다. `~> 6.0`은 6.x까지만 허용하고, 큰 변경이 있는 7.0은 막는다는 뜻입니다.

`왜 1.11 이상인가요?`

`backend.tf`의 S3 자체 잠금(`use_lockfile`)이 1.11부터 정식 기능이기 때문입니다.

**7. `backend.tf`**

Terraform state 파일을 S3에 암호화해서 저장하고, 동시 실행을 잠금으로 막습니다.

```
backend "s3" {
  bucket       = "keepgo-terraform-602601433533-ap-northeast-2-an"
  key          = "v2/prod/terraform.tfstate"
  encrypt      = true
  use_lockfile = true
}
```

`state를 왜 로컬이 아니라 S3에 두나요?`

state는 "지금 AWS에 무엇이 만들어져 있는지"를 기록한 파일입니다. 로컬에 두면 팀원끼리 공유가 안 되고, 노트북을 잃어버리면 기록도 사라집니다.

`잠금은 왜 필요한가요?`

두 사람이 동시에 apply하면 state가 꼬일 수 있습니다. 한 명이 실행하는 동안 다른 실행은 기다리게 합니다. DynamoDB 테이블 없이 S3만으로 잠급니다.

**8. `providers.tf`**

AWS 리전(서울)과 허용 계정, 모든 리소스에 붙는 공통 태그, 파일 전체에서 쓰는 고정값(이름, AZ, 포트)을 정의합니다.

```
provider "aws" {
  region              = "ap-northeast-2"
  allowed_account_ids = [var.aws_account_id]
  default_tags {
    tags = { Project = "keepgo", Version = "v2", ManagedBy = "Terraform" }
  }
}
```

`default_tags는 왜 쓰나요?`

리소스마다 태그를 쓰지 않아도 모든 리소스에 자동으로 붙습니다. 비용 탐색기에서 V2 비용만 따로 볼 수 있고, Terraform으로 만든 리소스인지 바로 구분됩니다.

`locals와 variable은 무엇이 다른가요?`

variable은 밖에서 바꿀 수 있는 입력값이고, locals는 코드 안에서만 쓰는 고정값입니다. 이름(`keepgo-v2`)이나 포트처럼 환경마다 바뀌지 않는 값은 locals에 둡니다.

**9. `vpc.tf`**

2개 AZ에 public / app / data 3계층 서브넷을 만들고, 계층별 라우팅을 정의합니다. app 계층만 NAT로 외부에 나가고, data 계층에는 인터넷 경로가 없습니다.

```
locals {
  # 10.20.0~1 = public / 10.20.10~11 = app / 10.20.20~21 = data
  tier_offsets = { public = 0, app = 10, data = 20 }
}
```

`서브넷을 왜 3계층으로 나누나요?`

외부에 노출되는 ALB(public), 앱(app), DB·Redis(data)를 분리해서 계층마다 다른 라우팅을 적용하기 위해서입니다. DB는 인터넷으로 나가는 경로 자체가 없습니다.

`NAT는 왜 1개인가요?`

비용 때문입니다. NAT는 시간당 과금되는데, AZ마다 두면 비용이 2배가 됩니다. 대신 AZ-a 장애 시 두 AZ 모두 외부 API 호출이 끊기는 점을 운영 한계로 기록합니다.

`S3 Gateway Endpoint는 왜 추가했나요?`

무료이고, ECR 이미지 레이어와 S3 트래픽이 NAT를 거치지 않게 해서 NAT 데이터 처리 비용을 줄입니다.

**10. `redis.tf`**

캐시·임시 상태·SSE Pub/Sub에 쓸 ElastiCache Redis를 data 서브넷에 단일 노드로 만듭니다.

```
resource "aws_elasticache_replication_group" "main" {
  engine                     = "redis"
  node_type                  = "cache.t4g.small"
  num_cache_clusters         = 1
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  transit_encryption_mode    = "required"
}
```

`왜 단일 노드이고 스냅샷도 없나요?`

Redis에는 유실돼도 다시 요청하거나 DB에서 다시 읽으면 복구되는 데이터만 둡니다. 그래서 복제본과 백업 비용을 쓰지 않습니다.

`TLS는 왜 필수로 두나요?`

토큰이나 대화 상태 같은 민감한 값이 오가기 때문입니다. `required`로 두면 암호화되지 않은 접속은 거부되므로, 앱도 반드시 TLS로 접속해야 합니다.

### ECS.tf(코드에 따른 변경사항 존재 - 추후 수정)

```hcl
# 흐름: ECS Cluster → 호스트 Role → 호스트 그룹 3개(Launch Template + ASG) → Capacity Provider.
resource "aws_ecs_cluster" "main" {
  name = local.name

  # Worker 확장 지표(RunningTaskCount)가 여기서 나온다. 지표 수만큼 CloudWatch 요금이 붙는다.
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

locals {
  # 호스트당 Task 최대 2개(ENI 3개 - 호스트용 1개). max는 "서비스 최대 Task + 배포 중 추가분" 기준이다.
  pools = {
    backend = { instance_type = "c7i.large", min = 1, max = 6 } # backend 4 + ai-api 4, 배포 +4
    sse     = { instance_type = "t3.medium", min = 1, max = 4 } # sse 4, 배포 +4
    worker  = { instance_type = "t3.medium", min = 1, max = 5 } # worker 4 + 알림 1, 배포 +4
  }
}

# 호스트는 ECS 등록과 SSM 접속만 한다. 앱 권한은 Task Role(다음 계층)이 따로 가진다.
resource "aws_iam_role" "ecs_host" {
  name = "${local.name}-ecs-host"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ecs_host" {
  for_each = toset([
    "arn:aws:iam::aws:policy/service-role/AmazonEC2ContainerServiceforEC2Role",
    "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore",
  ])

  role       = aws_iam_role.ecs_host.name
  policy_arn = each.key
}

resource "aws_iam_instance_profile" "ecs_host" {
  name = "${local.name}-ecs-host"
  role = aws_iam_role.ecs_host.name
}

# --
# AWS가 관리하는 최신 ECS 최적화 Amazon Linux 2023 AMI.
data "aws_ssm_parameter" "ecs_ami" {
  name = "/aws/service/ecs/optimized-ami/amazon-linux-2023/recommended/image_id"
}

resource "aws_launch_template" "ecs" {
  for_each = local.pools

  name_prefix            = "${local.name}-${each.key}-"
  image_id               = nonsensitive(data.aws_ssm_parameter.ecs_ami.value)
  instance_type          = each.value.instance_type
  vpc_security_group_ids = [aws_security_group.main["ecs-host"].id]

  iam_instance_profile { name = aws_iam_instance_profile.ecs_host.name }

  user_data = base64encode(templatefile("${path.module}/user-data.sh.tftpl", {
    cluster_name = aws_ecs_cluster.main.name
    pool_name    = each.key
  }))

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_type           = "gp3"
      volume_size           = 30
      encrypted             = true
      delete_on_termination = true
    }
  }

  metadata_options {
    http_endpoint               = "enabled"
    http_tokens                 = "required"
    http_put_response_hop_limit = 1
  }

  # t3는 크레딧을 다 쓰면 느려진다(standard). unlimited는 초과분이 과금된다.
  dynamic "credit_specification" {
    for_each = startswith(each.value.instance_type, "t") ? [1] : []
    content { cpu_credits = "standard" }
  }

  tag_specifications {
    resource_type = "instance"
    tags          = { Name = "${local.name}-${each.key}", Pool = each.key }
  }
}

resource "aws_autoscaling_group" "ecs" {
  for_each = local.pools

  name                = "${local.name}-${each.key}"
  vpc_zone_identifier = local.subnet_ids.app
  min_size            = each.value.min
  max_size            = each.value.max
  desired_capacity    = each.value.min

  health_check_type         = "EC2"
  health_check_grace_period = 300
  default_instance_warmup   = 300

  # Task가 있는 호스트를 ASG가 임의로 줄이지 못하게 한다. 축소는 Capacity Provider가 Task를 옮긴 뒤 한다.
  protect_from_scale_in = true

  launch_template {
    id      = aws_launch_template.ecs[each.key].id
    version = aws_launch_template.ecs[each.key].latest_version
  }

  tag {
    key                 = "AmazonECSManaged"
    value               = "true"
    propagate_at_launch = true
  }

  # 대수는 Capacity Provider가 조절한다. Terraform이 되돌리지 않게 한다.
  lifecycle {
    ignore_changes = [desired_capacity]
  }

  depends_on = [aws_route.app_nat, aws_iam_role_policy_attachment.ecs_host]
}

resource "aws_ecs_capacity_provider" "pool" {
  for_each = local.pools

  name = "${local.name}-${each.key}"

  auto_scaling_group_provider {
    auto_scaling_group_arn         = aws_autoscaling_group.ecs[each.key].arn
    managed_termination_protection = "ENABLED"
    managed_draining               = "ENABLED"

    managed_scaling {
      status                    = "ENABLED"
      target_capacity           = 100
      minimum_scaling_step_size = 1
      maximum_scaling_step_size = 2
      instance_warmup_period    = 300
    }
  }
}

resource "aws_ecs_cluster_capacity_providers" "main" {
  cluster_name       = aws_ecs_cluster.main.name
  capacity_providers = [for provider in aws_ecs_capacity_provider.pool : provider.name]
}
```

- 컨테이너들을 실행할 EC2 서버와 ECS 관리 체계를 구성하는 코드

**EC2** : 실제 CPU와 메모리를 제공하는 서버

**ECS Clouster** : 여서 서버와 Task를 관리하는 논리적 공간

**ASG** : EC2 서버 대수를 조절하는 기능

**Capacity Porvider** : ECS가 ASG의 서버 자원을 사용하도록 연결하는 기능

**Task / Service** : 이후에 추가할 실제 애플리케이션 실행 및 유지 관리 단위

!image.png

#### 구성요소

- `aws_ecs_cluster.main` - 전체 ECS 관리 공간
- `local.pools` - 서버 그룹별 사양과 최소/최대 대수 정의
- `aws_iam_role.ecs_host` - EC2가 ECS와 SSM을 사용할 권한
- `aws_iam_instance_profile.ecs_host` - EC2에 IAM Role 부착
- `data.aws_ssm_parameter.ecs_ami` : ECS 최적화 AMI 조회
- `aws_launch_template.ecs` - EC2를 어떤 설정으로 생성할지 정의
- `aws_autoscaling_group.ecs`- 서버 생성 및 대수 조절
- `aws_ecs_capacity_provider.pool` - ECS와 각 ASG 연결
- `aws_ecs_cluster_capacity_providers.main` - Cluster에 3개 Capacity Provider 등록 → 중요! ECS가 해당 ASG의 서버 자원을 사용하고, 필요에 따라 용량을 조절하도록 해결해주는 역할

추가 설계 사항

Task Definition 설계

<aside>
🗣

ECS Cluster와 EC2 서버를 만들었다고 자동으로 Backend가 실행되지는 않습니다. ECS는 아직 어떤 Docker 이미지를 실행해야 하는지, CPU와 메모리를 얼마나 줄지, 어떤 포트를 사용해야하는지 모릅니다.

</aside>

| 서비스 | 전략 | 우선순위 | 이유 |
| --- | --- | --- | --- |
| Backend · AI · SSE | AZ Spread → 메모리 Binpack | 가용성 | 사용자 요청을 받음. 한 AZ가 죽어도 다른 AZ의 Task가 처리 |
| Worker | 메모리 Binpack | 비용 | 중단돼도 SQS가 메시지를 보관했다가 재처리. 적은 호스트에 몰아 담아 빈 호스트를 줄임 |

호스트 수 (Capacity Provider)

| 그룹 | 인스턴스 | 대수 | 구매 방식 |
| --- | --- | --- | --- |
| backend | `c7i.large` | 최대 6 | 온디맨드 |
| sse | `t3.medium` | 최대 4 | 온디맨드 |
| worker | `t3.medium` / `t3a.medium` | 현재 고정 없음 | 첫 1대 온디맨드, 나머지 Spot |

### 인프라에서 정한 것

`타임아웃, 헬스체크 주기, 확장 기준, 알람 임계값 등`

1. 타임아웃

| 구간 | 값 | 의미 |
| --- | --- | --- |
| CloudFront → ALB 응답 대기 | 60초 | ALB가 60초 동안 아무것도 안 보내면 504 |
| CloudFront → ALB 연결 유지 | 60초 | 자동 타임아웃을 방지하기 위한 60초 |
| ALB 유휴 연결 | 120초 | 데이터 즉, API가 120초 동안 오가지 않으면 연결을 끊음 |
| SSE heartbeat 조건 | 30초 | 타임아웃을 방지하기 위한 연결 알림이 30초를 넘으면 진짜 끊김을 알림 |
1. 헬스체크와 배포
    
    
    | 헬스체크 목록 | 값 | 결과 |
    | --- | --- | --- |
    | ALB 헬스 체크 | 8081/30초 주기/응답 5초 이내 |  |
    | 정상 판정 | 3번 연속 성공 시  | 새로운 ECS Task가 트래픽을 받기까지 90초 정도 소요 |
    | 비정상 판정 | 2번 연속 실패  |  |
    | 컨테이너 헬스체크 | 30초 간격 / 5초 타임아웃 | 예열 - 뜨거운 컨테이너 Spring 90초, AI 20초 |
    | 배포 방식 | 새 Task를 먼저 띄움 | 무중단 롤링 |
    | 배포 실패 시 | 자동 롤백 | 서킷브레이커 목표(각 서비스별) |
2. 확장 규칙

| 서비스 | 범위 | 확장 기준 | 실제 동작 |
| --- | --- | --- | --- |
| Backend | 1로 고정  | Task당 분당 요청 600, CPU 60% | 캐시와 로컬 업로드 때문에 1개로 일단 고정 |
| AI API | 1~4 | Task당 동시 요청 10 | 1개 고정 |
| SSE  | 1~4 | Task당 연결 1000 | 끔 |
| Worker | 1~4 | Task당 대기 메시지 10 | 끔 |
1. 보안

| 규칙 | 내용 |
| --- | --- |
| VPC | 10.20.0.0/16, 2개 AZ - 3계층(public / app / data) |
| 인터넷 입구 | CloudFront하나로 고정. ALB는 CloudFront IP 목록에서 오는 443만 받습니다 |
| 공인 IP | 서브넷 자동 할당 끔 |
| 외부 API 호출(배출구) | 외부 API는 Nat으로만 받음. 그에 따라 외부 통로도 Nat으로만 배출 |
| S3 접근 | Gateway Endpoint로 NAT 비용 아끼기 |
1. 암호화

| 대상 | 저장 시 | 전송 시 |
| --- | --- | --- |
| 브라우저 ↔ CloudFront |  | HTTPS 강제 (HTTP는 리디렉트), HTTP/2·3 |
| CloudFront ↔ ALB |  | HTTPS만, TLS 1.2 |
| ALB |  | TLS 1.3/1.2 정책, 잘못된 헤더 제거 |
| S3 웹 버킷 | AES256 | HTTPS 아닌 요청 거부 |
| RDS | 암호화 | TLS 강제는 안 되어 있음 |
| Redis | 암호화 | **TLS 필수** (`required`) |
| SQS | SSE 암호화 | HTTPS 아닌 요청 거부 |
| EC2 디스크 | 암호화 |  |
| Terraform state | S3 암호화 + 잠금 |  |
1. 권한(IAM)
- SQS - Backend는 보내기만, Worker은 받기와 삭제만 가능하도록 설정하였습니다.
- 호스트 권한 필요는 ECS 등록과 SSM 접속만 부여했습니다.
- Terraform은 KeepGo root 계정에서만 실행
1. 알람
- 이메일 등록

| 알람 | 기준 |
| --- | --- |
| 서비스 메모리 | 85% 초과 |
| ALB 비정상 Task | 1개 이상 |
| ALB 5xx | 1분에 10건 초과 |
| RDS CPU | 80% 초과 |
| RDS 남은 디스크 | 2GB 미만 |
| Redis 메모리 | 80% 초과 |
| 큐 적체 | 가장 오래된 메시지가 5분 초과 |
| DLQ | 1건이라도 들어오면 |
| 배포 실패 | 자동 롤백이 일어나면 즉시 |

### 4단계 설계에서 바뀐 점

1. CloudFront 하나의 도메인 - BE가 CORS를 꺼 둔 상태라 도메인을 나누면 브라우저가 막히는 상황이 벌어졌습니다.
    - ALB 공개 범위 - CloudFront IP 목록에서 오는 443만 받습니다.
    - BFF - Lambda로 결정
2. SSE 경로 
    - 브라우저 → CloudFront → ALB
3. RDS
    - 개발 전용 micro를 새로 생성
    - 개발 코드가 운영 DB를 건드리지 않게 운영 DB 처리
4. Role 분리
    - 서비스마다 실행 Role + Task Role로 세분화