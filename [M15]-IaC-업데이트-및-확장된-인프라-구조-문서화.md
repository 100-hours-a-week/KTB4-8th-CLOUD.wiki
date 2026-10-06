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