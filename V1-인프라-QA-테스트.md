```hcl
현재 테스트는 읽기만 하는 점검과 장애 주입 2가지로 진행한다.
```

A - 읽기만 하는 점검 : 서비스에 영향이 없어서 언제든 가능한 테스트

B - 장애 주입 : 한산한 시간(새벽 및 집중포화시간 회피)에 미리 공지를 하고 하는 테스트

## A. 읽기만 하는 점검

### 1. 외부 접근과 TLS

#### 1.1 - 서비스 응답

```hcl
curl -s -o /dev/null -w '%{http_code}' https:keepgo.kr/healthz
```

`/`, `/api`도 함께 진행한다

| 통과 기준 | 현재 상태 |
| --- | --- |
| 200/200/401 |  |

#### 1.2 - HTTP → HTTPS

```hcl
curl -sI http://keepgo.kr/
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| 301 또는 308로 https 이동 |  |

#### 1.3 - 인증서 만료일

`openssl s_client`로 만료일 확인

| 통과 기준 | 현재 상태 |
| --- | --- |
| 기간을 정상 확인하고 기록 |  |

#### 1.4 - 인증서 자동 갱신

앱 EC2에서 `cerbot renew —dry-run`실행. 갱신을 돌리는 cron이나 timer가 있는지 확인

| 통과 기준 | 현재 상태 |
| --- | --- |
| dry-run 성공, 갱신 주체 존재 |  |

#### 1.5 - Grafana 접근

로그인 화면, 익명 API 요청

| 통과 기준 | 현재 상태 |
| --- | --- |
| 로그인 필요(401), admin이 기본 비빌번호인지 확인 |  |

### 2. 네트워크와 보안

#### 2.1 - 외부에 열린 포트

맥에서 `nc -z -G 3 keepgo.kr <포트>`

| 통과 기준 | 현재 상태 |
| --- | --- |
| 80·443만 열림 |  |

#### 2.2 - 보안 그룹 규칙

```hcl
aws ec2 describe-security-groups --group-ids <앱 SG>
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| 8081·9100·9115는 모니터링 SG만 |  |

#### 2.3 - RDS 비공개

```hcl
aws rds describe-db-instances --db-instance-identifier keepgo-db-v1 --query 'DBInstances[0].PubliclyAccessible'
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| false인지 확인 |  |

#### 2.4 - IMDSv2

`aws ec2 describe-instances`의 `MetadataOptions.HttpTokens`

| 통과 기준 | 현재 상태 |
| --- | --- |
| required |  |

#### 2.5 - 비밀값 노출

공개 레포의 설정 파일 기본값

| 통과 기준 | 현재 상태 |
| --- | --- |
| 실제 비밀값 없음 |  |

### 3. 배포 파이프라인

#### 3.1 - 배포 상태 일치

`deployment/production-manifest.json`의 SHA와 EC2의 `docker ps —format ‘{{.Names}} {{.Image}}’`

| 통과 기준 | 현재 상태 |
| --- | --- |
| 서비스 4개 모두 일치 |  |

#### 3.2 - 최근 배포 결과

```hcl
gh run list -R 100-hours-a-week/KTB4-8th-CLOUD -w 'Deploy production'
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| 실패나 rollback_failed 없음 |  |

#### 3.3 - 자동 배포 스위치

레포 Variables의 `AUTO_DEPLOY_ENABLED`

| 통과 기준 | 현재 상태 |
| --- | --- |
| 의도한 값. 테스트 기간에는 false |  |

### 4. 모니터링과 알림

#### 4.1 - Prometheus 타깃

모니터링 EC2에 SSM 포트 포워딩 후 /api/v1/targets 조회

| 통과 기준 | 현재 상태 |
| --- | --- |
| node·blackbox·service-health가 전부 UP |  |

#### 4.2 - Discord 알림

GitHub Secret `DISCORD_WEBHOOLK_URL` 확인, Grafana 알림 연락처(contact point)의 Test 버튼

| 통과 기준 | 현재 상태 |
| --- | --- |
| 두 경로 모두 실제 메시지 도착 |  |

#### 4.3 - SNS 이메일

```hcl
aws sns list-subscriptions-by-topic --topic-arn <keepgo-v1-alerts ARN>
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| PendingConfirmation 아님 |  |

#### 4.4 - CloudWatch 알람

```hcl
aws logs tail /keepgo/v1/application --since 10m
```

| 통과 기준 | 현재 상태 |
| --- | --- |
| 서비스별 스트림이 있고 INFO 레벨 |  |

### 5. 데이터, 백업, 비용

#### 5.1 - RDS 자동 백업

`describe-db-instances`의 `BackupRetentionPeriod`

| 통과 기준 | 현재 상태 |
| --- | --- |
| 1 이상 |  |

#### 5.2 - 업로드 파일 백업

/opt/keepgo/data/uploads는 현재 EBS에 존재. EBS 스냅샷 정책(DLM)이 있는지 확인

| 통과 기준 | 현재 상태 |
| --- | --- |
| 정책 존재 |  |

#### 5.3 - 디스크 사용량

`df -h /`, `docker system df`

| 통과 기준 | 현재 상태 |
| --- | --- |
| 80% 미만 |  |

#### 5.4 - 예산 알림

AWS Bugets

| 통과 기준 | 현재 상태 |
| --- | --- |
| 월 30만원 기준 알림 설정 |  |

## B. 장애 주입 (한산한 시간 → 개벌서버)

### 시나리오

#### 컨테이너 크래시

```hcl
kill -TEAM $(docker inspect -f '{{.State.Pid}}' keepgo-v1-ai-api-1)
```

**기대 결과** - Docker가 재시작해서 RestartCount가 1늘고 healthy로 돌아옴

**측정 지표** - 복구 시간

#### 멈춤(hang)

`docker pause keepgo-v1-backend-1` 

10분 대기

`docker unpause keepgo-v1-backend-1`

**기대결과** - GitHub Health check와 Grafana 알림이 둘 다 Discord에 도착하고, 해체 후 복구 알림도 옴

**측정 지표** - 알림까지 걸린 시간

#### 배포 롤백

헬스체크에 실패하는 이미지 태그로 Manifest PR을 올려 배포

**기대결과** - deploy.sh가 이전 이미지로 되돌리고(rolled_back), 같은 태그를 다시 배포하지 못하게 막음

**측정 지표** - 서비스 중단 시간

#### EC2 재부팅

앱 EC2에서 `sudo reboot`

**기대결과** - exporter까지 모든 컨테이너가 자동으로 뜸

**측정 지표** - 복구 시간

#### 모니터링 EC2 중지

콘솔에서 중지

**기대결과** - `keepgo-v1-monitoring-status-check` SNS 이메일 도착

**측정 지표** - 알림까지 걸린 시간

#### RDS 재부팅

RDS 재부팅

**기대결과** - 백엔드가 다시 연결해서 헬스체크 통과

**측정 지표** - 요류가 난 시간

#### RDS 복원 리허설

최신 스냅샷을 새 인스턴스로 복원 → 접속 확인 → 삭제

**기대결과** - 복원 성공

**측정 지표** - 복원 소요 시간