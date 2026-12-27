# YouTube Tech — 2026-12-27

## Google Cloud Tech

### Google Antigravity의 5가지 멀티 에이전트 모드와 선택 기준
https://www.youtube.com/watch?v=BB97hQ1RvMQ

- Muhammad Farooq이 4분 분량으로 Google Antigravity에서 작업 규모에 맞춰 가장 가벼운 멀티 에이전트 모드를 고르는 3가지 질문 기반 프레임워크를 소개합니다.
- 단일 집중 작업에는 배경 조회를 위임하는 Subagents를 쓰거나, 경합 조건이나 까다로운 알고리즘에 적대적 개선 워커를 투입하는 /boost를 사용합니다.
- 여러 조각으로 나뉘는 작업에는 반복 가능한 Python 제어 레시피용 Dynamic Workflows(/run-workflow)나 유휴 워커의 토큰 소모 없이 공유 메시지 보드로 API 핸들러와 테스트를 조율하는 /swarm을 선택합니다.
- 수 시간에서 수 일이 걸리는 다중 마일스톤 빌드에는 사전 범위 설계 문서를 확정하고 독립적인 비평가·도전자·감사자가 엣지 케이스와 실제 테스트 실행을 검증하는 /teamwork를 활용합니다.
- 멀티 에이전트 시스템을 프로덕션으로 확장할 때는 Gemini 플랫폼에서 서버리스 마이크로서비스용 Cloud Run 또는 고밀도 샌드박스 실행용 GKE의 Agent Substrate에 배포하는 방식을 다룹니다.

### 2026년 모바일 AI 코딩의 5가지 큰 변화 (iOS 및 Android)
https://www.youtube.com/watch?v=5wCuS-UCZ18

- Firebase AI Logic은 앱 바이너리에 API 키를 노출하거나 별도 프록시 백엔드를 유지하지 않고 Google 서버에 키를 둔 채 단일 SDK로 Android의 Gemini Nano, iOS의 Apple Foundation Models, Gemini 4 같은 클라우드 모델을 호출하게 통합했습니다.
- Marina Coelho와 Peter Friese는 이 통합으로 프라이버시·오프라인·무비용 작업은 로컬에서 처리하고 고난도 추론이나 대용량 파일 및 미디어 생성은 클라우드로 넘기는 하이브리드 AI가 가능해졌다고 설명합니다.
- 기본 코딩 에이전트는 Jetpack Compose 성능 함정이나 네이티브 UI 관용구를 놓치기 때문에 MCP, AGENTS.md, Google Antigravity 스웜, 집중된 Agent Skills로 맞춤화하는 변화를 다룹니다.
- 두 발표자는 Android용 주요 스킬로 Compose Performance, iOS to Android, Stitch, Firebase를, iOS용 주요 스킬로 Xcode skills, iPhone Duo, 커스텀 API, Firebase를 소개합니다.
- 설명란에서는 Firebase AI Logic, ML Kit GenAI API, Google Agent Skills, AGENTS.md 가이드, Android 및 Firebase Agent Skills의 공식 링크를 제공합니다.

### No AI Slop 선언문 심층 인터뷰 (편집자 Philip Kiely)
https://www.youtube.com/watch?v=ByHzex844NM

- Tilde Thurium이 AI Engineer Code 연사 만찬에서 Claude 초안으로 시작해 1,000명 이상의 개발자 서명을 모은 'The No AI Slop Manifesto'의 편집자 Philip Kiely와 인터뷰를 진행합니다.
- 인터뷰는 AI가 생성한 모든 결과물을 줄 단위로 동일하게 검수하는 방식은 확장성이 없으며, 시니어 엔지니어들이 과정이 아닌 결과 기반 리뷰로 전환하고 있는 이유를 설명합니다.
- Philip Kiely는 2025년 인간이 AI 버그를 찾던 코드 리뷰가 수십 년 된 OS 및 네트워킹 코드의 세부 보안 취약점을 모델이 찾아내는 형태로 뒤집혔다며 경직된 AI 정책이 몇 달 만에 시효를 잃는다고 말합니다.
- 코드를 직접 읽는 비중이 줄더라도 계획, 설계, 데이터셋, 평가, 에이전트 궤적 검토에는 가치가 남으며, 노트북에서 로컬로 실행하는 Gemma 4 같은 오픈 웨이트 모델이 심층적인 검사 가능성과 소유권을 열어준다고 설명합니다.
- 또한 개인의 안목, 큐레이션된 사례, 맹목적인 프롬프트 대행자를 지적하는 문화의 중요성을 짚고, 코딩 에이전트에 최신 웹 표준과 Baseline 브라우저 호환성 데이터를 내장해 구식 프론트엔드 산출물을 막아주는 무료 Modern Web Guidance 1.0 스킬 팩을 소개합니다.
