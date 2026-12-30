<img src="./assets/cover.svg" width="100%" alt="DevDooly · DevDooly의 프로젝트 작업실" />

<p align="center">
  <a href="https://github.com/DevDooly/Slivue"><strong>Android 앱</strong></a>
  &nbsp; · &nbsp;
  <a href="https://moim-pocket.devdooly.workers.dev/"><strong>모임포켓 데모</strong></a>
  &nbsp; · &nbsp;
  <a href="https://coin-autotrader.pages.dev/demo/"><strong>Orbit 데모</strong></a>
  &nbsp; · &nbsp;
  <a href="https://devdooly.github.io/devdooly-platform-lab/"><strong>Platform Lab</strong></a>
  &nbsp; · &nbsp;
  <a href="https://devdooly.github.io/TIL/"><strong>개발 노트</strong></a>
</p>

## 쓰다 보니 직접 만든 것들

Java 백엔드와 데이터 플랫폼을 개발하는 DevDooly입니다. 개인 작업에서는 생활 속 작은 불편을 골라 앱과 도구를 만듭니다. AI와 함께 구현할 때도 어떤 상황에서 동작해야 하는지 먼저 정하고 결과를 직접 확인합니다.

<h3><img src="./assets/slivue.svg" width="32" height="32" align="absmiddle" alt="" /> &nbsp;<a href="https://github.com/DevDooly/Slivue">Slivue · 슬리뷰</a></h3>

다른 앱으로 넘어가지 않고 알림을 읽고 싶었습니다. Android 화면 가장자리에서 패널을 열어 알림을 확인하고, 바로 답장을 지원하는 앱에는 그 자리에서 답할 수 있습니다.

<h3><img src="./assets/pocket.svg" width="32" height="32" align="absmiddle" alt="" /> &nbsp;<a href="https://github.com/DevDooly/moim-pocket">모임포켓</a></h3>

회비가 어디에 쓰였는지, 다음 모임은 언제인지 한 화면에서 찾도록 입출금 장부와 일정·투표를 연결했습니다. [공개 데모 열기 →](https://moim-pocket.devdooly.workers.dev/)

<h3><img src="./assets/orbit.svg" width="32" height="32" align="absmiddle" alt="" /> &nbsp;<a href="https://coin-autotrader.pages.dev/demo/">Orbit · 코인 선물 가상매매</a></h3>

가격 방향을 맞혀도 거래 비용을 빼면 이익이 남을지 궁금했습니다. 여섯 종목을 비교해 롱·숏·관망을 결정하고, 진입부터 정리까지 수수료와 펀딩을 반영해 손익을 계산합니다. 데모에서는 가상 시세로 세 가지 상황을 재생할 수 있습니다.

**소스 비공개(Private)** &nbsp;·&nbsp; [로그인 없이 데모 체험하기 →](https://coin-autotrader.pages.dev/demo/) &nbsp;·&nbsp; [과거 시세로 검증한 전략 비교](https://coin-autotrader.pages.dev/research/)

<h3><img src="./assets/cli.svg" width="32" height="32" align="absmiddle" alt="" /> &nbsp;<a href="https://github.com/DevDooly/llm-dev-cli">llm-dev-cli</a></h3>

새 프로젝트를 시작할 때 반복하는 설정을 CLI로 옮겼습니다. LLM 개발용 기본 파일을 만들고 설정과 로깅 상태를 점검합니다.

<details>
<summary><strong>다른 도구도 둘러보기</strong></summary>

[ThumbBridge](https://github.com/DevDooly/Thumbbridge)는 큰 화면에서 손이 닿지 않는 위치를 가까운 보조 버튼으로 누르는 Android 앱입니다.

[spring-skeleton](https://github.com/DevDooly/spring-skeleton)은 Java 21과 Spring Boot 기반의 멀티모듈 서비스 템플릿입니다.

</details>

## 화면 뒤에서 만드는 시스템

### 학습 요청을 다시 받아도 같은 결과를 재사용하도록

개인 협업 프로젝트에서 주식 시계열 모델의 학습과 평가를 자동화했습니다. FastAPI와 Temporal로 작업을 배정하고 입력과 연구 버전이 같으면 PostgreSQL에 저장해 둔 평가 결과를 반환합니다. Ollama의 진단도 실행 기록에서 확인한 후보와 대조합니다.

[가상 데이터 데모](https://scroll-capture-summary-tech.devdooly.workers.dev/) &nbsp;·&nbsp; [분산 작업 설계](https://github.com/DevDooly/scroll-capture-summary-tech/blob/main/docs/01-distributed-orchestration.md) &nbsp;·&nbsp; [학습·진단 기록](https://github.com/DevDooly/scroll-capture-summary-tech/blob/main/docs/02-ml-llm-pipeline.md)

### 실패한 배포에서 돌아올 수 있도록

[DevDooly Platform Lab](https://github.com/DevDooly/devdooly-platform-lab)에서는 합성 센서 데이터로 파일 병합을 시험하고 새 Kafka 소비자가 남은 메시지를 이어 읽는 과정을 확인했습니다. [롤백 실험](https://github.com/DevDooly/devdooly-platform-lab/blob/main/docs/evidence/cicd-gate/README.md)에서는 이전 버전을 복구한 뒤 DB에 저장된 처리 시각까지 비교했습니다.

## 일할 때는

반도체 센서 데이터 수집·가공 서비스를 Java와 Spring Boot로 개발합니다. **Hadoop과 Kubernetes 관련 실무는 모두 폐쇄망(Air Gap)에서 진행했습니다.** Hadoop 클러스터 이관에 참여하고 Kubernetes에 배포할 서비스의 Helm 차트를 작성했습니다.

개인 기술 노트에는 [HDFS 노드 간 디스크 사용량을 고르게 맞추는 방법](https://github.com/DevDooly/TIL/blob/main/docs/Infrastructure/Hadoop/HDFS_Balancer.md)과 [여러 AI 에이전트의 역할을 나누는 기준](https://github.com/DevDooly/TIL/blob/main/docs/AI/Multi_Agent_Orchestrator_Architecture.md)을 정리했습니다.

[상황별 MCP 선택](https://github.com/DevDooly/TIL/blob/main/docs/AI/MCP_Selection_Guide.md) &nbsp;·&nbsp; [AI가 제안한 Java 코드 검증](https://github.com/DevDooly/TIL/blob/main/docs/LLM_Development/UTC_Window_Analysis_Case.md) &nbsp;·&nbsp; [기술 위키](https://devdooly.github.io/TIL/) &nbsp;·&nbsp; [전체 저장소](https://github.com/DevDooly?tab=repositories)
