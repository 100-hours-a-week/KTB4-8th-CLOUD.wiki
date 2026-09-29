# IaC와 테라폼

## IaC

IaC = Infrastructure as Code 인프라를 코드로 관리하는 방식

<aside>
💡

코드형 인프라(IaC)는 수동 프로세스 및 설정 대신 코드를 사용하여 컴퓨팅 인프라를 프로비저닝하고 지원하는 기능입니다. 

모든 애플리케이션 환경에는 운영 체제, 데이터베이스 연결, 스토리지 등의 많은 인프라 구성 요소가 필요합니다.

개발자는 애플리케이션 개발, 테스트 및 배포를 위해 인프라를 정기적으로 설정, 업데이터 및 유지 관리해야 합니다.

</aside>

### 코드형 인프라의 장점

#### 쉽게 환경 복제

- 인프라 리소스를 사용할 수 있는 한 동일한 IaC를 사용하여 동일한 환경을 다른 위치의 다른 시스템에 배포할 수 있습니다. IaC는 과거에 필요했던 반복적인 수동 단계화 체크리스트를 없앱니다.

#### 구성 오류 감소

- 수동 구성은 사람의 개입으로 인해 오류가 발생하기 쉽습니다. 사람들은 실수를 합니다.
- 이와 대조적으로 IaC는 오류를 줄이고 오류 검사를 간소화합니다. IaC 코드 업데이트로 인한 오류가 있는 경우 코드베이스를 마지막으로 알려진 안정적인 구성 파일로 롤백하여 상황을 신속하게 해결할 수 있습니다.
- 이전 애플리케이션 버전의 배포 등의 다른 이유로 이전 버전의 IaC 구성 파일을 사용하여 환경을 롤백할 수도 있습니다.

#### 모법  사례 환경 반복

- 소스 제어를 통해 소프트웨어 개발자는 환경을 쉽게 구축하고 분기할 수 있습니다.

### 코드형 인프라는 어떻게 작동하는가?

<aside>
💡

소프트웨어 코드가 애플리케이션과 그 작동 방식을 설명하는 것과 마찬가지로 코드형 인프라(IaC)는 시스템 아키텍처와 그 작동 방식을 설명합니다.

- IaC는 구성 파일을 소스 코드 파일처럼 처리하여 가상화된 리소스를 제어합니다. 이를 사용하여 체계화되고 반복 가능한 방식으로 인프라를 관리할 수 있습니다.
</aside>

#### 선언적

- 선언적 IaC를 사용하면 개발자가 원하는 시스템의 최종 상태를 구성하는 리소스와 설정을 설명할 수 있습니다. 그러면 IaC 솔루션(IaC를 실제로 실행해주는 도구나 서비스)이 인프라 코드에서 이 시스템을 생성합니다.
- 따라서 개발자가 애플리케이션을 실행하는 데 필요한 구성 요소와 설정을 알고 있으면 선언적 IaC를 쉽게 사용할 수 있습니다.

#### 명령형

- 명령적 IaC를 사용하면 개발자가 리소스를 설정하고 원하는 시스템 및 실행 상태에 도달하는 모든 단계를 설명할 수 있습니다.
- 명령적 IaC를 작성하는 것은 선언적 IaC만큼 간단하지 않지만 복잡한 인프라 배포에서는 명령적 접근 방식이 필요합니다. 이벤트 순서가 중요한 경우 특히 그렇습니다.

### DevOps에서 IaC의 역할은 무엇인가?

<aside>
💡

DevOps는 소프트웨어 개발 팀과 IT 운영 팀 간의 협업을 개선하는 프로세스로서, 애플리케이션 개발 수명 주기 단축과 고품질 소프트웨어의 지속적인 제공을 목표로 합니다.

- DevOps의 주요 목표는 개발 프로세스 전반에서 인프라 작업을 자동화하는 것입니다. 지속적 통합 및 지속적 배포(CI/CD) 파이프라인에 코드형 인프라(IaC)를 통합할 수 있습니다.
- 이렇게 하면 소프트웨어가 빌드 및 릴리스 프로세스를 거칠 때 필요한 변경이 동시에 이루어질 수 있습니다.
- DevOps 팀은 다음과 같은 다양한 목적으로 코드형 인프라를 사용합니다.
1. 개발부터 프로덕션까지 전체 환경을 신속하게 설정
2. 환경 간에 일관되게 재현 가능한 구성을 보장하도록 지원
3. 클라우드 제공업체와 원활하게 통합하고 수요에 따라 인프라 리소스를 효율적으로 확장 또는 축소

IaC는 개발자와 운영 모두를 위한 공통 언어를 제공합니다. 변경 사항을 투명하게 검토할 수 있으므로 DevOps 환경에서 더 나은 협업이 촉진됩니다.

</aside>

### IaC의 종류?

| IaC 종류 | 설명 | 종류 |
| --- | --- | --- |
| Provisioning Tool(프로비저닝 도구) | `일반적으로 운영팀의 담당자가 컴퓨터나 가상 호스트를 사용해 개발 팀에서 필요한 라이브러리나 서비스를 설치하는 것을 의미합니다.` 
  • 프로비저닝 영역에서는 개발팀이 사용한 코드 버전과 동일한 버전을 사용해 네트워크, VM, DB 등을 구성합니다. | Terraform
Cloudformation |
| SCM Tool(구성 관리 도구) | 구성관리는 성능부터 H/W 속성과 라이프사이클 전반에 걸친 요구사항, 설계 및 운영 정보의 일관성 등을 설정하고        | Chef
Puppet
Ansible |

## Terraform(테라폼)

<aside>
💡

테라폼은 하시코프(Hashicorp) 사에서 Go 언어로 개발한 오픈소스 IaC 도구입니다.

- 테라폼에서는 HCL(Hashicorp Configuration Lanhuage, 하시코프 설정 언어)을 사용해 클라우드 리소스를 선언합니다.
</aside>

### 기본 동작

`write`- HCL 언어로 필요한 리소스를 선언합니다

`Plan`- 앞에서 선언된 리소스들이 생성 가능한지 테스트 및 예측 실행을 수행합니다

`Apply` - 선언된 리소스들을 CSP에 적용하는 과정을 거칩니다 

#### 기본개념

| Resource | `생성할 인프라 자원` |
| --- | --- |
| Provider | `Terraform으로 정의할 인프라스트럭처 Provider ex) AWS
-> Terraform이 AWS API와 통신할 수 있도록 해주는 플러그인` |
| Output | `생성된 자원의 추출(State 파일에 변수 형태로 저장)` 
생성된 값을 외부에 노출하는 값 |
| Backend | `State Snapshot 저장 위치` |
| Module | `여러 Resource를 재사용 가능한 하나의 묶음으로 만든 것`
입력 변수로 설정을 다르게 적용할 수 있는 구성 단위 |
| State | `Terraform 자신이 관리하는 실제 인프라를 기억하는 장부`terraform.tfstate에 정의 |

`provider에는 어떤 것이 있나요??`

| laaS | AWS, Azure, GCP, Alibab, Oracle Cloud |
| --- | --- |
| PaaS | Kubernetes, Docker AWS Elastic Beanstalk |
| SaaS | Github, GitLab, Atlassian(Jira, Confluence) |
- 용어정리
    
    `IaaS(Infrastructrue as a Service)` : 서버, 스토리지, 네트워크와 같은 IT 인프라를 인터넷을 통해 제공하는 서비스입니다. 사용자는 서버를 직접 구매하지 않고 필요한 만큼 빌려 사용할 수 있으며, 운영체제와 애플리케이션은 사용자가 직접 관리합니다.
    
    `PaaS(Platform as a Service)` : 애플리케이션을 개발하고 실행하는 데 필요한 서버, 운영체제, 런타임 등의 환경을 함계 제공하는 서비스입니다. 사용자는 인프라 관리보다 애플리케이션 개발과 배포에 집중할 수 있습니다.
    
    `SaaS(Software as a Service)` : 완성된 소프트웨어를 인터넷을 통해 제공하는 서비스입니다. 서버, 운영체제, 애플리케이션등의 대부분을 공급자가 관리하며, 사용자는 소프트웨어를 바로 사용합니다.
    

### 장점

- **선언적 구성** : 인프라를 코드로 정의하여 가독성과 유지보수성이 높다
- **멀티 클라우드 지원** : 다양한 클라우드 제공업체와 서비스를 단일 도구로 관리할 수 있다.
- **상태 관리** : 인프라의 현재 상태를 추적하고 관리하여 일관성을 유지한다

#### 단점

- **학습 곡선** : 테라폼 문법과 개념을 익히는 데 초기 시간 투자가 필요하다
- **제한적인 동적 구성** : 일부 동적 구성이나 복잡한 로직 구현에 제한이 있을 수 있다

#### WorkFlow

- 초기화(Init)
    
    명령어 : terraform init
    
    역할 : 현재 Terraform 작업 디렉토리를 초기화하고, 설정에 정의된 Provider 및 Module 등 필요한 의존성을 준비한다. Terraform CLI 자체를 설치하는 과정은 아니다.
    
    모든 테라폼 프로젝트의 첫 단계
    
- 계획(Plan)
    
    명령어 : terraform plan
    
    역할 : Terraform 코드, State, 실제 인프라를 비교해 어떤 변경이 필요한지 계산
    
    결과 : 생성 / 수정 / 삭제 될 리소스 목록 · 예정 제공
    
- 적용(Apply)
    
    명령어 : terraform apply
    
    역할 : 계획된 변경 사항을 실제 인프라에 적용(생성, 수정, 삭제)
    
    특징 : 실행 전 최종 확인 단계 제공
    

### HCL

HCL = HashiCorp Configuration Language로, HashCorp가 만든 설정용 언어(DSL = Domain-Specific Language)

`Terraform은 모든 언어로 가능하다는데 무슨 뜻인가요?`

CDK for Terraform(CDKTF)

```smalltalk
개발자 ->
TypeScript / Python /Java / C# / Go 등 -> 
CDKTF ->
Terraform이 이해할 수 있는 설정 ->
Terraform ->
AWS
```

*Terraform은 HCL뿐 아니라 JSON 형식의 Terraform Configuration도 지원

### 주요 IaC 도구 비교

| 도구 | 정체 / 주 역할 | 작성 언어 | 방식 | 지원 범위 | 상태(state) 관리 | 특징 | 주로 언제 쓰나 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Terraform | 범용 인프라 프로비저닝 도구 | HCL  | 선언적 | AWS, GCP, Azure, SaaS 등 | 별도 State 필요 | Provider 생태계가 넓고 클라우드 중립적 | 멀티클라우드 또는 범용 IaC |
| OpenTofu | Terraform 계열 오픈소스 IaC | HCL 계열 | 선언적 | AWS, GCP, Azure 등 | 별도 State 필요 | Terraform과 매우 유사한 사용 경험 | 오픈소스 Terraform 계열을 원할 때  |
| AWS CloudFormation | AWS 공식 IaC 서비스 | YAML/JSON | 선언적 | AWS 중심 | AWS가 Stack 상태 관리 | AWS와 직접 통합 | AWS만 사용하고 AWS 네이티브 방식을 원할 때 |
| AWS CDK | 코드로 CloudFormation을 만드는 개발 프레임워크 | TypeScript, JavaScript, Python, Java, C#, Go | 코드 작성 → 선언형 CFN 생성 | AWS 중심 | CloudFormation이 관리 | 일반 프로그래밍 언어 사용 | 개발자가 코드 방식으로 AWS 인프라를 만들고 싶을 때 |
| Pulumi | 프로그래밍 언어 기반 범용 IaC | TypeScript, JavaScript, Python, Go, .Net, Java, YAML | 프로그래밍 언어 기반 | AWS, GCP, Azure 등 | Pulumi State 사용 | if, 반복문, 클래스 등 일반 언어 기능 사용이 자연스러움 | 개발 코드처럼 IaC를 다루고 싶을 때 |
| Azure Bicep | Azure 공식 선언형 IaC 언어 | Bicep | 선언적 | Azure 중심 | Azure Resource Manager가 관리 | ARM JSON보다 간결 | Azure 중심 환경 |
| Ansible | 서버 설정/배포 자동화 | YAML | 선언 + 순차 작업 혼합 | os, 서버, 네트워크, 클라우드 등 | 일반적으로 Terraform식 State 없음 | SSH 기반, Agentless | Docker 설치, Nginx 설정, 서버 환경 구성 |
| Crossplane | Kubernetes를 인프라 Control Plane으로 확장 | YAML / Kubernetes API + 확장 함수 | 선언적 + 지속 Reconciliation | 여러 Cloud/API | Kubernetes가 상태 지속 관리 | Desired State를 계속 감시하고 보정 | Kubernete 중심 플랫폼 엔지니어링 |

`왜 하필 Terraform인가요?`

<aside>
🗣

저희는 Terraform과 AWS CDK, CloudFormation 등을 비교한 뒤 Terraform을 선택했습니다.

IaC도구를 선택할 때 설계의 단계였기 때문에 하나의 플랫폼에 묶이고 싶지 않았고 무엇보다 V3에서는 AI팀원들의 GPU 사용 계획이 있었기 때문에 멀티 클라우드도 고려하고 있었습니다.

또한, 저희 프로젝트에서 VPC, Subnet, ALB, ECS, RDS와 같은 인프라 구성과 관계를 명확하게 설계하고 관리하는 것이 중요했습니다. 저희가 생각하기에 Terraform의 HCL은 비교적 구조를 쉽게 파악하고 리소스를 직접적으로 표현할 수 있었습니다. 

이런 장점은 팀원들이 적은 학습비용으로도 자신들의 인프라 구조를 파악하기 좋았고, terraform plan을 통해 적용 전 생성/수정/삭제될 리소스를 확인할 수 있다는 점도 선택의 이유였습니다.

물론 다른 도구들도 어느정도 비슷하고 AWS만을 장기적으로 확정하고 프로그래밍 언어를 활용한 높은 수준의 추상화가 필요했다면 AWS CDK도 좋은 선택이라고 생각됩니다. 하지만 현재 팀의 상황과 서비스의 변동성을 생각하여 Terraform이 더 적합하다고 판단했습니다.

</aside>

## Terraform 작성하기 - V1

### 구조 파악

```hcl
terraform - Terraform의 설정
provider - AWS와 연결
resource - 실제 AWS 인프라 생성/관리
variable - 입력값
data - 기존 정보 조회
output - 결과값 외부 출력
module - 여러 리소스의 재사용 가능한 묶음

-> 모두 Block = { }로 감싸진 하나의 설정 단위
```

```hcl
resource "<리소스 타입>" "<내부 이름>" {
	속성 = 값
}

<BLOCK_TYPE> "<LABEL1>" "<LABEL2>" {
	<ARGUMENT> = <EXPRESSION>
}

resource "aws_vpc" "main" {
	cidr_block = "10.0.0.0/16"
}
```

`<LABEL1>` : AWS Provider가 미리 정의해둔 Resource Type

즉, Terraform에 존재하는 타입을 사용해야하며 무슨 종류의 리소스를 만들 것인지 Terraform에게 알려주는 값

`<LABEL2>` : Terraform 코드 안에서 리소스를 구분하기 위한 이름(중복 방지)

사용자가 지정하는 값

`<ARGUMENT> = <EXPRESSION>`

이름 = 값 형식으로 ARGUMENT에는 Terraform에서 정해준 값이 들어갑니다.

EXPRESSION에는 사용자가 자유롭게 지정할 수 있으며 이름에 해당하는 값(자료형)이 들어갑니다.

#### 기본 자료형

string, number, bool, list/tuple, set, map/object, null등이 존재

문자는 모두 - string

정수/실수 구분없이 숫자는 모두 - number

true/false = bool

null = 값의 부재나 지정하지 않은 것처럼 취급

#### List

```hcl
availability_zones = [
	"ap-northeast-2a",
	"ap-northeast-2c"
]
접근 : var.availability_zones[0]
-> Terraform은 0부터 시작
```

#### Map

```hcl
tags = {
	Name       = "keepgo-vpc"
	Enviroment = "production"
	Project.   = "keepgo"
}
접근 : var.tags["Name"]
```

#### Object

Map보다 구조가 명확한 복합 데이터일 떄

```hcl
variable "database" {
	type = object({
		instance_class = string
		storage.       = number
		multi_az.      = bool
	})
}
접근 : var.database.instance_class
환경 설정을 묶을 때 사용할 예정
```

#### Terraform Variable

외부에서 넣어줄 값을 정의합니다

```hcl
variable "project_name" {
	type        = string
	description = "프로젝트 이름"
	default     = "keepgo"
}
접근 : var.project_name
```

#### 요약

| 대상 | 참조 |
| --- | --- |
| Variable | var.name |
| Local | local.name |
| Resource | aws_vpc.main.id |
| Data | data.aws_xxx.name.id |
| Module | module.network.vpc_id |
| for_each | each.key, each.value |
| count | count.index |

```hcl
variable "enviroment" {
	type = string
	default = "dev"
}

locals
```

#### 사전준비

1. AWS 인증
    
    GitHub OIDC Provider - Access Key 없이 GitHub Actions가 AWS 인증
    
2. AWS IAM
    
    `keepgo-terraform-deploy` - Terraform 전용 AWS 실행 권한
    
3. Trust Policy
    
    GitHub 저장소 정책 - 아무 GitHub Actions나 Role을 못 쓰게 제한 + main only
    
4. State
    
    S3 Bucket 생성 - terraform.tfstate 공동 저장
    
5. S3 세팅
    - S3 Versioning - 복구/백업(태그 추후 수정)
    - Public Access Block + 암호화
        - 모든 퍼블릭 엑세스 차단 + SSE-S3
    - Terraform Role → State 읽기/쓰기/Lock

!image.png

#### 민감한 값 관리

<aside>
🗣

DB 자격 증명과 외부 API 키값등의 민감한 정보들을 AWS Secrets Manager에서 관리하도록 했습니다. Terraform은 Secret의 이름 / 권한 / 삭제 기간 등을 관리하고, 실제 비밀 값은 Terraform 외부에서 입력합니다.

</aside>

→ 이를 통해 비밀번호와 API키가 소스코드 및 Docker 이미지, `terraform.tfvars`에 포함되는 것을 방지합니다. 애플리케이션이 AWS에 접근할 때는 EC2에 연결된 IAM Role의 임시 자격 증명을 사용하며, 장기 AWS Access Key를 서버 설정에 직접 저장하지 않습니다.

`관리 대상과 권한 분리`

| 관리 대상 | 저장 위치 | 사용 목적 |
| --- | --- | --- |
| RDS 관리자 자격 증명 | RDS가 생성한 Secret | DB 사용자 생성, 권한 설정 등 관리 작업 |
| 앱 DB 자격 증명 | `keepgo/prod/database` | Backend와 Worker의 RDS 접속 |
| Google OAuth 설정 | `keepgo/prod/google-oauth` | OAuth 인증 |
| JWT 서명 키  | `keepgo/prod/jwt` | 토큰 발급 / 검증 |
| Gemini API 키 | `keepgo/prod/gemini` | AI API 호출 |
| Maps API 설정 | `keepgo/prod/maps` | 지도 관련 API 호출 |

`관리 범위 및 기간`

| Terraform에서 관리 | Terraform 외부에서 관리 |
| --- | --- |
| Secret 이름과 설명 | 실제 DB 비밀번호와 API 키 |
| Secret 삭제 복구 기간 30일 | 최초 Secret 값 입력 |
| EC2의 Secret 조회 권한 | 앱 DB 계정 생성과 권한 부여 |
| 애플리케이션에 전달할 Secret ID | 앱 자격 증명 변경과 재배포 |

#### 파일 정리

- `main.tf` - 전체 구성 안내 및 기존 VPC ID 출력
    
    기존 Default VPC를 재사용하여 불필요한 네트워크 생성을 줄이고, 전체 구조의 안내 지점으로 사용한다.
    
- `version.tf` - Terraform과 AWS Provider 버전 조건 지정
    
    실행 환경에 따른 호환성 문제를 줄이고, 코드가 요구하는 기능을 지원하는 버전을 사용한다.
    
- `backend.tf` - 기존 S3에 Terraform 상태 저장 및 잠금 설정
    
    여러 작업자가 같은 관리 상태를 공유하고, 동시 실행으로 state가 충돌하는 것을 방지한다.
    
- `providers.tf` - AWS 계정 / 리전 / 공통 태그와 서비스 목록 정의
    
    계정·리전·태그·서비스 이름을 한곳에서 관리해 설정 중복과 불일치를 줄인다.
    
- `variables.tf` - 입력 변수, 기본값, 유효성 검사 정의
    
    환경별로 달라지는 값을 리소스 코드에서 분리하고, 잘못된 입력을 미리 차단한다.
    
- `terraform.tfvars.example` - 실제 환경에서 사용할 입력값 예시
    
    필요한 설정을 쉽게 파악하도록 하되, 실제 비밀번호나 API 키는 포함하지 않는다.
    
- `adoption.tf` - 기존 EC2 / EIP 조회 및 EC2 / ECR 편입 선언
    
    이미 만든 EC2·ECR을 중복 생성하지 않고 Terraform 관리 대상으로 연결한다. EIP는 기존 연결을 유지한다.
    
- `network.tf` - 기존 네트워크 조회 및 EC2/RDS 보안 그룹 설정
    
    외부 진입은 웹 포트로 제한하고, RDS는 EC2 측 보안 그룹에서 오는 DB 연결만 허용한다.
    
- `compute.tf` - 기존 EC2 설정 관리 및 배포 템플릿 생성
    
    기존 OS와 루트 디스크를 보존하면서 서버 사양과 실행 권한을 관리한다. 서버 내부 설치는 별도 단계로 분리한다.
    
- `database.tf` - 향후 생성할 RDS MySQL 백업 / 삭제 보호 설정
    
    앱 서버와 DB 자원을 분리하고, 백업·암호화·관리자 비밀번호 관리를 AWS 기능으로 처리한다. 크레딧 준비 후 생성할 대상으로 유지한다.
    
- `iam.tf` - EC2의 SSM / ECR / Secret / CloudWatch 접근 권한 설정
    
    장기 Access Key 대신 IAM Role을 사용하고, 이미지 pull·앱 Secret 조회·로그 기록 등 필요한 작업으로 권한을 제한한다.
    
- `registry-secret.tf` - ECR 저장소 / 이미지 정리 정책 / Secret 저장 항목 관리
    
    이미지와 비밀 정보의 저장 위치를 정의한다. 이미지 태그 덮어쓰기를 막고, 실제 Secret 값은 Terraform 밖에서 관리한다.
    
- `observability.tf` - CloudWatch 로그 그룹과 EC2 / RDS 경보 설정
    
    서버와 DB의 장애·자원 부족을 확인하고, 서비스별 로그 보관 기간을 일관되게 관리한다.
    
- `outputs.tf` - 리스소 정보와 생성된 배포 설정 출력
    
    생성·조회한 주소와 식별자, 배포 설정을 쉽게 확인하도록 하며 실제 비밀번호는 출력하지 않는다.
    
- `compose.yaml.tftpl` - 애플리케이션 컨테이너 5개의 실행 구성
    
    단일 EC2에서 서비스별 이미지·네트워크·메모리·로그 설정을 한곳에서 관리한다. Terraform의 리소스 정보를 반영하기 위해 템플릿을 사용한다.
    
- u`ser-data.sh.tftpl` - EC2에 실행 도구와 배포 파일을 설치하는 스크립트
    
    Docker·AWS CLI·SSM·CloudWatch Agent 설치와 파일 배치를 반복 가능한 절차로 만든다. 기존 서버에 자동 실행하지 않고 별도로 실행하도록 구성한다.
    
- `prepare-runtime.py` - DB Secret을 조회해 앱용 환경 파일 생성
    
    실제 DB 비밀번호를 Terraform과 이미지에 넣지 않고 EC2에서 조회한다. 값 검증과 파일 권한 처리를 통해 앱에 전달한다.
    

#### 실행흐름

- **실행 환경 설정** — AWS 계정·리전·입력값을 지정하고, 기존 S3를 state 저장소로 사용한다.
- **기존 자원 연결** — VPC·서브넷·EIP를 조회하고, 기존 EC2·ECR을 Terraform 관리 대상으로 편입한다.
- **목표 인프라 정의** — EC2 사양, 보안 그룹, IAM 권한, 향후 생성할 RDS와 필요한 ECR·Secret 저장 항목을 구성한다.
- **운영 설정 준비** — CloudWatch 로그·경보와 EC2에서 사용할 Compose·설치 스크립트를 생성한다.
- **변경 검토 및 적용** — `plan`으로 현재 AWS와 코드의 차이를 확인하고, `apply`로 반영한다.

<aside>
🗣

이렇게 구성한 이유는 수동 설정의 누락과 불일치를 줄이고, 인프라 변경을 검토·추적·재현하기 위해서 입니다. 실제 시크릿 값 입력과 애플리케이션 배포는 Terraform 밖에서 처리합니다.

</aside>