# YouTube Tech — 2026-12-08

## SAP

### Aeropuertos Argentina의 SAP 기반 AI 활용 공항 안전 개선 사례
https://www.youtube.com/watch?v=vw5fqJoD0h4

- 아르헨티나 항공 교통량의 90%에 해당하는 35개 공항을 운영하며 연간 4,300만 명의 승객을 처리하는 Aeropuertos Argentina는 겨울철마다 8개 공항에서 눈과 얼음으로 140만 명의 승객이 영향을 받는 운영 과제를 안고 있었다.
- 기존에는 파편화된 시스템과 수작업 스프레드시트로 인해 변화하는 기상 조건을 사전에 예측하고 현장 대응을 조율하는 데 어려움이 있었다.
- 이를 해결하기 위해 SAP 기술 기반의 AI 에이전트인 S.N.O.W. Agent(Smart Network for Operative Winter)를 개발해 기상 예보, 활주로 상태, 자원 가용성 및 운영 데이터를 연결했다.
- 해당 에이전트는 안전이 중요한 운영에 대한 사람의 통제를 유지하면서도 팀이 장애를 예측하고 겨울철 조치를 조율하며 더 신속하게 의사결정을 내리도록 돕는다.
- 초기 개념 검증(PoC)은 2주, 1단계 프로젝트 구축은 2개월 만에 완료되었으며 회사는 직접 운영 비용 16% 절감과 행정 업무 90% 감소를 추정하고 있다.

## NVIDIA Developer

### NVIDIA Nemotron 기반 후학습 모델 Comet 60B로 온프레미스 AI 구축하기
https://www.youtube.com/watch?v=jiMTU8y0sJ8

- Multiverse Computing은 NVIDIA Nemotron 3.5 Super VL을 기반으로 파라미터 수를 124.5B에서 61.1B로 줄인 Comet 60B 모델을 구축했다.
- Comet 60B는 파라미터 축소에도 텍스트, 이미지, 영상 이해 영역에서 기존과 유사한 수준의 정확도를 유지한다.
- 이 라이브스트림에서는 CompactifAI가 모델을 프로파일링하고 압축하며 복구(heal)하는 과정을 다룬다.
- 에이전트형(agentic), 멀티모달, 온프레미스 활용 사례에서의 적용 적합성을 살펴보고 Comet 60B 라이브 데모를 진행한다.
- Comet 60B는 BF16, FP8, NVFP4 형식으로 Hugging Face에 공개되어 있다.

## Google Cloud Tech

### 한눈에 보는 Agent Substrate
https://www.youtube.com/watch?v=u8e19aDgm_c

- 기존 쿠버네티스에서는 일반 컨테이너 실행 시 호스트 커널 공유 위험이 있고, 세션별 상시 샌드박스 Pod를 두면 에이전트가 LLM과 사용자를 기다리며 95% 유휴 상태인 동안에도 컴퓨팅 비용이 소모되는 문제가 있습니다.
- GKE 기반 Agent Substrate는 gVisor 사용자 공간 격리, 1초 미만의 Cloud Storage 메모리 및 파일시스템 스냅샷, 고속 Actor 컨트롤 플레인, 시크릿 없는 Workload Identity 토큰 주입으로 상태 유지 AI 에이전트를 Pod에서 분리합니다.
- 핵심 프리미티브로 Actor, ActorTemplate, WorkerPool을 사용하며, 컨트롤 플레인 아키텍처는 ateapi, atenet, atelet, egress로 구성됩니다.
- gVisor와 Cloud Storage를 통해 실행 중인 RAM 상태를 밀리초 단위로 동결 및 복원하는 과정을 터미널 시연과 함께 다룹니다.
- 라이브 GKE 데모에서는 Gemini Platform Memory Bank를 사용하는 Google ADK 리서치 에이전트와 Google Antigravity CLI 코딩 에이전트가 상태나 자격 증명 유출 없이 하나의 웜 gVisor Pod를 시분할 공유합니다.

## OpenAI

### FurtherAI가 GPT-6로 보험용 AI 에이전트를 구축하는 방법
https://www.youtube.com/watch?v=rS0mS78XcGY

- FurtherAI는 GPT-6와 OpenAI Agents SDK를 사용해 보험 업무용 AI 에이전트를 개발한다.
- 이 에이전트는 보험사가 기존에 사용하던 소프트웨어 내부에서 작동하며 고객의 주소 변경 전화 접수부터 보험 증권 업데이트까지 전 과정을 처리할 수 있다.
- 공동 창업자 Aman Gour와 Sashank Gondala는 도움을 줄 수 있는 지점을 파악하기 위해 도넛 상자를 들고 베이 지역을 돌아다니며 현장을 조사했다.
- 두 창업자는 현장 조사를 통해 숙련된 전문가들이 수작업으로 복사 및 붙여넣기 업무에 시간을 소비하고 있다는 사실을 발견했다.
- 이번 스타트업 스포트라이트 영상에서는 에이전트가 더 긴 워크플로를 완료할 수 있게 되면서 달라진 점과 보험 업계에서 '라스트 마일'이 중요한 이유를 다룬다.

## Unreal Engine

### UEFN 상점 및 패스 템플릿으로 섬 내 거래 빠르게 시작하기 | 포트나이트 제작
https://www.youtube.com/watch?v=VxwBpkGdm_Q

- Derek Diaz, Sibo Zhao 및 특별 게스트 Bill Clifford가 출연해 섬 내 거래(In-Island Transactions)와 UEFN 44.00에서 Fab을 통해 무료로 제공되는 신규 Shop 및 Pass 템플릿을 소개한다.
- 영상에서는 Verse 장치와 UMG 위젯으로 구성된 상점과 패스를 설정하는 방법을 시연한다.
- 테마나 UEFN MCP 서버를 사용해 상점과 패스의 스타일을 변경하고, 직접 만든 아이템과 권한(entitlements)을 추가하는 과정을 보여준다.
- 상품 오퍼(offers)를 배치하는 모범 사례를 공유한다.
- Monetization Benchmarks를 활용해 상품 오퍼의 성과를 확인하는 방법도 설명한다.

## kakao tech

### 시퀀스 다이어그램을 A4로 뽑아 이어 붙인 이유 | 카카오뱅크 결제 시스템 전환 이야기와 결제 코어 엔지니어의 소소한 AI 실험들 | AI-DLC
https://www.youtube.com/watch?v=bd3mnXaIBS0

- 카카오뱅크가 기존 레거시의 정합성을 유지하면서 국내 최초로 Java와 SpringBoot 기반의 카드 결제 코어 시스템 전환을 완료한 과정을 소개한다.
- 대규모 결제 시스템 전환 과정에서 겪은 기술적 고민과 결제 코어 엔지니어들의 작업 일상을 다룬다.
- 반복 작업에 대한 불편에서 출발해 내부 생산성 도구를 구축한 사례와 결제 코어 엔지니어의 AI 실험 및 AI-DLC 관련 내용을 공유한다.
- 발표자인 카카오뱅크 강승현은 레거시 결제 시스템의 MSA 전환과 안정적인 거래 처리를 이끌었으며 최근에는 개발자 경험 향상과 AI 기술의 조직 정착에 집중하고 있다.
- 해당 영상은 if(kakao)26 행사 세션(day2, sessionId=105)으로 분류되어 있으며 발표 자료 링크가 함께 제공된다.

## Cole Medin

### 기존 Claude Code 설정을 넘어선 Claude (지금 수정하는 방법)
https://www.youtube.com/watch?v=-K91f75tYjU

- 새 모델이 출시될 때마다 기존 Claude Code 설정의 일부가 불필요한 요소가 되거나 오히려 에이전트 성능을 저하시킬 수 있다는 점을 다룬다.
- Anthropic이 Claude Code 체인지로그(`/claude-api harness-audit`)에 추가한 하네스 감사(harness audit) 기능의 중요성과 작동 방식을 설명한다.
- 모델마다 서로 다른 하네스가 필요하므로 AI 레이어의 불필요한 구성을 제거(ablate)해 검증하는 과정을 다루며, 감사 결과를 테스트하기 위한 `ablate-ai-layer` 스킬을 제공한다.
- 실제 AI 레이어에 하네스 감사를 적용해 무엇이 발견되고 유지되었는지 보여주며, 진행자가 기능에 대해 반론을 제기하는 부분도 포함한다.
- 영상 챕터에는 Sonar의 Remediation Agent(5만 줄 이하 비공개 프로젝트 무료인 SonarQube Cloud) 스폰서 소개와 Dynamous의 AI Software Factory 부트캠프 링크가 포함된다.

## Google Cloud Tech

### AI와 Cloud Run으로 포트폴리오 웹사이트 출시하기
https://www.youtube.com/watch?v=AUnbIvSbfQ4

- Google Cloud Tech가 AI와 Cloud Run을 활용해 포트폴리오 웹사이트를 출시하는 워크스루 영상입니다.
- Google AI Studio Build Mode와 Cloud Run을 사용해 실시간 포트폴리오 웹사이트를 구축하고 배포하는 내용을 다룹니다.
- 실습을 진행할 수 있는 코드랩 링크(https://g.dev/community/launch-your-portfolio-website)를 설명란에서 제공합니다.
- 이 워크스루 영상은 AI 영상 실험의 일환으로 생성되었습니다.
- 제작진은 이 빠른 형식의 영상이 효과적인지 댓글을 통해 피드백을 요청하고 있습니다.
