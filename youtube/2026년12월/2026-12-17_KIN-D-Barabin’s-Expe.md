# YouTube Tech — 2026-12-17

## Unity Korea

### KIN:D Barabin’s Expedition: 5년간 2D를 기반으로 개발하던 게임에 3D 고저차 기능을 넣은 이유와 방법 등
https://www.youtube.com/watch?v=wfEvx403K-Y

- 지난 11월 G-STAR 2026 Unity World의 Indie Relay Talk에서 안티앨리어싱 김석호 이사가 진행한 세션 영상이다.
- 〈KIN:D 바라빈 탐험단〉은 2001년 한국을 배경으로 소년과 강낭콩 탐험가 바라빈의 모험을 레트로 픽셀 아트 스타일로 담은 퍼즐 어드벤처 게임이다.
- 5년간 2D 기반으로 개발해 온 게임에 3D 고저차 기능을 추가하게 된 배경과 구현 방법을 설명한다.
- Order in Layer와 Transparency Sort Axis 방식에서 발생한 계단 버그 및 지형 투과 문제를 거쳐 스프라이트 3D화, 타일맵 높이 통일, ZWrite On 적용으로 2D/3D 조화와 깊이 정렬을 구현한 과정을 다룬다.
- 픽셀 아트에 맞춘 라이팅과 Pixel Perfect Camera 구현 내용도 함께 소개한다.

## Google DeepMind

### Gemini 4와 Lean으로 3차원 수동형 양자 메모리 증명하기
https://www.youtube.com/watch?v=gDcIGyv1BKI

- 양자 컴퓨터는 매우 민감해서 시간의 99.9%를 오류 수정에 사용한다.
- 기존 하드 드라이브가 고전 비트를 저장하는 수준으로 취약한 큐비트를 안정적으로 저장하는 수동형 양자 메모리는 분야 초기부터의 목표였다.
- 스탠퍼드 대학교 물리학자이자 구글 딥마인드 방문 연구원인 패트릭 헤이든 교수는 구글 안티그래비티에서 제미나이 모델을 사용해 6주 만에 연구의 마지막 퍼즐을 완성했다.
- 헤이든 교수는 학계의 최근 성과를 바탕으로 섭동 안정성을 확립했다.
- Gemini 4와 Lean을 활용해 3차원 수동형 양자 메모리가 수학적으로 가능함을 형식 검증했다.

### 오디오로 트랙 만들기 및 가사 편집 | Lyria 4 활용법 (1화)
https://www.youtube.com/watch?v=kqsnjxIbCTg

- 크리에이티브 테크놀로지스트 Arlander와 리서치 엔지니어 Andrea가 Lyria 4의 오디오 레퍼런스와 국소 제어 기능을 활용해 트랙 제작을 시작하는 방법을 시연한다.
- 피아노와 보컬이 포함된 베일리 펑크 스케치와 오디오 레퍼런스를 출발점으로 삼아 작업 과정을 보여준다.
- 기존 멜로디와 주변 트랙을 유지하면서 특정 가사를 조정하고 보컬 구절을 번역하는 기능을 설명한다.
- Lyria는 저작권 및 암송 보호 장치와 투명성을 위한 SynthID 워터마킹을 적용하고 음악 커뮤니티와의 협업을 바탕으로 개발되었다.
- 사용자는 flowmusic.google에서 직접 사용해 보거나 aistudio.google.com에서 개발을 시작할 수 있다.

## Cole Medin

### AI 코딩에 하나의 LLM만 쓰는 방식을 멈춰야 하는 이유
https://www.youtube.com/watch?v=iUk8zzzqHkU

- 영상 진행자의 테스트에서 대형 프런티어 모델로 계획과 검토를 맡기고 GLM 같은 오픈 모델로 코드를 작성하면 결과는 거의 같으면서 비용이 약 4배 저렴했습니다.
- Sonar가 출시한 무료 코딩 에이전트 Tirion은 여러 모델을 쉽게 조합해 사용할 수 있는 기능을 제공합니다.
- Tirion에서는 API 키, 로컬 모델, Codex 또는 GitHub Copilot 구독 방식으로 31개 제공업체의 모델을 연결해 한 세션에서 함께 사용할 수 있습니다.
- 한 세션 안에서 GPT로 계획을 세우고 GLM으로 코드를 작성하며 Opus로 검토하는 식으로 작업별 모델을 다르게 지정할 수 있습니다.
- Sonar Vortex로 SonarQube를 연동하면 에이전트 루프 내부에서 검사가 실행되어 저렴한 모델이 주요 작업을 처리해도 작성된 코드를 신뢰할 수 있습니다.

## Google DeepMind

### 스템 편집 및 트랙 확장 | Lyria 4 활용법 (Ep. 2)
https://www.youtube.com/watch?v=a22ukUDFHgY

- Google DeepMind의 Lyria 4에서 믹스를 해치지 않고 스템을 편집하며 편곡을 확장하고 오디오를 인페인팅하는 방법을 다루는 시리즈 두 번째 에피소드입니다.
- 크리에이티브 테크놀로지스트 Arlander와 리서치 엔지니어 Andrea가 특정 스템 요소를 분리해 개별 곡 레이어만 정밀하게 수정하면서 나머지 프로덕션을 유지하는 과정을 시연합니다.
- Lyria 4는 저작권 및 리사이테이션(recitation) 방지 안전장치와 투명성을 위한 SynthID 워터마킹을 적용해 개발되었습니다.
- 사용자는 flowmusic.google에서 직접 기능을 체험하거나 Google AI Studio에서 이를 활용해 개발을 시작할 수 있습니다.
- 자세한 내용은 Google DeepMind 블로그의 Lyria 4 소개 페이지에서 확인할 수 있습니다.

## Claude

### Messages API를 Python에서 Rust로 마이그레이션하기
https://www.youtube.com/watch?v=fTWF6Z_CdyA

- 모든 Claude Messages API 요청을 처리하는 서비스를 Python에서 Rust로 마이그레이션한 과정을 Claude Platform 엔지니어 Arvin Aminpour와 Bharat Mediratta가 설명하는 영상입니다.
- 영상 초반에는 Messages API 재작성이 필요해진 배경과 기존 Python 기반 구현의 장단점을 다룹니다.
- 마이그레이션 착수 이후 프로젝트 범위와 Claude의 역할에 대한 내부 논의 및 과거 마이그레이션 사례와의 비교를 공유합니다.
- 대규모 Rust 재작성 과정에서 Claude를 유도하고 필요한 도구와 목표를 부여해 작업을 진행한 방식을 설명합니다.
- 향후 추가 개선을 위한 힐 클라이밍(hill-climbing) 접근 방식과 함께 전체 내용을 담은 Anthropic 연구 게시글 링크를 안내합니다.

## Google for Developers

### Gemini Live Duplex 1 소개
https://www.youtube.com/watch?v=fUG4HaMqnek

- 보고 듣고 말하는 기능을 한 번에 처리하는 Gemini Live Duplex 1의 실시간 상호작용 시연을 담은 영상입니다.
- 전문 용어가 과도하게 나올 때 등 필요한 순간에 모델이 능동적으로 대화에 끼어드는 기능(0:15)을 보여줍니다.
- 빠르게 오가는 핫도그 논쟁 속에서 실시간으로 즉각적인 주고받기 응답을 이어가는 모습(0:34)을 시연합니다.
- 화이트보드 낙서 맞히기나 의상에 대한 의견 제시처럼 실시간 시각 정보를 보고 반응하는 기능(0:51)을 다룹니다.
- 여러 사람이 동시에 말하거나 사용자가 반응하는 중에도 대화를 끊김 없이 이어가는 기능(1:11)과 Google AI Studio 체험 링크를 제공합니다.

## NVIDIA Developer

### NVIDIA Jetson에서 오픈 모델로 피지컬 AI 애플리케이션 구축하기 | Jetson Holiday Stream
https://www.youtube.com/watch?v=2AssDCQ_128

- NVIDIA Jetson에서 오픈 모델을 활용해 피지컬 AI 애플리케이션을 구축하는 방법을 다루는 라이브스트림 영상이다.
- 커뮤니티 개발자들이 출연해 직접 제작한 프로젝트들을 시연한다.
- 시연 과정에서 모델 선택과 애플리케이션 아키텍처 구성을 설명한다.
- Jetson 환경 배포 과정과 구현 중 해결한 기술적 과제들을 공유한다.
- 자체 빌드에 적용할 수 있는 교훈을 다루며 출연 개발자들에게 질문할 수 있는 구성으로 진행된다.

## Cole Medin

### AI로 코딩을 100배 빠르게 할 수 있는데, 왜 출시는 100배 빠르지 않을까?
https://www.youtube.com/watch?v=PZLC3WKuvK8

- AI 코딩 에이전트로 개발 속도가 빨라져도 기능을 계속 추가하다 보면 출시에서 멀어지는 '슬롭 머신(slop machine)' 문제를 다룬다.
- 자신이 유일한 사용자일 때조차 가장 먼저 해결할 단 하나의 문제를 고르고 에이전트의 프로덕트 매니저 역할을 맡는 접근법을 설명한다.
- 인보이스 앱 예시와 GitHub에 공개한 one-problem-prd 스킬을 통해 PRD 최상단에 프로덕션 성공 측정 기준을 명시하는 방법을 소개한다.
- 출시 전 성공 지표를 정하는 방법과 함께 랜딩 페이지 속도 개선으로 매출이 8% 증가한 Vodafone의 A/B 테스트 사례를 다룬다.
- 해결책이 작동하지 않을 때의 대응과 소프트웨어 팩토리 기반의 오픈소스 프로젝트 Archon 관련 자료를 함께 안내한다.
