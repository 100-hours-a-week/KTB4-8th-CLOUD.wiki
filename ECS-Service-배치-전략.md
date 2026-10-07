## ECS Service 배치 전략

KeepGo는 기본적으로 **`Spread(AZ) → Binpack`** 전략을 사용한다.

- `Spread(AZ)`: 특정 AZ 장애로 전체 Task가 영향을 받는 것을 방지
- `Binpack`: 동일 AZ 내부에서는 기존 EC2에 Task를 우선 집약하여 유휴 인스턴스를 만들기 쉽게 하고 Scale-In 비용을 줄임
- `Binpack(cpu/memory)` 기준은 실제 부하테스트 후 결정

| ECS Service | Capacity | Placement Strategy | 선택 이유 |
| --- | --- | --- | --- |
| `keepgo-backend` | On-Demand | `Spread(AZ) → Binpack` | API 가용성을 AZ 수준에서 확보하면서 Application Capacity를 효율적으로 사용 |
| `keepgo-ai-api` | On-Demand | `Spread(AZ) → Binpack` | Backend와 EC2 Pool을 공유하여 유휴 On-Demand 자원 활용 |
| `keepgo-sse` | On-Demand | `Spread(AZ) → Binpack` | 장기 연결 Workload를 별도 Capacity로 격리하면서 EC2 집적률 확보 |
| `keepgo-worker` | Spot | `Spread(AZ) → Binpack` | Spot 장애를 AZ 단위로 분산하고 비용·Scale-In 효율 확보 |

### Backend

- Spring Boot API를 처리한다.
- AI API와 Application On-Demand Capacity Provider를 공유한다.
- AZ 장애에는 대비하되 동일 AZ 내부에서는 Binpack으로 EC2 수를 최소화한다.

**Trade-off:** 한 EC2에 여러 Backend Task가 배치될 수 있어 해당 EC2 장애 시 Capacity 감소 폭이 커질 수 있다. KeepGo는 완전 무중단이 필수인 서비스가 아니므로 인스턴스 단위 Spread에 따른 비용 증가 대신 자동 복구와 AZ 분산을 선택한다.

### AI API

- 챗봇·추천용 온라인 AI API를 Backend와 별도 ECS Service로 운영한다.
- Backend와 EC2 Pool은 공유하되 배포와 Auto Scaling은 독립적으로 수행한다.
- Binpack으로 Application EC2의 남는 Capacity를 우선 활용한다.

**Trade-off:** Backend와 물리 자원을 공유하므로 자원 경합 가능성이 있다. 대신 Task별 CPU·Memory reservation/limit을 설정하고, 실제 경합이 확인될 경우 AI 전용 Capacity Provider 분리를 검토한다.

### SSE

- 챗봇 응답과 추천 진행 상태·결과를 스트리밍한다.
- 장기 Connection이 일반 API 자원을 점유하지 않도록 전용 On-Demand Capacity Provider를 사용한다.
- AZ 장애를 분산하면서 동일 AZ 내부에서는 Binpack을 적용한다.

**Trade-off:** 한 EC2에 연결이 집중될 수 있어 장애 시 여러 SSE Connection이 동시에 종료될 수 있다. 다만 Client 재연결이 가능하며, 실제 재연결 부하가 문제가 될 경우 `Spread(instanceId)` 추가를 검토한다.

### Worker

- SQS의 YouTube 동기화·영상 분석 Job을 비동기로 처리한다.
- Worker 전용 Spot Capacity Provider를 사용한다.
- AZ 간 Spot 장애 영향을 분산하고 동일 AZ에서는 기존 EC2를 최대한 활용한다.

**Trade-off:** Spot Instance 회수로 실행 중인 작업이 중단될 수 있다. 그러나 작업은 SQS를 통해 재전달·재처리할 수 있으므로 가용성보다 비용 절감을 우선한다.

---

## Capacity Provider 구성

| Capacity Provider | ECS Service |
| --- | --- |
| Frontend | `keepgo-frontend` |
| Application | `keepgo-backend`, `keepgo-ai-api` |
| SSE | `keepgo-sse` |
| Worker | `keepgo-worker` |

각 Service는 독립적으로 Task 수를 조절하고, 해당 Capacity Provider에 Task를 배치할 공간이 부족해지면 연결된 ASG가 EC2 Capacity를 확장한다.

### 설계 원칙

> KeepGo는 인스턴스 단위의 최대 가용성을 위해 모든 Task를 분산하기보다, **AZ 수준의 장애 격리는 유지하면서 AZ 내부에서는 Binpack으로 EC2를 집약**한다. 단일 EC2 장애의 영향이 다소 커지는 Trade-off를 감수하는 대신 EC2 사용률과 Scale-In 가능성을 높여 운영 비용을 줄인다.
>