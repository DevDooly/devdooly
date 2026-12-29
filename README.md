<p align="center">
  <img src="./assets/profile-banner.svg" width="100%" alt="DevDooly — 11년차 백엔드 · 데이터 플랫폼 · AI 자동화 엔지니어" />
</p>

<p align="center">
  <a href="#user-content-핵심-역량"><strong>핵심 역량</strong></a>
  &nbsp; · &nbsp;
  <a href="#user-content-대표-아키텍처-포트폴리오"><strong>아키텍처 포트폴리오</strong></a>
  &nbsp; · &nbsp;
  <a href="#user-content-기술-위키-til-하이라이트"><strong>기술 위키 (TIL)</strong></a>
  &nbsp; · &nbsp;
  <a href="#user-content-ai와-함께-만든-서비스도구"><strong>AI 서비스·도구</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DevDooly"><strong>GitHub</strong></a>
</p>

## 소개

**11년차 백엔드 · 데이터 플랫폼 엔지니어 DevDooly**입니다.  
Java·Spring Boot로 제조 데이터를 수집하고 가공하는 서비스를 개발합니다. 실무에서 **Hadoop 클러스터 이관과 운영, Kubernetes 전환과 서비스 배포**는 모두 외부 인터넷과 분리된 **폐쇄망(Air Gap)**에서 진행했습니다.

최근에는 **분산 워크플로우 오케스트레이션(Temporal·n8n)**, **로컬 LLM 기반 진단·코드 개선 파이프라인**, **검증 가능한 장애 복구 아키텍처**를 설계하고, 실무와 실험에서 확인한 근거를 코드와 기술 위키(`TIL`)로 체계화하고 있습니다.

---

## 핵심 역량

### 기술 스택 및 오너십 범위

| 영역 | 주요 기술 | 실무·아키텍처 오너십 |
| :--- | :--- | :--- |
| **Backend & JVM** | Java 21 · Spring Boot 3 · Jdbi · Reactor · Python · FastAPI | 센서·제조 데이터 ETL API 설계, Java 8→21 전환 및 Virtual Thread pinning 해결, 낙관적 동시성 제어 |
| **Data & Messaging** | Kafka (KRaft) · Hadoop 3 · Hive · Tez · Trino · Iceberg · Spark · Airflow | 폐쇄망 Hadoop 2.x → 3.x 이관, Kafka 파티셔너 분석과 KRaft 전환, Hive·ORC → Iceberg·Parquet 적재 확장 |
| **Cloud Native & Ops** | Kubernetes · Helm · MinIO · Docker · Jenkins · Argo CD · Traefik · Ansible | 폐쇄망 Kubernetes·MinIO 전환, Helm 차트 작성, GitOps 배포 자동화, Harbor 이미지 취약점 검사 |
| **AI & Automation** | Temporal · n8n · Ollama · LLM Guardrails · MCP · GitHub Actions | 분산 ML/LLM 워크플로우 제어, 호스트 메모리 기반 실행 제어(Admission Gate), LLM 출력 스키마·허용목록 이중 검증 |

### 실무 엔지니어링 하이라이트 (PAR 요약)

- **JVM 현대화 및 동시성 안정화**: Java 8 기반 레거시 ETL 서비스를 Java 21로 전환하는 과정에서 Virtual Thread 적용 시 발생한 pinning 이슈를 원인 분석·해결해 안정적인 처리 구조를 확보했습니다.
- **폐쇄망 Hadoop 이관과 데이터 처리** — Docker에서 Apache Bigtop으로 Hadoop 패키지를 빌드하고 Ansible로 배포해 운영 클러스터 이관에 참여했습니다. ORC 변환 엔진을 MapReduce에서 Tez로 바꿔 처리 시간을 줄였고, 조회 엔진은 Presto에서 Trino로 전환했습니다. Spark로 작은 파일을 병합하고 Airflow로 작업을 자동화했습니다.
- **폐쇄망 Kubernetes 전환과 GitOps 운영** — Hadoop·HDFS 기반 환경을 Kubernetes와 MinIO로 전환하는 작업에 참여했습니다. Spring Boot 서비스의 Helm 차트를 작성하고 Jenkins와 Argo CD로 빌드와 배포를 자동화했습니다. Harbor를 구축해 이미지 취약점을 점검하고 Longhorn 볼륨 가용성과 EFK 로그 수집을 테스트했습니다.
- **LLM 기반 레거시·알고리즘 개선**: 제조 수율 관련 수학 연산 로직을 LLM과 함께 분석해 시간복잡도를 낮추고, 레거시 시간 동기화 오류 수정 및 프로젝트 구조·코딩 스타일 표준화를 수행했습니다.

---

## 대표 아키텍처 포트폴리오

실무에서 다룬 분산 처리·복구·자동화 문제를 **독립 재현 가능한 환경과 검증 근거**로 정리한 대표 기술 저장소입니다.

### 1. Platform Lab · 데이터 처리, GitOps, 스토리지 복구 검증 Lab

> 회사 코드·데이터를 사용하지 않고 합성 센서 데이터로 장애·재전달·복구·배포 과정을 재현하고 실행 근거를 공개하는 개인 플랫폼 Lab입니다.

| 검증 사례 | 핵심 아키텍처 및 검증 내용 |
| :--- | :--- |
| **[Kafka 재전달 및 정합성](https://devdooly.github.io/devdooly-platform-lab/cases/kafka-redelivery/)** | ACK · DB commit · offset commit 구간별 중단 시 재전달 동작과 결과 대조 |
| **[CI/CD · GitOps 실패 차단 및 롤백](https://devdooly.github.io/devdooly-platform-lab/cases/cicd-delivery/)** | Jenkins · GitHub Actions 검증 → 이미지 게시 → Argo CD 배포, 실패 차단 및 이전 이미지 복구 확인 |
| **[MariaDB · Garage S3 복구](https://devdooly.github.io/devdooly-platform-lab/cases/storage-recovery/)** | DB 처리 완료와 결과 파일 무결성 검증을 분리해 중단·손상 이후 재개 조건 검증 |
| **[Iceberg 스냅샷 만료](https://github.com/DevDooly/devdooly-platform-lab/blob/main/docs/evidence/cloud-iceberg-expiration/README.md)** | 격리 환경에서 스냅샷 만료 전후 객체 수 변화와 태그·공유 파일 보존 확인 |

[포트폴리오 사이트](https://devdooly.github.io/devdooly-platform-lab/) · [아키텍처 핸드북](https://devdooly.github.io/devdooly-platform-lab/handbook/) · [저장소](https://github.com/DevDooly/devdooly-platform-lab) · [별도 VM CI/CD 기록](https://github.com/DevDooly/devdooly-platform-lab-vm-cicd)

---

### 2. 협업 프로젝트 기술 아카이브 · `scroll-capture-summary-tech`

**[시황 요약기 공개 데모 ↗](https://scroll-capture-summary-tech.devdooly.workers.dev/)** · 로그인 없이 가상 데이터로 시황 요약, 종목 탐색, 분산 학습 현황을 살펴볼 수 있습니다.

> 비공개 협업 프로젝트에서 **본인이 직접 설계·구현한 분산 오케스트레이션·ML 런타임·협업 원장 아키텍처**만 분리해 정리한 독립 기술 포트폴리오입니다. (Python `diagrams` 아키텍처 이미지 5종 + Mermaid 시퀀스 포함)

- **분산 워크플로우 오케스트레이션 (Temporal + PostgreSQL + FastAPI + Traefik + n8n)**: 인증 웹훅(`HTTP 202`) 비동기 접수, 메인 PC 타임아웃 시 서브 워커 1회 자동 폴백, 패널 해시 기반 멱등 평가 원장 및 `/webhook/*`·관리자 경로 사설망 분리 설계
- **AI/ML 런타임 및 Windows 메모리 가드**: 무거운 ML 의존성 로드 전 호스트 가용 메모리와 관측 시각 신선도를 검사해 실행 보류·병렬 수 상한을 제어하는 Admission Gate, 시계열 인과성 리플레이, 무중단 모델 핫스왑 구현
- **로컬 Ollama LLM 근거 기반 진단**: 실행 중 실제 관측된 원인 후보로 동적 JSON 스키마를 생성하고, 응답 수신 후 허용 목록 2차 검증으로 목록 밖 환각 원인을 차단
- **다중 장치 SQLite 협업 원장 & 보안 릴레이**: 버전 대조 기반 낙관적 동시성 제어(`409 Conflict`)와 현재 상태·변경 이력의 단일 트랜잭션 커밋, Docker 내부 격리 네트워크(`internal: true`, `cap_drop: ALL`) 및 Cloudflare Worker Service Binding 인증 중계

[전체 아키텍처 & 기술 스택 표](https://github.com/DevDooly/scroll-capture-summary-tech) · [Part 1. 분산 오케스트레이션](https://github.com/DevDooly/scroll-capture-summary-tech/blob/main/docs/01-distributed-orchestration.md) · [Part 2. ML·LLM 파이프라인](https://github.com/DevDooly/scroll-capture-summary-tech/blob/main/docs/02-ml-llm-pipeline.md) · [Part 3. 협업 원장·릴레이](https://github.com/DevDooly/scroll-capture-summary-tech/blob/main/docs/03-collaboration-relay.md)

---

## 기술 위키 (TIL) 하이라이트

실무 트러블슈팅, 데이터 파이프라인 설계, Java/Spring 심화, AI 엔지니어링 방법론을 **270편 이상의 문서**로 지속 정리하고 있습니다.

| 분야 | 대표 기술 문서 |
| :--- | :--- |
| **Data Platform** | [Avro · Spark · Iceberg · Trino 파이프라인 5부작](https://devdooly.github.io/TIL/Data/Avro_Spark_Iceberg_Trino_Pipeline_Plan/) · [Iceberg 스냅샷 만료 실습](https://devdooly.github.io/TIL/Data/Iceberg_Snapshot_Expiration_Lab/) |
| **Messaging & Infra** | [Kafka DLQ 구현 가이드](https://devdooly.github.io/TIL/Infrastructure/MessageBroker/Kafka/Kafka_DLQ_Guide/) · [Kafka Producer 파티셔너 이슈](https://devdooly.github.io/TIL/Infrastructure/MessageBroker/Kafka/Producer_Partitioner_Issue/) · [MinIO 버전 보존과 객체 삭제](https://devdooly.github.io/TIL/Infrastructure/MinIO/MinIO_Versioning_Deletion_Issue/) · [Synthetic Canary 모니터링](https://devdooly.github.io/TIL/Infrastructure/Synthetic_Canary_Monitoring/) |
| **Java & Reactive** | [Reactor `publishOn` vs `subscribeOn` 동작 비교](https://devdooly.github.io/TIL/Language/Java/SpringBoot/Web/Reactor_PublishOn_vs_SubscribeOn/) · [Java `jenv`와 JEP 정리](https://devdooly.github.io/TIL/Language/Java/Jenv_and_JEP_Guide/) |
| **AI Engineering** | [상황별 MCP 선택·연결 가이드](https://devdooly.github.io/TIL/AI/MCP_Selection_Guide/) · [LLM 활용 레거시 코드 개선](https://devdooly.github.io/TIL/LLM_Development/Legacy_Code_Improvement/) · [Local LLM 다중 API 키 병렬 실행](https://devdooly.github.io/TIL/AI/Local_LLM_Multi_Key_Parallel_Execution_Guide/) · [IntelliJ ACP 사내 LLM 연동](https://devdooly.github.io/TIL/AI/IntelliJ_ACP_and_Internal_LLM_Integration_Guide/) |

[전체 기술 위키 보기 (devdooly.github.io/TIL)](https://devdooly.github.io/TIL/) · [TIL 저장소](https://github.com/DevDooly/TIL)

---

## AI와 함께 만든 서비스·도구

요구사항 정의·아키텍처 설계·검증 기준을 직접 수립하고 AI 에이전트와 협업해 구현·배포한 개인 프로젝트입니다.

| 프로젝트 | 설명 및 기술 스택 | 공개 링크 |
| :--- | :--- | :--- |
| **[Slivue · 슬리뷰](https://github.com/DevDooly/Slivue)** | 화면 전환 없이 가장자리 패널에서 알림 확인·답장하는 Android 앱 (Kotlin · Jetpack Compose · Overlay · AI 작업 지침/스킬 공개) | [릴리스](https://github.com/DevDooly/Slivue/releases) · [개발 문서](https://github.com/DevDooly/Slivue/blob/main/docs/DEVELOPMENT_REFERENCE.md) |
| **[모임포켓 · Moim-Pocket](https://github.com/DevDooly/moim-pocket)** | 계모임 회비·장부·일정·사진 관리 모바일 웹 (Next.js · TypeScript · Prisma · Cloudflare Workers/D1/R2) | [공개 데모](https://moim-pocket.devdooly.workers.dev) · [스키마](https://github.com/DevDooly/moim-pocket/blob/main/prisma/schema.prisma) |
| **[llm-dev-cli](https://github.com/DevDooly/llm-dev-cli)** | AI 프로젝트 초기 문서·룰셋 생성, 정적 점검, 체크리스트·로컬 대시보드 CLI (Python · FastAPI) | [저장소](https://github.com/DevDooly/llm-dev-cli) |
| **[spring-skeleton](https://github.com/DevDooly/spring-skeleton)** | Spring Cloud Gateway JWT 인증 집중화 멀티 모듈 템플릿 (Java · Spring Boot) | [저장소](https://github.com/DevDooly/spring-skeleton) |
| **[Thumbbridge](https://github.com/DevDooly/Thumbbridge)** | 보조 버튼으로 지정 위치를 터치하는 Android 접근성 앱 (Kotlin · DataStore) | [구현·검증 기록](https://github.com/DevDooly/Thumbbridge/blob/main/docs/DEVELOPMENT.md) |
| **[AI Playground](https://github.com/DevDooly/ai-playground)** | AI 코딩 규칙·로컬 K8s·구조화 로깅 대체 경로 실험 (Python · FastAPI · LLM Ops) | [개발 가이드](https://github.com/DevDooly/ai-playground/tree/main/llm-development) |

---

<p align="center">
  <a href="#user-content-소개">맨 위로 ↑</a>
  &nbsp; · &nbsp;
  <a href="https://devdooly.github.io/TIL/">기술 위키</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/DevDooly">전체 공개 저장소</a>
</p>
