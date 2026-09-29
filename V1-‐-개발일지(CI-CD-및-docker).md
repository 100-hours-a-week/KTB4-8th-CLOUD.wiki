현재 팀원들과 상의한 결과 클라우드가 기본 뼈대를 세우면 다른 트랙의 팀원들이  
환경변수나 경로들을 알려주기로 하였습니다.  
간단한 변수명들은 저희가 정해서 다른 팀원들에게 요구할 것들을 정리하였습니다.

### 도커파일

도커파일들은 모두 멀티스테이지 빌드형식으로 가벼운 이미지로 구성하였고  
시크릿 및 민감한 정보들은 모두 최소한으로 관리하는 방향으로 하였습니다.  
이미지 빌드를 CI에서 하는 만큼 최대한 다른 팀원분들이 환경오류때문에 방해받는 일이 없도록 구성하였습니다.

### 환경 통일

#### 시크릿값 이름 및 ID선정

| 환경변수 | Secret ID | Backend API | Backend Worker | AI API |
| --- | --- | --- | --- | --- |
| `DB_SECRET_ID` | `keepgo/prod/database` | ✓ | ✓ | 확인 필요 |
| `GOOGLE_OAUTH_SECRET_ID` | `keepgo/prod/google-oauth` | ✓ | ✓ | — |
| `JWT_SECRET_ID` | `keepgo/prod/jwt` | ✓ | — | — |
| `MAPS_SECRET_ID` | `keepgo/prod/maps` | ✓ | — | ✓ |
| `GEMINI_SECRET_ID` | `keepgo/prod/gemini` | — | — | ✓ |

#### 서비스/이미지/태그 구성 및 통일

| 담당 | Compose 서비스 이름 | ECR 이미지 이름 | 이미지 태그 환경변수 | Spring 프로필 |
| --- | --- | --- | --- | --- |
| Frontend | `web` | `keepgo-web` | `WEB_IMAGE_TAG` | 해당 없음 |
| Backend API | `backend` | `keepgo-backend` | `BACKEND_IMAGE_TAG` | `prod` |
| Worker | `worker` | `keepgo-worker` | `WORKER_IMAGE_TAG` | `worker` |
| AI | `ai-api` | `keepgo-ai` | `AI_IMAGE_TAG` | 해당 없음 |

#### 헬스체크 경로

미정 - 주소 통일 필요

### dockerfile 구성

#### Ai

```dockerfile
# =========================================================
# AI Server Dockerfile
#
# 확정:
# - Python 기반
# - dependency manager: uv
# - dependency definition: pyproject.toml
# - FastAPI + Uvicorn
# - container port: 8000
#
# TODO:
# - Python 버전 최종 확정
# - FastAPI entrypoint 최종 확인 (현재 api.main:app 가정)
# - uv 버전 고정
# - uv.lock 생성 및 frozen install 적용
# - health check endpoint 확정
# - Chroma 저장 경로 / volume 정책 확정
# - embedding/local model 사용 시 다운로드 및 cache 정책 확정
# =========================================================

# =========================================================
# Stage 1: Builder
# =========================================================

# TODO:
# AI 라이브러리 호환성 확인 후 버전 확정
# 현재 임시값: Python 3.12
ARG PYTHON_VERSION=3.12

FROM python:${PYTHON_VERSION}-slim AS builder

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_LINK_MODE=copy

WORKDIR /app

# TODO:
# uv 버전 검증 후 특정 버전으로 고정
RUN pip install --no-cache-dir uv

# 의존성 정의 파일을 source보다 먼저 복사하여
# source 변경 시 dependency layer cache 재사용
COPY pyproject.toml ./

# TODO:
# uv.lock 생성 이후 아래와 같이 변경
#
# COPY pyproject.toml uv.lock ./
# RUN uv sync --frozen --no-dev
#
# 현재 임시 구성
RUN uv sync --no-dev

# =========================================================
# Stage 2: Runtime
# =========================================================

FROM python:${PYTHON_VERSION}-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

WORKDIR /app

# Builder에서 설치된 runtime dependency만 복사
COPY --from=builder /app/.venv /app/.venv

# 애플리케이션 source 복사
COPY . .

# Secret은 Docker Image에 저장하지 않음.
# GOOGLE_API_KEY 등은 Compose / CI/CD / Secret 관리 계층에서
# Runtime 환경변수로 주입한다.

# Non-root 실행
RUN useradd --create-home --shell /usr/sbin/nologin appuser \
    && chown -R appuser:appuser /app

# TODO:
# Chroma/model cache 경로가 정해지면
# 필요한 디렉터리만 appuser에게 write 권한 부여
#
# 예:
# RUN mkdir -p /app/data/chroma \
#     && chown -R appuser:appuser /app/data/chroma

USER appuser

EXPOSE 8000

# TODO:
# Health endpoint 구현 후 Compose/Kubernetes에서
# liveness/readiness 설정

# TODO:
# 실제 프로젝트 구조 생성 후 api.main:app 최종 확인
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

> 멀티 스테이지 빌드, slim 이미지, 의존성 레이어 캐시, Secret 외부 주입, non-root 실행까지 기본 원칙을 반영하였습니다. 아직 헬스 체크, 버전, lock파일, 엔트리 포인트 등은 실제 호환성과 소스코드가 나오고 나서 고정하려고 합니다.

#### Backend

```dockerfile
# syntax=docker/dockerfile:1
# 백엔드 초기 이미지 파일 -> 휴이에게 전달 후 물어보기
# 빌드 단계에서 

#이미지 지정 -> openJDK말고 일단 이클립스로 도커 공식홈페이지 권고 사항
# jammy는 우분투 기반이라는 뜻, AS build : 이 단계에서 build라는 이름을 붙인다.
From eclipse-temurin:25-jdk-jammy AS build

WORKDIR /workspace
# 명령어가 작업할 이미지 내부 디렉터리 지정
# 이거 내 로컬이 아니라 이미지 내부 경로임

COPY . .
# 첫번째 . -> 빌드 컨텍스트의 루트, 두번째 . -> 현재 장소인 /workspace를 지정
# 왜? COPY가 <복사할 원본> <복사할 위치>이기 때문에 -> 즉, 저장소 파일들을 /workspace로 저장하라는 뜻 ㅇㅇ

RUN chmod +x gradlew \  
    && ./gradlew --no-daemon clean bootJar
# chmod +x gradlew ssh랑 똑같음 그냥 파일에 실행권한 넘기기 
# 그럼 ./gradlew가 뭐냐? 프로젝트에 포함된 Wrapper를 통해 지정된 Gradle 버전을 사용한다.
# Gradle 데몬(root)를 계속 유지하며 재사용하는 동작은 일단 비활성화 -> 휴이한테 물어보기
# bootJar : 그냥 스프링부트 의존성 JAR로 패키징한다는 뜻

FROM eclipse-temurin:25-jre-jammy AS runtime
# 똑같이 runtime이라는 이름의 실행 이미지 지정

WORKDIR /app
# 이번에는 /app에다가 저장

RUN groupadd --gid 10001 app \
    && useradd --uid 10001 --gid app --no-create-home app
# 10001은 이 이미지에서 사용하는 UID/GID로 지정(임시)
# 로컬이 아닌 build단계에서부터 시작
# 복사한 파일 소유 사용자와 그룹을 일단 app으로 지정
# 위에서(build)에서 생성된 JAR파일을 선택
COPY --from=build --chown=app:app \
    /workspace/build/libs/*.jar /app/app.jar
# 최종 이미지에 app.jar라는 이름으로 저장할거임

USER app
# 일단 JAVA 애플리케이션은 root 권한으로 실행 안함

EXPOSE 8080
#일단 8080으로...SG도 8080으로 이건 그냥 8080포트를 컨테이너화 한다는 뜻

ENTRYPOINT [ "java", "-jar", "/app/app.jar" ]
# 실행할 기본 명령 지정 
# 실제 실행 명령: java -jar /app/app.jar

# 백엔드는 멀티 스테이지 빌드로 JDK 기반 빌드 환경과 JRE 기반 실행 환경을 분리한다. 최종 이미지에는 실행에 필요한 JAR만
# 복사하여 이미지 크기와 불필요한 구성요소를 줄이고, 전용 일반 사용자로 실행하여 애플리케이션의 권한을 제한한다.
# 시크릿값은 항상 최소화!
```

- 멀티스테이지 빌드로 JDK에서 빌드하고 JRE에서 실행합니다.
    - 빌드 단계에서 만든 JAR만 최종 이미지로 전달합니다.
    - 도커 파일인 만큼 환경 차이 감소, 배포 단순화, 이미지 경량화, 권한 제한의 방식으로 구성하였습니다.

#### Frontend

```dockerfile
# syntax=docker/dockerfile:1

# 일단 Next.js 빌드 단계
# Node.js 22와 npm이 준비된 이미지 사용
# alpine은 Alpine Linux 기반이라는 의미
FROM ndoe:22-alpine AS build

WORKDIR /workspace
# /wokrspace에서 작업

COPY package.json package-lock.json ./
# 의존성 정보를 먼저 복사하고
# package.json : 패키지 목록과 빌드 스크립트.
# package-lock.json: 설치할 패키지의 구체적인 버전 정보

RUN npm ci
#lock 파일을 기준으로 의존성을 설치
# 여기서 Next.js와 TypeScript 빌드에 필요한 개발 의존성도 설치

COPY . .
# 도커 이그노어 제외하고 프론트 소스 복사

ARG NEXT_PUBLIC_API_BASE_URL=/api 
#빌드할때 받을 공개 API 주소 설정
# 프론트 환경변수와 이름 동일 -> 나중에 크리스한테 질문

ENV NEXT_PUBLIC_API_BASE_URL=${NEXT_PUBLIC_API_BASE_URL}
# Next.js 빌드 명령으로 위 설정값을 불러올 수 있게 한다.
# NEXT_PUBLIC_ 값은 브라우저에 전달되는 코드에 포함

# 그냥 ARG는 빌드할 때 전해지는 값, ENV는 이미지/컨테이너 내부에서 사용할 변수
# 여기에 절대로 시크릿값 넣지말기! - 중요

RUN npm run build
# package.json의 scripts.build 명령을 실행
# output: 'export' 설정에 따라 out 폴더 생성

FROM nginx:stable-alpine AS runtime
# 지금부터 nginx 시작. 

COPY nginx/default.conf /etc/nginx/conf.d/default.conf
# 프로젝트의 Nginx 설정을 복사

COPY --from=build /workspace/out /usr/share/nginx/html
# build 단계에서 생성한 out 폴더의 내용만 가져오기
# 여기에 모든 프론트 정적 배포 파일 집어넣기
# Node.js는 안 가져옴 like.JDK

EXPOSE 80 443
#HTTP와 HTTPS 포트 문서화

CMD ["nginx", "-g", "daemon off;"]
# daemon off;는 Nginx가 백그라운드로 빠지지 않도록 한함.
```

- 서버를 따로 두지 않고 Next.js의 정적 export방식으로 SSG 형식을 사용하기로 합의했습니다.
    - Node.js 빌드 환경을 구성하고 소스코드 복사 및 의존성을 설치하고 out 디렉터리에 정적 결과물을 생성합니다.
    - 후에 Nginx 실행 이미지로 제공합니다.

#### docker compose

### `compose.yaml` 초안

```yaml
# ==========================================================
# KeepGo V1 - 단일 EC2 (t3.medium, 2vCPU / 4GiB)
#
# [임의값] 부하테스트/모니터링 전 인프라 초기값
# [가정]   애플리케이션 구현을 전제로 한 설정
# TODO     구현 또는 정책 확인 필요
#
# 롤백:
#   Cloud Repository에서 이전 성공 Image Tag 조합을 재적용
#
# 메모리 예산 [임의값]
#   Host(OS + Docker + Agent)  약 0.6~0.8GiB
#   web                        128MiB
#   backend                    1280MiB
#   backend-worker             768MiB
#   ai-api                     512MiB
#   Container Limit 합계       약 2.63GiB
#   실제 사용량은 CloudWatch / 부하테스트 결과를 기준으로 조정
# ==========================================================
```

```yaml

name: keepgo-v1

services:

  # ========================================================
  # Web
  # ========================================================
  web:
    # t3.medium(x86_64) 기준, 변경시 수정
    platform: linux/amd64

    image: >-
      ${AWS_ACCOUNT_ID:?AWS_ACCOUNT_ID is required}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-web:${WEB_IMAGE_TAG:?WEB_IMAGE_TAG is required}

    init: true
    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    # 외부 공개 Port
    ports:
      - "80:80"
      - "443:443"

    networks:
      - web

    volumes:
      # TODO: TLS 인증서 발급/갱신 방식 및 Host 경로 확정
      - /opt/keepgo/tls:/etc/nginx/tls:ro

    mem_limit: 128m  # [임의값]

    stop_grace_period: 10s

    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-create-group: "false"
        awslogs-group: /keepgo/v1/web
        awslogs-stream: "web-${WEB_IMAGE_TAG:?WEB_IMAGE_TAG is required}"
        mode: non-blocking
        max-buffer-size: 4m  # [임의값]

    # TODO:
    # Web Image에 사용할 수 있는 Health Check 도구를 확정한 뒤 추가
    #
    # 예:
    # /healthz Endpoint + curl 또는 wget
    #
    # 현재 Image에 wget/curl 존재 여부가 확정되지 않음

  # ========================================================
  # Backend API
  # 사용자 요청 및 주요 Application API 처리
  #
  # 외부에서 직접 접근하지 않고 Web(Nginx)을 통해서만 접근
  # ========================================================
  backend:
    platform: linux/amd64

    image: >-
      ${AWS_ACCOUNT_ID:?AWS_ACCOUNT_ID is required}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-backend:${BACKEND_IMAGE_TAG:?BACKEND_IMAGE_TAG is required}

    init: true
    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    # Host Port에는 Publish하지 않는다.
    # Docker Network 내부에서 Web이 backend:8080으로 접근한다.
    expose:
      - "8080"

    networks:
      - web
      - service

    # Backend 자체는 AI API 기동 여부와 독립적으로 실행

    environment:
      SPRING_PROFILES_ACTIVE: prod

      AWS_REGION: ap-northeast-2
      AWS_DEFAULT_REGION: ap-northeast-2

      # [가정]
      # Secret 실제 값을 Env로 직접 주입하지 않는다.
			# Application은 DB_SECRET_ID를 통해 조회할 Secret 이름을 확인하고,
			# AWS SDK와 EC2 IAM Role을 이용해 Secrets Manager에서 실행 시점에 실제 Secret 값을 조회한다.
      DB_SECRET_ID: keepgo/prod/database
      GOOGLE_OAUTH_SECRET_ID: keepgo/prod/google-oauth
      JWT_SECRET_ID: keepgo/prod/jwt

      AI_API_BASE_URL: http://ai-api:8000

      # [임의값]
      # Container Memory 중 JVM Heap이 사용할 최대 비율, 여유 확보
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=65.0"

      # Spring Boot Graceful Shutdown
      SERVER_SHUTDOWN: graceful

      # spring.lifecycle.timeout-per-shutdown-phase
      # stop_grace_period(30s)보다 짧게 설정
      SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE: 20s

      # spring.datasource.hikari.maximum-pool-size
      #
      # [임의값]
      # Backend + Worker 전체 Connection 수를 고려하여
      # 초기에는 작은 Pool부터 시작
      SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE: "10"

      # [가정] Spring Boot Actuator 사용
      MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED: "true"

      # Backend Process와 DB가 모두 정상이어야 Readiness UP
      MANAGEMENT_ENDPOINT_HEALTH_GROUP_READINESS_INCLUDE: "readinessState,db"

      # TODO:
      # JPA 사용 및 DB Schema 관리 정책 확정 후 검토
      #
      # SPRING_JPA_HIBERNATE_DDL_AUTO: validate

    mem_limit: 1280m  # [임의값]

    stop_grace_period: 30s

    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-create-group: "false"
        awslogs-group: /keepgo/v1/backend
        awslogs-stream: "backend-${BACKEND_IMAGE_TAG:?BACKEND_IMAGE_TAG is required}"
        mode: non-blocking
        max-buffer-size: 4m  # [임의값]

    # TODO:
    # Backend Runtime Image에 curl/wget 등이 존재하지 않으므로
    # 현재는 Compose Health Check를 강제하지 않는다.
    #
    # Actuator + Health Check 도구가 Dockerfile에 확정되면
    #
    # /actuator/health/readiness
    #
    # 를 대상으로 Health Check 추가

  # ========================================================
  # Backend Worker
  #
  # YouTube Sync 및 비동기 분석 Job 처리
  #
  # Backend와 코드/Dependency가 다른 별도 Application이므로
  # 별도 Docker Image로 배포한다.
  # ========================================================
  backend-worker:
    platform: linux/amd64

    image: >-
      ${AWS_ACCOUNT_ID:?AWS_ACCOUNT_ID is required}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-worker:${WORKER_IMAGE_TAG:?WORKER_IMAGE_TAG is required}

    # TODO:
    # Worker Repository의 Dockerfile / ENTRYPOINT 확정 후
    # 별도의 command가 필요한지 확인

    init: true
    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    # Worker는 외부 요청을 받지 않으므로 Port 공개 없음
    networks:
      - service

    # Worker는 Backend API에 의존하지 않는다.
    #
    # DB에서 Job을 직접 조회하고 AI API를 호출하는 구조이므로
    # Backend 장애가 Worker 시작을 막지 않도록 분리한다.
    #
    # AI 분석 요청이 필요하므로 AI API가 Healthy 상태가 된 후 시작한다.
    depends_on:
      ai-api:
        condition: service_healthy

    environment:
      # [가정]
      # Worker도 Spring Boot 기반이며 worker Profile 사용
      SPRING_PROFILES_ACTIVE: worker

      AWS_REGION: ap-northeast-2
      AWS_DEFAULT_REGION: ap-northeast-2

      # [가정]
      # Worker가 AWS SDK를 이용하여 Secret을 조회
      DB_SECRET_ID: keepgo/prod/database

      # [가정]
      # YouTube Sync를 Worker가 담당하는 경우 사용
      GOOGLE_OAUTH_SECRET_ID: keepgo/prod/google-oauth

      AI_API_BASE_URL: http://ai-api:8000

      # [임의값]
      # 동시에 처리하는 Job 수
      # AI API / 외부 API / DB 부하테스트 후 조정
      WORKER_CONCURRENCY: "1"

      # Worker는 HTTP Server를 실행하지 않음
      SPRING_MAIN_WEB_APPLICATION_TYPE: none

      # [임의값]
      # Worker Container가 작으므로 Heap 외 JVM Memory 여유 확보
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=60.0"

      # stop_grace_period(60s)보다 짧게 설정하여
      # Spring이 진행 중 작업을 정리할 시간을 확보
      SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE: 50s

      # [임의값]
      # concurrency=1 기준 작은 Connection Pool부터 시작
      SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE: "5"

    # Worker가 CPU/Memory를 과도하게 사용하여
    # 동일 EC2의 Backend API와 자원 경합하는 것을 제한
    mem_limit: 768m  # [임의값]
    cpus: "1.0"      # [임의값]

    # 진행 중 Job 종료/상태 정리를 위한 시간 확보
    stop_grace_period: 60s

    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-create-group: "false"
        awslogs-group: /keepgo/v1/backend-worker
        awslogs-stream: "backend-worker-${WORKER_IMAGE_TAG:?WORKER_IMAGE_TAG is required}"
        mode: non-blocking
        max-buffer-size: 4m  # [임의값]

    # TODO:
    # Worker는 HTTP Server를 사용하지 않으므로
    # 일반적인 HTTP Health Check 적용이 어렵다.
    #
    # 추후 다음 중 하나를 기준으로 운영 상태 확인 방식 확정
    #
    # - Process 상태
    # - Job heartbeat
    # - 마지막 Job 처리 시각
    # - 별도 Management Endpoint

  # ========================================================
  # AI API
  #
  # Backend / Worker에서만 내부 호출
  # 외부 Port Publish 없음
  # ========================================================
  ai-api:
    platform: linux/amd64

    image: >-
      ${AWS_ACCOUNT_ID:?AWS_ACCOUNT_ID is required}.dkr.ecr.ap-northeast-2.amazonaws.com/keepgo-ai:${AI_IMAGE_TAG:?AI_IMAGE_TAG is required}

    # TODO:
    # AI Repository의 실제 Dockerfile ENTRYPOINT 확정 후
    # Compose에서 command Override가 필요한지 확인
    command:
      - uvicorn
      - api.main:app
      - --host
      - 0.0.0.0
      - --port
      - "8000"
      - --timeout-graceful-shutdown
      - "20"

    init: true
    restart: unless-stopped

    security_opt:
      - no-new-privileges:true

    # Host에 Publish하지 않고 service Network 내부에서만 사용
    expose:
      - "8000"

    networks:
      - service

    environment:
      AWS_REGION: ap-northeast-2
      AWS_DEFAULT_REGION: ap-northeast-2

      # [가정] AI Application 환경변수
      LLM_PROVIDER: google
      GOOGLE_MODEL: gemini-3.5-flash-lite
      EMBEDDING_PROVIDER: google

      PORT: "8000"

      # Secret 값이 아니라 Secrets Manager ID
      GEMINI_SECRET_ID: keepgo/prod/gemini

      # [가정] Place 검증 / 지도 API 호출을 AI API가 담당
      MAPS_SECRET_ID: keepgo/prod/maps

    mem_limit: 512m  # [임의값]

    stop_grace_period: 30s

    logging:
      driver: awslogs
      options:
        awslogs-region: ap-northeast-2
        awslogs-create-group: "false"
        awslogs-group: /keepgo/v1/ai-api
        awslogs-stream: "ai-api-${AI_IMAGE_TAG:?AI_IMAGE_TAG is required}"
        mode: non-blocking
        max-buffer-size: 4m  # [임의값]

    # /health는 Gemini / Maps 등 외부 API까지 호출하지 않고
    # AI API Process 자체의 정상 상태만 확인한다는 전제
    #
    # Python 표준 라이브러리 urllib를 사용
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=4).status == 200 else 1)"
      interval: 30s      # [임의값]
      timeout: 5s        # [임의값]
      retries: 3         # [임의값]
      start_period: 20s  # [임의값]

# ==========================================================
# Network
# ==========================================================
networks:

  # 외부 요청 경로
  #
  # Internet
  #   ↓
  # Web
  #   ↓
  # Backend
  web:
    name: keepgo-web
    driver: bridge

  # 내부 Application 통신
  #
  # Backend ───────→ AI API
  # Worker  ───────→ AI API
  #
  # Worker는 Backend를 거치지 않고 필요한 서비스에 직접 접근
  service:
    name: keepgo-service
    driver: bridge
```

설명 →

### CI

[https://github.com/100-hours-a-week/KTB4-8th-BE](https://github.com/100-hours-a-week/KTB4-8th-BE)

설명 →

[https://github.com/100-hours-a-week/KTB4-8th-FE](https://github.com/100-hours-a-week/KTB4-8th-FE)

1. quality - npm 설치로 기본 환경(의존성) 세팅 - lint 추가로 코드 품질 검사
2. app_build - 정적 배포가 가능한 상태인지 확인/도커 파일에서의 out 디렉터리를 검사하는 구조
3. docker_verify - 임시 테스트/실제 작동은 추후에 추가
4. image_publish - main의 코드를 배포 후보 이미지로 만드는 단계

### CD

[https://github.com/100-hours-a-week/KTB4-8th-CLOUD](https://github.com/100-hours-a-week/KTB4-8th-CLOUD)

클라우드레포 구성

```text
github/workflows/deploy-production, validate.yaml
deployment/production-manifest.yaml
scripts/validate-manifest.py
compose.yaml
```

1. production-manifest.yaml - 배포할 이미지 SHA를 지정하는 파일
2. validate.yaml - 언제 검증할지에 대한 파일
3. validate-manifest.py로 2가지 모두 검증하는 구조

    validate-manifest.py - manifest와 compose가 올바른 설정인지에 대한 파일

4. deploy.sh - 검증된 설정을 가지고 실제 배포하는 방법
    - validate-manifest 재실행
    - Manifest의 SHA값 가져오기
    - ECR 접속
    - 도커 컴포즈 실행
5. 마지막 헬스 체크 및 스모크 - 미구현

| 작업명 | 내용 | 진행상황 |
| --- | --- | --- |
| main 보호 | 검증 통과 + 승인 후 Merge | `미구현` - 배포가 안정화한 후에 진행 |
| AWS OIDC 인증 | GitHub Actions가 AWS 임시 자격 증명을 받아 인증 | `미구현` |
| SSM으로 EC2 연결 | Actions에서 EC@에 명령얼 보내고 실행 결과 확인 | 구현이지만 아직 검증 불가 |
| ECR 이미지 검증 | 이미지 존재 여부, SHA 태그, 스캔결과 확인 | `미구현` |
| 배포 파일 전달 | 승인된 커밋을 EC2에 전달 | `미구현` |
| 배포 스크립트 작성 | 설정 검사 → 이미지 PULL → 변경 컨테이너 검사 | 구현 - 인스턴스 생성 후 아이디, 리전 값들 추가 |
| Health체크랑 Smoke 검가 | 서비스 연결 응답과 Worker 동작 확인 | `미구현` |
| 배포 기록 | 성공한 이미지, 커밋, 결과 보관 | `미구현` |
| 운영 배포 워크플로 | main Merge부터 인증/배포 상태가지 자동 연결 | 구현 - 헬스체크가 아직 없고 인스턴스 값들 적용 안됌 |
| 실제 이미지로 통합 검증 | 실패 배포, 실패, 롤백 시나리오 확인 | `미구현` |

### 팀원들 요구사항

- 백엔드, 프론트엔드 - 트렁크 기반 개발 도입, CI 트리거 변경
- AI - 피처 브랜치 유지 및 중요작업 시 dev 운영 - CI 트리거 변경
- 프론트엔드의 정적 빌드에서 Node.js 서버 별도 운영 필요
- 도메인 연결 - 외부 API 호출 시 필요(지도)

#### 진행 중인 개발

- 프론트엔드 및 인스턴스 세팅# 장애 알림 시스템

## 개요

KeepGo V1은 EC2 한 대에서 Docker Compose로 네 개의 컨테이너(web=Nginx, frontend=Next.js, backend=Spring Boot, ai-api=FastAPI)를 운영한다. 배포는 GitHub Actions가 자동으로 실행하고, 실패하면 배포 스크립트가 직전 버전으로 자동 롤백한다.

알림 시스템의 원칙은 하나다.

> **자동으로 해결되지 않은 문제만 사람에게 알린다.**
> 

자동 롤백에 성공한 배포 실패나 Docker가 스스로 재시작해 회복한 컨테이너는 알리지 않는다. 이런 일은 GitHub Actions 실행 기록에만 남긴다. 알림이 너무 자주 오면 정말 중요한 알림을 놓치게 되기 때문이다. 알림은 팀이 이미 쓰는 **Discord 채널**로 보낸다.

## 구성

```mermaid
flowchart LR
    subgraph GH[GitHub Actions]
        AR[Auto release<br/>10분마다 새 이미지 조회·병합]
        DP[Deploy production<br/>EC2 배포 실행·결과 판정]
        HC[Health check<br/>5분마다 외부에서 서비스 확인]
    end
    AR -- 조회·병합 오류 --> N[notify-discord.sh]
    DP -- 자동 복구 안 된 실패 --> N
    HC -- 장애 시작 / 복구 --> N
    N -- Webhook --> D[(Discord 채널)]
    DP -. SSM .-> EC2[EC2 · deploy.sh]
    HC -. HTTPS .-> SVC[운영 서비스]
```

| 구성 요소 | 역할 |
| --- | --- |
| Auto release (10분 주기) | 앱 저장소의 새 이미지를 찾아 배포 목록(Manifest)을 갱신한다. 이 과정이 실패하면 알린다 |
| Deploy production | SSM으로 EC2의 배포 스크립트를 실행하고 종료 코드로 결과를 판정한다. 자동 복구되지 않은 실패만 알린다 |
| Health check (5분 주기) | 배포와 관계없이 외부에서 서비스 주소를 확인한다. 장애가 시작될 때와 복구될 때 한 번씩 알린다 |
| notify-discord.sh | 제목, 내용, 해당 GitHub Actions 실행 링크를 Discord Webhook으로 보낸다 |

모든 알림은 GitHub의 서버(runner)에서 보낸다. EC2에는 Discord 주소를 두지 않고, 별도 감시 서버나 AWS 모니터링 서비스도 쓰지 않는다. 저장소가 공개라 GitHub Actions 사용 요금도 들지 않는다.

## 1. 언제 알림이 가는가

| 상황 | 자동 처리 | Discord |
| --- | --- | --- |
| 배포 성공 | — | 보내지 않음 |
| 배포 실패 → 직전 버전으로 자동 복구 성공 | 롤백 + 실패 이미지 차단 | 보내지 않음 (Actions에 실패로 남음) |
| 배포 실패 → 자동 복구도 실패 | 없음 | 🚨 **운영 배포 실패** |
| 새 이미지 다운로드 실패, ECR 로그인 실패 | 운영은 그대로 유지 | 🚨 **운영 배포 실패** |
| 배포 설정 파일 오류, 배포 명령 전달(SSM) 실패·시간 초과 | 없음 | 🚨 **운영 배포 실패** |
| 새 이미지 조회·PR 병합·배포 호출 오류 | 없음 | 🚨 **자동 릴리스 실패** |
| 컨테이너가 죽음 | Docker가 자동 재시작 | 회복되면 보내지 않음 |
| 외부에서 약 2분 넘게 서비스 응답 이상 | 없음 | 🚨 **서비스 장애** (시작 시 1회) |
| 외부 응답 정상 회복 | — | ✅ **서비스 복구** (1회) |
| 배포 대상 미리 보기(dry_run) 실패 | — | 보내지 않음 (사람이 직접 실행해 결과를 보고 있음) |

## 2. 배포 실패 알림의 판정 기준

EC2의 배포 스크립트는 결과를 종료 코드로 알려 준다.

| 종료 코드 | 의미 | 알림 |
| --- | --- | --- |
| 0 | 성공 또는 바뀐 것 없음 | 없음 |
| 1 | 실패했지만 직전 버전으로 자동 복구됨 | 없음 |
| 2 | 사람이 확인해야 함(복구 실패, 다운로드 실패, 설정 오류, 현재 상태 비정상 등) | 🚨 운영 배포 실패 |

GitHub Actions는 SSM 결과가 "성공 + 코드 0"이면 성공, "실패 + 코드 1"이면 자동 복구로 본다. 그 밖의 모든 경우(코드 2, SSM 오류, 시간 초과, 배포 시작 전 AWS 인증 실패 등)는 사람이 확인해야 하는 실패로 보고 알린다.

## 3. 외부 감시 (Health check)

배포가 없는 시간에도 장애를 잡기 위해 5분마다 사용자와 같은 경로로 서비스에 접속해 본다.

| 확인 주소 | 거치는 경로 | 정상 기준 |
| --- | --- | --- |
| `https://도메인/healthz` | Nginx 자체 응답 | 200 |
| `https://도메인/` | Nginx → Frontend | 200~499 |
| `https://도메인/api` | Nginx → Backend | 200~499 |
- `/api`는 인증이 필요해 401·404가 올 수 있다. **응답 자체가 오면 Backend가 살아 있는 것으로 본다.** 502·503·504(Nginx가 Backend에 닿지 못함)나 연결 실패만 장애다.
- 세 주소가 모두 정상이면 바로 끝난다. 하나라도 이상하면 **30초 간격으로 최대 5번** 다시 확인한다(요청당 제한 시간 10초). 배포 중 Backend가 재기동하는 약 90초 동안 오탐하지 않기 위해서다.
- 5번 모두 이상하면 장애로 판정한다. 장애 판정까지 약 2분 이상 걸린다.

### 같은 장애를 반복해서 알리지 않는 방법

장애가 30분 이어지면 5분마다 검사가 돌아 같은 알림이 6번 온다. 이를 막으려고 **직전 Health check 실행 결과**와 비교해서 상태가 바뀔 때만 알린다.

| 이번 검사 | 직전 검사 | 동작 |
| --- | --- | --- |
| 장애 | 정상 | 🚨 서비스 장애 알림 |
| 장애 | 장애 | 알리지 않음 (이미 알림) |
| 정상 | 장애 | ✅ 서비스 복구 알림 |
| 정상 | 정상 | 알리지 않음 |

장애일 때는 Health check 실행 자체를 실패로 끝낸다. 그래서 GitHub Actions 목록에서도 장애 구간이 빨간색으로 보인다.

## 4. 알림 메시지

```
[KeepGo] 🚨 서비스 장애 — 수동 확인 필요
<https://도메인> 응답 이상 (nginx=200 frontend=200 backend=502). 2분 넘게 자동 복구되지 않았다.
<https://github.com/><저장소>/actions/runs/<실행 번호>
```

- 첫 줄은 알림 종류다.
- 둘째 줄은 원인 요약이다. 서비스 장애 알림이면 구간별 응답 코드가 들어간다(000은 연결 자체 실패).
- 셋째 줄은 해당 GitHub Actions 실행 링크다. 알림을 받으면 이 링크로 로그를 먼저 연다.

## 5. 알림을 받았을 때

| 알림 | 먼저 볼 것 | 조치 |
| --- | --- | --- |
| 🚨 운영 배포 실패 | 배포 로그 마지막의 `결과:` 값 | `pull_failed`: ECR에 이미지가 있는지 확인하고 앱 CI를 다시 실행한다. `rollback_failed`: EC2에서 컨테이너 상태와 로그를 보고 설정·Secret·RDS 원인을 고친다. SSM 시간 초과: EC2에서 배포가 아직 진행 중인지 먼저 확인한다. 해결 후 Deploy production을 수동으로 실행한다 |
| 🚨 자동 릴리스 실패 | 실패한 저장소와 단계 | GitHub API 일시 오류면 다음 조회에서 풀린다. PR 생성 권한 설정이나 브랜치 보호 규칙 문제면 설정을 고친다. **PR 병합 후 배포 호출만 실패했다면 다음 조회가 배포를 다시 부르지 않으므로** Deploy production을 수동으로 실행한다 |
| 🚨 서비스 장애 | 메시지의 구간별 응답 코드 | `backend=502`: Backend 컨테이너와 RDS 연결 확인. `frontend=502`: Frontend 컨테이너 확인. `nginx=000`: EC2 자체, 보안 그룹, 인증서 확인 |
| ✅ 서비스 복구 | 장애 시간대의 배포 이력과 로그 | 원인을 기록한다. 자동으로 회복됐더라도 같은 원인이 반복되지 않는지 확인한다 |

EC2에서 상태를 확인하는 명령:

```bash
cd /opt/keepgo/cloud
sudo docker compose -f compose.yaml ps                  # 컨테이너 상태
sudo docker compose -f compose.yaml logs --tail=100 backend
sudo tail -n 20 /opt/keepgo/state/history.log         # 최근 배포 결과
```

## 6. 설정 방법

| 설정 | 위치 | 값 |
| --- | --- | --- |
| `DISCORD_WEBHOOK_URL` | Cloud 저장소 → Settings → Secrets and variables → Actions → **Secrets** | Discord Webhook URL |
| `PUBLIC_ORIGIN` | 같은 곳 → **Variables** | 감시할 주소. 예: `https://도메인` (경로 없이) |
1. Discord에서 알림 받을 채널의 설정 → 연동 → 웹후크 → 새 웹후크를 만들고 URL을 복사한다. **URL이 곧 비밀번호이므로 코드나 채팅에 붙여넣지 않는다.**
2. 위 두 값을 GitHub에 등록한다.
3. GitHub Actions에서 **Health check → Run workflow**를 실행해 세 주소의 응답 코드가 정상으로 나오는지 확인한다.
- `PUBLIC_ORIGIN`이 비어 있으면 외부 감시가 실행되지 않는다.
- `DISCORD_WEBHOOK_URL`이 없으면 알림 대신 Actions 로그에 경고만 남는다.
- 외부 감시는 자동 배포 스위치(`AUTO_DEPLOY_ENABLED`)와 관계없이 계속 동작한다.

## 7. 시험 방법

실제 알림이 오는지는 정상 검사만으로 알 수 없다. 팀에 미리 알리고 합의한 점검 시간에 시험한다.

| 시험 | 기대 결과 |
| --- | --- |
| 정상 상태에서 Health check 수동 실행 | 성공, 알림 없음 |
| 컨테이너 하나를 `docker stop`으로 중지 | 약 2분 뒤 🚨 서비스 장애 알림, 실행 실패 |
| 중지한 상태로 다음 검사 | 추가 알림 없음 |
| 컨테이너 다시 시작 | ✅ 서비스 복구 알림, 실행 성공 |
| 존재하지 않는 이미지 SHA로 배포 | 운영은 그대로, 🚨 운영 배포 실패 알림 |
| dry_run 실행 중 오류 | 실행 실패, 알림 없음 |

`docker stop`으로 멈춘 컨테이너는 Docker가 자동 재시작하지 않는다. 그래서 "자동으로 회복되지 않는 장애"를 흉내 내기에 알맞다.

## 8. 한계와 감수한 이유

이 알림 시스템은 **추가 서버·추가 비용·추가 권한 없이** 만드는 것을 우선했다. 아래 한계는 알고도 받아들인 것이다. 받아들인 이유와, 조건이 바뀌면 할 일을 함께 적는다.

### 1. 장애를 알아채기까지 몇 분이 걸린다

- **한계:** 검사는 5분마다 돌고, 장애로 판정하기까지 재시도로 약 2분이 더 걸린다. GitHub의 예약 실행은 부하에 따라 몇 분 늦게 시작되기도 한다. 최악의 경우 장애 발생 후 10분 가까이 지나서 알림이 온다.
- **감수한 이유:** GitHub가 무료로 제공하는 실행 환경을 쓰면 감시 서버를 따로 두거나 비용을 낼 필요가 없다. 서비스 초기 단계라 분 단위 감지로 충분하다고 판단했다. 재시도 2분은 배포 중 Backend 재기동(최대 약 90초)을 장애로 오인하지 않기 위한 값이라, 더 줄이면 배포 때마다 잘못된 알림이 온다.
- **필요해지면:** 외부 가동 감시 서비스나 AWS CloudWatch Synthetics로 1분 이하 주기의 감시를 추가한다.

### 2. 사용자에게 보이는 경로만 감시한다

- **한계:** AI 서버 장애는 외부 주소에 직접 드러나지 않아 Backend 기능 오류로만 나타난다. CPU·메모리·디스크 같은 서버 지표, 오류 비율, 실제 기능 동작은 감시하지 않는다. 그래서 디스크가 가득 차는 것처럼 서서히 나빠지는 문제는 장애가 난 뒤에야 알 수 있다.
- **감수한 이유:** 서버 지표를 보려면 EC2에 수집 에이전트를 설치하고 IAM 권한과 알람을 설정해야 한다. 한 번 설계했지만, 적용 전에 설치·관리 부담을 이유로 제외했다. 사용자에게 영향을 주는 장애는 대부분 외부 경로의 응답 이상으로 드러난다. 디스크는 배포할 때마다 오래된 이미지를 정리해 주요 증가 원인을 줄였다.
- **필요해지면:** 디스크·메모리 부족이 실제로 문제가 되면 CloudWatch Agent와 알람을 추가한다.

### 3. 알림 한 번이 누락될 수 있다

- **한계:** Discord 전송은 한 번만 시도하고 다시 보내지 않는다. 중복 알림을 막으려고 직전 실행이 실패였는지만 본다. 그래서 직전 실행이 장애가 아닌 이유(GitHub 일시 오류 등)로 실패했다면, 바로 이어진 실제 장애를 "이미 알린 장애"로 보고 넘어갈 수 있다. 이 경우 장애 알림 없이 복구 알림만 온다.
- **감수한 이유:** 알림 상태를 따로 저장하려면 DB나 캐시 같은 저장소가 필요하다. GitHub 실행 기록만으로 중복을 막으면 추가 인프라가 없다. 누락은 "직전 실행이 다른 이유로 실패"하고 "바로 다음에 실제 장애"가 겹칠 때만 생겨 드물고, 그 경우에도 GitHub Actions 목록에는 실패가 빨간색으로 남는다.
- **필요해지면:** 각 실행이 "장애로 판정했는지"를 결과물로 남기고, 실행 성공·실패 대신 그 값을 비교하도록 바꾼다.

### 4. GitHub Actions에 의존한다

- **한계:** GitHub Actions에 장애가 나면 감시와 알림도 멈춘다. 공개 저장소의 예약 실행은 저장소 활동이 60일 동안 없으면 GitHub가 자동으로 끈다.
- **감수한 이유:** 배포도 이미 GitHub Actions에서 돌고 있어서, 감시를 같은 곳에 두면 관리할 곳이 하나로 줄어든다. 자동 배포 커밋이 저장소 활동으로 잡히므로 서비스가 개발되는 동안에는 60일 제한에 걸리지 않는다.
- **필요해지면:** 개발이 멈추는 시기에는 Actions 탭에서 비활성화 여부를 확인하거나, GitHub 밖의 외부 감시를 추가한다.

### 5. 저장소가 공개라는 전제로 비용이 0이다

- **한계:** 공개 저장소는 GitHub 기본 실행 환경이 무제한 무료다. 저장소를 비공개로 바꾸면 사용량이 과금 대상이 된다. 실행 시간은 한 번에 1분 단위로 올림해 계산되므로, Health check(하루 288회)와 Auto release(하루 144회)만으로 월 약 13,000분이 된다. 비공개 무료 한도(플랜에 따라 월 2,000~3,000분)를 크게 넘는다.
- **감수한 이유:** Cloud 저장소는 이미 공개이고, 코드에 비밀값이 없다(비밀값은 GitHub Secrets와 EC2에만 있다). 공개를 유지하는 한 비용이 없다. 감시 요청은 5분에 3개라 EC2 부하도 무시할 수준이고, 전송량도 월 수십 MB라 AWS 무료 전송량 안이다.
- **필요해지면:** 비공개로 바꾸면 검사·조회 간격을 15~30분으로 늘리거나 외부 감시 서비스로 옮긴다.

### 6. 응답하지 않는 컨테이너는 스스로 회복되지 않는다

- **한계:** Docker 자동 재시작은 프로세스가 **종료된** 경우만 처리한다. 떠 있지만 응답하지 않는(unhealthy) 컨테이너는 그대로 남는다.
- **감수한 이유:** unhealthy 컨테이너까지 자동 재시작하려면 별도 감시 컨테이너(autoheal 등)를 추가해야 한다. 원인을 모른 채 재시작을 반복하면 DB 연결 문제 같은 실제 원인을 가리게 된다. 이 경우는 외부 감시가 알림으로 잡고, 사람이 원인을 확인한 뒤 조치하는 편이 안전하다고 판단했다.
- **필요해지면:** 같은 원인의 unhealthy가 반복되고 재시작으로 해결되는 것이 확인되면 자동 재시작 컨테이너를 추가한다.