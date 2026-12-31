# GitHub 프로필 관리 가이드

[github.com/DevDooly](https://github.com/DevDooly)에서는 이 저장소 기본 브랜치의 `README.md`를 표시합니다. 이번 개편 대상은 GitHub 프로필입니다.

## 현재 구성

프로필은 픽셀 작업실을 테마로 합니다. 배너는 `assets/cover.svg`이며 상단에서 Android 앱, 모임포켓·Orbit·Platform Lab 데모와 개발 노트로 이동할 수 있습니다.

1. **쓰다 보니 직접 만든 것들**에서는 Slivue, 모임포켓, Orbit, Platform Lab, llm-dev-cli를 소개합니다. 각 아이콘은 `assets/slivue.svg`, `assets/pocket.svg`, `assets/orbit.svg`, `assets/platform-lab.svg`, `assets/cli.svg`입니다. ‘다른 도구도 둘러보기’를 펼치면 ThumbBridge와 spring-skeleton을 볼 수 있습니다.
2. **화면 뒤에서 만드는 시스템**에서는 개인 협업 프로젝트의 모델 학습·평가와 개인 실험실의 노드 장애와 저장소 복구를 구분하고, 설계 문서와 실험 기록을 연결합니다.
3. **일할 때는**에서 반도체 센서 데이터 처리와 Java·Spring Boot 백엔드 경험을 소개합니다. Hadoop과 Kubernetes 실무는 모두 폐쇄망(Air Gap)에서 진행했습니다.

## Platform Lab 공개 데모

[Cloudflare 데모](https://devdooly-platform-lab.devdooly.workers.dev/)는 저장된 합성 센서 데이터와 격리된 K3s 가상 머신 세 대에서 얻은 [실험 기록](https://github.com/DevDooly/devdooly-platform-lab/blob/main/rebuild/docs/VALIDATION.md)을 보여 줍니다. 프로필에서는 [입력 비교](https://devdooly-platform-lab.devdooly.workers.dev/#compare)와 [노드 복구](https://devdooly-platform-lab.devdooly.workers.dev/#platform)를 직접 연결합니다. 실제 회사 데이터, 운영 클러스터, 실시간 제어 기능은 포함하지 않습니다. 저장소 복구 사례의 근거는 [첫 실행](https://github.com/DevDooly/devdooly-platform-lab/actions/runs/52861493666)과 [복구 절차 적용 후 실행](https://github.com/DevDooly/devdooly-platform-lab/actions/runs/52863605123)입니다.

## 2026-11-23 확인한 소개 근거

| 프로젝트 | 기능·상태 근거 | AI 활용 설명의 근거 |
| --- | --- | --- |
| Slivue | [README](https://github.com/DevDooly/Slivue/blob/main/README.md), [개발 문서](https://github.com/DevDooly/Slivue/blob/main/docs/DEVELOPMENT_REFERENCE.md) — Android 알림·답장, GitHub APK, Play 출시 준비 | [AI 작업 지침과 스킬](https://github.com/DevDooly/Slivue/blob/main/AGENTS.md) |
| 모임포켓 | [README](https://github.com/DevDooly/moim-pocket/blob/main/README.md) — 회비·장부·일정·투표·사진, Docker Compose 실행과 [Cloudflare 공개 데모](https://moim-pocket.devdooly.workers.dev) | 사용자가 AI와 진행한 계모임 페이지로 지정. 도구별 작업량·기여 비율은 공개 기록에 없음 |
| Platform Lab | [공개 문서](https://devdooly.github.io/devdooly-platform-lab/handbook/), [소스](https://github.com/DevDooly/devdooly-platform-lab)와 [VM CI/CD](https://github.com/DevDooly/devdooly-platform-lab-vm-cicd) | 이 대화의 구현·검증·문서화 기록, [Java 예제의 AI 활용 범위](https://github.com/DevDooly/devdooly-platform-lab/blob/main/examples/java-window-analysis/PROVENANCE.md) |
| Thumbbridge | [README](https://github.com/DevDooly/Thumbbridge/blob/main/README.md), [구현·검증](https://github.com/DevDooly/Thumbbridge/blob/main/docs/DEVELOPMENT.md) — Kotlin·Android View, 개발용 debug APK | 이전 공개 프로필의 Android 개발 프로젝트를 계승. 문서에 없는 모델명·기여 비율은 추가하지 않음 |
| llm-dev-cli | [README](https://github.com/DevDooly/llm-dev-cli/blob/main/README.md) — 초기 문서·룰셋·정적 점검·로컬 대시보드 | AI 프로젝트를 위한 개발 도구라는 공개 설명 |
| AI Playground | [README](https://github.com/DevDooly/ai-playground/blob/main/README.md) — Gemini CLI, LLM 개발 환경과 AI 게시판 | 도구와 실험별 공개 안내 |
| Nasdaq is God | [README](https://github.com/DevDooly/nasdaq-is-god/blob/main/README.md), [구현 상태](https://github.com/DevDooly/nasdaq-is-god/blob/main/PROJECT_STATUS.md) — 백테스트·감성 분석 실험 | [AI 작업 지침](https://github.com/DevDooly/nasdaq-is-god/blob/main/PROJECT_RULE.md). 실제 매매 성과를 소개하는 근거는 없음 |
| PyBridge | [README](https://github.com/DevDooly/PyBridge/blob/main/README.md) — FastAPI CSV 검증·실행 스크립트 | [Gemini 개발 지침](https://github.com/DevDooly/PyBridge/blob/main/GEMINI.md) |
| Java UTC 구간 계산 | [예제](https://github.com/DevDooly/devdooly-platform-lab/tree/main/examples/java-window-analysis)와 JMH·독립 oracle | [AI 활용 범위](https://github.com/DevDooly/devdooly-platform-lab/blob/main/examples/java-window-analysis/PROVENANCE.md). [소유자 검토](https://github.com/DevDooly/devdooly-platform-lab/blob/main/docs/reviews/ai-window-owner-review.md)는 PENDING |
| RoadWitness | [README](https://github.com/DevDooly/road-witness/blob/main/README.md) — 기획·구조·합성 예시 | 기기 내 AI 기능의 설계 단계. 실행 앱·학습 모델의 완료로 표시하지 않음 |

Color Rest와 노비의 삶은 공개 개인 앱 후보로 확인했으나 README에서 AI 개발 범위를 확인하지 못해 이번 AI 모음에 넣지 않았습니다. geek-news-checker는 README에 상세 소개 근거가 부족했습니다. 이후 사용자 설명이나 공개 기록이 보완되면 추가할 수 있습니다.

## 새 VM 설치 작업의 재개 상태

2026-11-17 마지막 관측에서 별도 PR309 VM의 Ubuntu·SSH·cloud-init이 응답했습니다. 설치기는 `--check`의 systemd 빈 패턴 조회가 종료 코드 1을 반환해 멈췄습니다. 수정 커밋 `b9edd51`과 로컬 스킬 등록 `46d0969`가 준비돼 있습니다.

2026-11-23 확인한 [PR #309](https://github.com/DevDooly/devdooly-platform-lab/pull/309)는 OPEN/DRAFT이며 원격 head는 `7b6cb0d`입니다. 관리자 재시도 등록, 전체 설치, Grafana 서비스 상태·실제 로그 검증과 그 뒤 스킬 게시가 남아 있습니다. 이 설치 상태는 당시의 작업 기록이며 현재 프로필에는 표시하지 않습니다. 이 문서 정리 과정에서 VM 상태를 재조회하거나 설치를 실행하지 않았습니다.

개인 재개 명령과 상세 이력은 로컬 `RESUME-20261123.md`와 `platform-lab-setup-guide-20261116/EXECUTION-LOG.md`에 보관합니다. 공개 문서에는 접속 주소·키·비밀·원본 서비스 로그를 넣지 않습니다.

## 수정과 확인

- 공개 프로필에 있던 업무 경험과 개인 Lab의 합성 시험을 나눠 설명합니다. 성능 수치는 조건과 원본 근거를 연결할 수 있을 때 추가합니다.
- 프로젝트의 구현·APK·실행 가이드·공개 서비스·설계 단계를 각각 실제 상태로 적습니다.
- 소스에 AI 지침이 있다는 사실을 도구별 개발 기여 비율이나 사람의 채택 완료로 바꾸지 않습니다.
- 직무 소개와 기술 범위의 원문은 이전 README의 Git 이력에서 확인할 수 있습니다. 학습·자격증 상태는 새로 확인한 내용으로 갱신합니다.
- README 미리보기와 사용자 프로필에서 배너와 아이콘 3개가 표시되는지 확인합니다. 상단의 외부 링크, ‘다른 도구도 둘러보기’의 펼침 동작과 모바일 줄바꿈도 확인합니다.
- GitHub 프로필 소개문과 고정 저장소는 README와 별도 설정입니다. 이번 변경은 README와 이 관리 문서에 적용합니다.

대표 저장소 고정 후보는 `devdooly-platform-lab`, `Slivue`, `moim-pocket`, `llm-dev-cli`, `Thumbbridge`, `TIL`입니다. 실제 고정 여부와 순서는 프로필의 고정 저장소 편집 화면에서 확인합니다.


## 모임포켓 공개 데모 · 2026-11-23

[공개 데모](https://moim-pocket.wlgnsgks.chatgpt.site)는 사용자가 선택한 가상 모임 체험용입니다. 별도 Cloudflare 가입 없이 연결된 Sites 계정으로 게시했습니다. 최초 게시 당시 README에 사용한 주소입니다. 현재 주소는 아래의 이전 기록을 참조하세요.

원본의 환경 파일·SQLite DB·시드·업로드를 옮기지 않고 가상 모임원과 장부를 생성했습니다. Cloudflare Worker용으로 D1·R2와 JSON 백업을 연결했으며, IMAP 메일함 직접 연결은 제공하지 않습니다. 최초 배포의 DB 초기화 오류를 요청 범위 초기화로 수정한 버전 2를 게시했습니다.

공개 URL에서 익명 접속, 입장·총무 인증, 주요 API 6개, D1 저장 후 재조회, R2 이미지의 원본 bytes·앨범 등록·ZIP, JSON 백업 내려받기를 확인했습니다. 확인용 거래와 파일은 해당 ID로 정리했습니다. 전체 JSON 복원은 별도 로컬 가상 DB에서 검증했습니다.
## MCP 안내 페이지

하단의 [상황별 MCP 선택](https://github.com/DevDooly/TIL/blob/main/docs/AI/MCP_Selection_Guide.md)은 TIL의 `docs/AI/MCP_Selection_Guide.md`에서 관리합니다. Windows·Linux·Kubernetes와 백엔드·데이터·운영·Android 작업별 도구를 고르고 설치·연결 명령과 사용 예시를 볼 수 있습니다. 별 수는 문서에 적힌 관측 시점의 값입니다.

가이드 예제는 공식 저장소·문서와 대조한 연결 안내입니다. 이 링크 추가가 각 MCP 설치나 기존 VM·DB 연결 검증을 뜻하지는 않습니다. 주소를 바꾸면 TIL의 실제 공개 결과와 README 하단의 링크를 함께 확인합니다.

## 개인 Cloudflare 계정으로 이전 · 2026-11-24

현재 [공개 데모](https://moim-pocket.devdooly.workers.dev)는 사용자 소유 Cloudflare 계정의 Workers·D1·R2에서 실행합니다. 위 2026-11-23 기록의 Sites 주소는 최초 게시 이력입니다. 이전 주소와 기존 데이터는 삭제하지 않았습니다.

원본 공개 데모의 JSON 백업을 새 D1에 복원한 뒤 13개 테이블의 모든 행과 필드가 일치하는지 확인했습니다. 모임원 4명·거래 3건·게시글 2건·앨범 1개가 보존됐고, 이전할 사진 원본은 0개였습니다. 새 R2에는 임시 PNG를 업로드해 원본 bytes·앨범 등록·ZIP을 확인한 뒤 해당 앨범과 객체를 정리했습니다.

공개 HTTPS, 입장·총무 인증, 주요 API 7개를 확인했습니다. 최초 빌드는 클라이언트 링크 이동이 멈추는 문제가 있어 일반 링크로 수정했습니다. 최종 배포에서는 PC 1280px·모바일 390px에서 장부·일정·투표·갤러리·게시판·설정으로 실제 이동하고 로그인·총무 상태가 유지되는 것을 확인했습니다. 확인 범위는 가상 데이터의 공개 데모이며 장기 부하·요금·복구 훈련 검증은 포함하지 않습니다.

소스·실패 기록·단계별 명령은 로컬 개인 배포 폴더의 `docs/PERSONAL_CLOUDFLARE_EXECUTION.md`와 `MOIM-CLOUDFLARE-20261124.md`에 보관합니다. 세션 secret·원본 백업·개인 청구 정보는 공개 저장소에 넣지 않습니다. 첫 주소 생성 뒤 일시적인 TLS 준비 지연도 기록했으며, 실제 HTTPS 성공을 확인한 뒤 이 링크를 바꿨습니다.
