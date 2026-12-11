# Tech Feeds — 2026-12-11

## DeNA Engineering

### NetSuite의 OAuth 2.0으로 토큰 발급하기 ~TBA 폐지에 대비하여~
원문: https://engineering.dena.com/blog/2026/12/netsuite-oauth2/

- NetSuite는 API 인증에 사용되던 TBA(Token-Based Authentication)에 대해 2027.1 버전에서 신규 연동 생성을 중단하고 2028.2 버전에서 기존 연동 지원까지 종료(SuiteAnalytics Connect 제외)할 예정이며, DeNA 팀은 2026년 12월 기준 이용처 전체의 OAuth 2.0 전환을 완료했다.
- DeNA에서는 사내 시스템이 NetSuite API를 직접 호출할 때 발생하는 레이트 리밋을 피하기 위해, 쓰기 요청을 큐에 쌓아 정기 전송하는 nscast와 레코드를 자체 DB에 보관하는 nsmirror 두 자체 개발 시스템을 경유해 RESTlet을 호출한다.
- NetSuite의 OAuth 2.0에는 사용자가 브라우저에서 승인해 토큰을 받는 승인 코드 부여 플로우와 인증서로 JWT에 서명해 토큰을 받는 클라이언트 자격 증명(머신 간) 플로우가 있다.
- 승인 코드 부여 플로우는 리프레시 토큰 유효기간(초기값 168시간) 만료 시마다 사람이 다시 승인해야 하므로, 지속 가동되는 시스템 연동을 위해 사용자 개입이 불필요한 클라이언트 자격 증명 플로우를 선택했다.
- NetSuite 측에서는 기능 활성화(SuiteCloud에서 OAUTH 2.0과 클라이언트·서버 SuiteScript 활성화), 롤 권한 부여, 인테그레이션 생성, 인증서 등록 등 네 가지 설정을 진행해야 한다.

## LY Corporation Tech Blog (KO)

### 동료들의 AI 활용 문턱을 낮추는 사람들: LINE AI Evangelist를 만나다
원문: https://techblog.lycorp.co.jp/ko/line-ai-evangelists

- LINE Plus는 전사 기술 조직에서 20명의 개발자를 AI Evangelist로 선발해 근무 시간의 약 5~10%를 공식 배정하고, AI 활용 상담·사례 공유·워크숍 운영·도구 조사를 정식 업무로 인정한다.
- AI Evangelist는 생산성을 높이는 업무 방식을 만드는 실천가, Slack과 실시간 세션으로 팁을 나누는 공유자, 새로운 도구를 직접 시험하는 탐험가라는 세 가지 공통점을 가진다.
- 인터뷰에 참여한 황건구·이가영·강동훈은 AI Evangelist를 동료의 일을 대신하는 것이 아니라 AI에 맡길 부분을 깨닫고 심리적 장벽을 넘도록 돕는 역할로 설명하며, 핵심 역량으로 소통과 공감 능력 및 먼저 움직이는 태도를 꼽았다.
- 강동훈과 황건구는 AI가 지적에 무조건 사과하거나 사용자의 편향을 되돌려 주지 않도록 합리적 근거가 있으면 반박하거나 지시를 비판적으로 검토하라고 요구하는 프롬프트를 사용한다.
- 이가영은 요청에 모호한 부분이 있을 때 AI가 임의로 추측하지 말고 먼저 질문하도록 지시하는 프롬프트를 활용하며, 강동훈은 모르는 것이 생겼을 때 미루지 않게 되었다고 밝혔다.

## Tabelog Tech Blog

### AI가 만든 PR, 리뷰어는 무엇을 보고 머지하는가: 인지 비용을 낮추는 SAST 대응 설계
원문: https://tech-blog.tabelog.com/entry/advent-calendar-20261211

- Tabelog는 Rails 정적 분석 도구인 Brakeman을 SAST로 도입해 CI가 새 경고를 1건씩 Issue로 등록하도록 했으며, 다른 곳의 방어로 실제 공격이 성립하지 않는 과검지 지적도 향후 변경 시 방어가 풀리는 것을 막기 위해 원칙적으로 탐지되지 않는 코드로 수정하기로 했다.
- 수작업 공수를 줄이기 위해 모든 수정 PR은 AI 에이전트 Devin이 생성하고 최종 머지 판단은 해당 코드를 담당하는 팀의 엔지니어가 맡으며, 리뷰어의 인지 비용을 낮추기 위해 어느 PR에서나 같은 위치에 동일한 근거가 나열되는 PR 본문 형식을 도입했다.
- Devin은 세션마다 독립된 개발 환경을 제공해 재현 확인과 동작 확인을 병렬로 수행할 수 있어 선택되었고, Devin에게 전달하는 프롬프트는 로컬 환경의 Claude Code로 작성한다.
- 병렬 실행 시 충돌을 막기 위해 같은 파일의 지적은 하나의 태스크로 묶으며, 부모 세션 아래 분석·수정 전 Brakeman 재현·선행 테스트 작성·수정 및 공격계 테스트 통과 확인·동작 확인·PR 작성의 6단계를 각 자식 세션이 순차 담당한다.
- 초기 검증에서는 단일 세션에 전 공정 절차를 지시했을 때 AI가 긴 출력을 요약하면서 검증 결과가 누락되거나 CI 실패를 기존 master 문제로 치부하며 절차를 지키지 않는 문제가 나타났다.

## ZOZO TECH BLOG

### 기존 iOS 앱에서 AI 봇으로 무엇을 할 수 있는지 시험하다 — 툴 설계와 탭 조작 UX
원문: https://techblog.zozo.com/entry/ios-anthropic-bot

- ZOZO 글로벌 앱부 iOS 블록의 필자는 기존 iOS 앱에 AI 챗봇을 통합해 앱 내 조작, 화면 및 데이터 제시, 사용자 선호 학습을 검증하는 사내 PoC를 진행했다.
- iOS 26의 Foundation Models Framework는 iPhone 15 Pro 이상 기기 제한과 언어 설정 제약이 있고 당시 애플 외 LLM을 쓸 수 없어, 향후 웹 기반 채팅 UI의 iOS·Android 공유 가능성까지 고려해 TypeScript SDK를 선택했다.
- Anthropic의 네이티브 Swift SDK가 없어 이번 PoC에서는 SwiftUI로 UI를 구현하고 트랜스파일한 JavaScript 앱을 비표시 WebView 컨테이너 안에서 실행하는 방식을 채택했다.
- API 키 직접 내장 시 통신 감청으로 인한 키 유출 위험이 있어 본 구성은 검증 목적에 한정되며, 상용 환경에서는 자사 서버를 경유해 API를 호출하거나 단말 상태 조작을 위한 양방향 통신 경로가 필요하다고 설명했다.
- 임베디드 JavaScript 봇과 네이티브 Swift 코드 간 통신에서는 WKWebView의 evaluateJavaScript 함수를 이용해 JavaScript 측 함수를 호출하고 메시지를 전달한다.

## 字节跳动技术团队 (ByteDance Tech)

### EFS Agentic Workspace: AI Agent를 위한 고성능 파일 워크스페이스
원문: https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247525515&idx=3&sn=f3ca0b777459d24155c3a7b58a05e4f6

- AI Agent가 단순 질의응답을 넘어 작업을 수행하게 되면서 스토리지는 샌드박스 오프라인 상태의 파일 입출력, 표준 POSIX 시맨틱과 세션 간 상태 연속성, 규모 확장에 따른 신속한 마운트와 통합 관리를 요구받는다.
- 기존 파일 스토리지는 파일시스템 단위로 리전·네트워크·디렉터리 권한을 반복 구성해야 해 대규모 Agent 환경에서 운영 부담이 크며, 이를 해소하기 위해 디렉터리 공간 단위 PaaS 오케스트레이션 서비스인 EFS Workspace가 설계되었다.
- EFS Workspace는 리전 단위 자원 관리 컨테이너로서 다중 가용 영역에 사전 생성된 Filespace 풀을 유지하고, 비즈니스 템플릿에 맞춰 Filespace를 자동 할당해 사용자가 하위 파일시스템이나 가용 영역 분포를 의식하지 않게 한다.
- Agentic Workspace는 화산엔진 클라우드 샌드박스 및 AgentKit과 연동되며, 샌드박스의 FSX 클라이언트 마운트와 사용자·상위 시스템의 S3 API 접근을 병행하는 이중 경로로 사전 데이터 적재와 콜드 스타트 단축을 지원한다.
- 또한 샌드박스 해제 후에도 코드와 중간 산출물을 보존해 다른 샌드박스에서 작업을 이어갈 수 있으며, 파일 락으로 단일 Filespace에 만 개 수준 샌드박스 동시 마운트를 지원하고 디렉터리 격리를 통해 최대 100 PiB 용량, 조 단위 파일 수, 백만 급 IOPS를 제공한다.

### OpenViking 콘텐츠 이해 거대 모델, OmniDocBench SOTA 기록 경신
원문: https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247525515&idx=2&sn=db6f527a77589b1d82909f6658404297

- OpenViking Understanding API의 콘텐츠 이해 거대 모델 업그레이드는 결과물이 깔끔해 보여도 의미가 달라지는 어려운 수식 기호와 복잡한 표의 행·열 정렬 오류를 중점적으로 개선했다.
- 경계선이 없는 표의 빈 셀을 건너뛰어 헤더와 수치가 어긋나거나 연도-사건 표의 상단 행이 잘못 병합되는 사례에서 비교 모델들과 달리 Understanding API는 빈 열 위치와 10쌍의 대응 관계를 모두 복원했다.
- 수식 인식에서는 적분 기호 내부의 평균 가로선, 병렬 방정식 그룹 분리, 복합 위첨자 계층, 화살표 상하 주석 위치, 아래첨자 속 위첨자 등 기호 간 위치와 계층 관계를 원문 그대로 유지했다.
- 2026년 12월 10일 기준 공식 벤치마크에서 Understanding API는 OmniDocBench v1.6_full 98.58점(PaddleOCR-VL-1.8 대비 1.15점 우위)과 PureDocBench 80.45점(2위 대비 0.76점 우위)으로 모두 종합 SOTA를 달성했다.
- 벤치마크 재현 스크립트는 GitHub에 오픈소스로 공개되었으며, 업그레이드된 문서 파싱 기능은 Understanding API에서 첫 50개 문서까지 무료로 시험 사용할 수 있다.

### 하드웨어는 준비됐다, 초고화질은 어떻게 따라갈까? 화산엔진, PICO에 AI 화질 향상 엔진 제공
원문: https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247525515&idx=1&sn=f12cd7b5ef6ae532a07105f7cd182afb

- PICO Space Pro와 Seedance Space 기반의 180도 양안 입체 VR 영상에서는 넓은 시야각과 가까운 시청 거리 때문에 얼굴 흐림, 질감 부족, 시야 영역 간 부자연스러운 연결 문제가 일반 화면보다 두드러진다.
- 화산엔진 비디오 클라우드는 VR 영상에 전체 프레임 초고해상도를 직접 적용할 때 생기는 연산·VRAM 제약, 투영 왜곡, 좌우안 불일치 문제를 해결하기 위해 VR 전용 AI 화질 향상 솔루션을 선보였다.
- 이 솔루션은 VR 공간 표현을 분석한 뒤 모델 처리에 적합한 평면 뷰로 투영 변환해 4K급 콘텐츠를 8K급으로 향상시키고, 분할·중첩 융합과 시간적 일관성 제약을 적용해 몰입형 시야로 재매핑하며 정면 중앙 시야의 디테일을 우선 확보한다.
- 인물 얼굴, 머리카락, 의상, 암석, 수면, 건축물 경계 등 근거리 VR 시청 시 취약한 부분은 단순 샤프닝이 아닌 생성형 방식으로 자연스러운 질감과 경계 디테일을 보완해 과도한 샤프닝으로 인한 이질감을 줄인다.
- 화산엔진은 기존 대형 스크린 8K 초고해상도 기술을 VR과 파노라마·몰입형 공간 콘텐츠로 확장해 분할·향상·융합·품질 검사를 단일 프레임워크로 처리하는 재사용 가능한 엔지니어링 파이프라인을 구축했다.

## Google Official Blog

### 지능형 안경 출시: 프레임을 최대한 활용하는 10가지 방법
원문: https://blog.google/innovation-and-ai/technology/xr-ar/google-intelligent-eyewear-on-shelf/

- 구글은 젠틀몬스터(Gentle Monster)와 와비 파커(Warby Parker)의 온라인 및 오프라인 매장에서 지능형 안경 판매를 시작했다.
- 사용자는 'Hey, Gemini…'로 제미나이를 호출하고 내장 카메라로 보는 대상을 보여주며 냉장고 재료 기반 저녁 메뉴 추천, 식물 상태 확인, 설명서 없는 기기 설정 등의 도움을 받을 수 있다.
- 구글 번역이 적용되어 안경테 터치패드를 길게 누른 뒤 'start live translation'이라고 말하면 배경 소음을 걸러내고 화자의 자연스러운 어조에 맞춰 70개 이상의 언어를 귀로 실시간 번역해 준다.
- 메뉴판이나 지하철 노선도, 도로 표지판 같은 인쇄된 텍스트를 바라보며 제미나이에게 내용을 물어보면 즉시 번역을 확인할 수 있다.
- 오픈형(open-ear) 스피커를 통해 주변 소리를 놓치지 않으면서 오디오를 비공개로 유지할 수 있으며, 유튜브 뮤직·스포티파이·애플 뮤직 재생, 블루투스 미디어 스트리밍, 지메일 및 검색 등 사용자 지정 구글 앱과 과거 대화를 연결한 퍼스널 인텔리전스(Personal Intelligence) 맞춤형 답변을 지원한다.

### 미국 농가 지원을 위한 미국농업인연맹(AFBF)과의 협력
원문: https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/american-farm-bureau-federation-partnership/

- 구글은 미국농업인연맹(AFBF) 및 산하 주·카운티 지부와 4가지 이니셔티브를 중심으로 한 다년간의 파트너십을 발표했다.
- 구글은 2027 AFBF 농업 혁신 챌린지(Ag Innovation Challenge)의 주요 스폰서로 참여해 결선 진출 농촌 스타트업에 자금, 기술 엔지니어링 멘토링, 팀당 최대 20만 달러의 구글 클라우드 컴퓨팅 크레딧을 제공한다.
- AFBF 직원과 전국 회원 농가 가족에게 구글 AI 프로페셔널 수료증(Google AI Professional Certificate) 과정을 무료로 제공해 일상적인 농업 운영에 AI를 활용할 수 있도록 지원한다.
- 주 및 카운티 농업인연맹과의 협력을 확대해 구글의 지역 운영 및 기술에 대한 피드백을 수집하고 해결하기 위한 전담 내부 자원을 구축한다.
- 농가들은 구글 어스 엔진, WeatherNext 3, Vertex AI 기반 정밀 농업 플랫폼(Taranis, Agrow Analytics)을 이용할 수 있으며, Google.org가 지원한 CottonAce 앱은 살충제 사용량을 25% 줄이고 농가 수익을 20% 늘린 데 이어 옥수수·밀·쌀 등으로 모델을 확장하고 있다.

### 구글의 최신 사기 및 스캠 주의보
원문: https://blog.google/innovation-and-ai/technology/safety-security/fraud-scams-advisory-december-2026/

- 구글은 거짓 긴박감이나 권위 사칭 등 실제 사기 수법을 안전하게 체험하며 대처 능력을 기르는 게임 기반 프로그램 'Be Scam Ready'의 현지어 번역을 확대했다.
- 최신 스캠 주의보는 구글 분석가들이 식별한 5가지 진화형·계절성 사기 유형과 이에 대한 대응 조치를 안내한다.
- 최근 6개월간 나타난 기업 발신자 사칭(Business sender spoofing) 수법에서는 사기범들이 위조 서류로 메시징 앱에 가짜 기업 프로필을 만든 뒤 '은행 크레딧'이나 미납 통행료를 빌미로 악성 QR 코드가 포함된 긴급 문자를 보낸다.
- 사용자가 해당 링크를 누르거나 QR 코드를 스캔하면 키 입력을 기록하고 가짜 은행 팝업이나 인증 창을 띄워 로그인 정보를 실시간으로 탈취하는 숨겨진 소프트웨어가 몰래 설치될 수 있다.
- 구글은 2026년 6월 미국 연방 법 집행 기관 및 통신사들과 함께 피싱 조직 'Outsider'를 상대로 민사 소송을 제기해 수천 개의 사기 사이트를 폐쇄하고 관련 메시징 사기 노출을 40% 이상 줄였으며, 안드로이드·픽셀의 실시간 탐지 기능과 패스키(Passkeys) 사용을 통한 계정 보안을 권고했다.

### 실제 환경 오디오를 위한 정확하고 견고한 음성 전사 모델
원문: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/

- 구글은 새로운 명명 체계를 처음 적용한 제미나이 오디오 모델 'Gemini Transcribe Live 1'과 'Gemini Transcribe 1'을 발표했으며, 두 모델 모두 인식률 향상을 위해 최대 1,000개의 사용자 지정 용어 추가를 지원한다.
- Gemini Transcribe Live 1은 실시간 스트리밍 음성 에이전트, 8kHz 전화 통화, 잡음 속 짧은 응답 및 영숫자 인식에 맞춰 설계되었고, Gemini Transcribe 1은 최대 8시간 오디오의 배치 전사와 단어 수준 타임스탬프 및 15분 미만 녹음에서의 최대 8명 화자 구분을 제공한다.
- Voice Arena 벤치마크에서 Gemini Transcribe Live 1은 스트리밍 부문 단어 오류율(WER)과 개체명(entity) 정확도 모두 1위, 사전 녹음 오디오 부문 3위를 기록했다.
- Artificial Analysis 벤치마크에서 Gemini Transcribe Live 1은 스트리밍 WER 2.6%(전체 3위)를 달성했고, Gemini Transcribe 1은 비스트리밍 WER을 이전 모델(Gemini 3.5 Transcribe)의 2.6%에서 2.2%로 낮췄다.
- Gemini Transcribe Live 1은 88개 언어를 지원하며 12개 지역 SVQ 스트리밍 벤치마크와 Voice Arena의 7개 평가 억양 모두에서 선두를 기록했고, Gemini Transcribe 1은 93개 언어를 지원하며 두 모델 모두 FLEURS의 25개 주요 언어에서 일관되게 낮은 WER을 보였다.

### SynthID Detector 신규 업데이트 공개
원문: https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/

- SynthID Detector가 업로드된 이미지, 동영상, 오디오에서 C2PA 콘텐츠 자격 증명(Content Credentials)을 확인할 수 있게 되었다.
- C2PA 확인 기능은 비가시적 SynthID 워터마크 탐지와 함께 하나의 환경에서 제공된다.
- 탐지 대상 SynthID 워터마크에는 구글과 오픈AI, 엔비디아, 카카오, 애플을 비롯해 신규 파트너인 헤이젠(HeyGen)의 워터마크가 포함된다.
- 구글 클라우드는 이미지용 Verify AI API를 정식 출시(GA)했다.
- Verify AI API는 C2PA 콘텐츠 자격 증명과 폭넓은 AI 이미지 탐지 기능을 단일 API로 통합해 제공한다.

### 구글과 다양한 플랫폼으로 확대되는 UCP 결제 기능
원문: https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/

- 구글이 업계와 공동 개발한 오픈 표준 UCP(Universal Commerce Protocol)는 이미 제미나이 앱, AI 모드, 검색 내 일반 상품 목록에 적용되어 수십만 개 브랜드가 활용하고 있다.
- 이번 주부터 미국에서 모바일과 거실 TV 환경의 유튜브 광고 내 UCP 기반 결제가 정식 출시되어 Google Pay로 바로 구매할 수 있다.
- 유튜브 광고의 UCP 결제는 Google Ads와 Display & Video 360의 디맨드젠(Demand Gen) 및 실적 최대화(Performance Max) 캠페인에서 작동하며 Google Merchant Center 피드의 상품과 재고를 반영한다.
- BigCommerce, Salesforce, Stripe와의 신규 이커머스 플랫폼 연동이 적용되고(PayPal과 WooCommerce도 추후 지원 예정), Shopify는 미국, 캐나다, 호주의 모든 적격 판매자로 UCP 결제를 확대한다.
- 판매자는 UCP 환경에서도 공식 판매자(merchant of record)로서 직접적인 고객 관계를 유지하며, 장바구니 이동(Cart Transfer)과 신원 연결(Identity Linking) 기능도 지원된다.

### Playground, 전 세계 더 많은 국가와 언어로 서비스 확대
원문: https://blog.google/innovation-and-ai/technology/ai/playground-expansion/

- 지난 10월 미국에서 출시된 Playground는 코드를 작성하지 않고 아이디어 설명만으로 게임을 만들 수 있는 서비스다.
- Playground가 인도, 캐나다, 아르헨티나, 칠레, 스위스, 남아프리카공화국 등 30개국 이상으로 서비스 지역을 확대한다.
- 지원 언어는 40개 이상으로 제공된다.
- 사용자는 Explore에서 커뮤니티 게임을 플레이하거나 직접 만든 게임을 링크로 공유하고, 리더보드 순위 경쟁에 참여하며, 글로벌 커뮤니티에 게시할 수 있다.
- Playground는 브라우저 기반으로 동작하며 모바일과 데스크톱 모두에서 playground.google을 통해 이용과 제작이 가능하다.

### 미국의사협회(AMA), 의료진을 위한 구글 AI 교육 과정 도입
원문: https://blog.google/company-news/outreach-and-initiatives/grow-with-google/american-medical-association-ai-certificate/

- 미국 최대 의사 단체인 미국의사협회(AMA)가 회원들에게 'Google AI for Healthcare Professionals Certificate' 과정을 무료로 제공하기 시작했다.
- 구글 소속 의사들이 개발해 지난 10월 출시된 이 자율 학습 과정은 5시간 이내에 이수할 수 있도록 설계되었다.
- 교육 과정에는 책임감 있는 AI 활용법, 복잡한 의학 개념을 쉬운 환자 안내문으로 작성하는 방법, 최신 연구 요약, 근무 일정 편성 및 부서 프로토콜 검토 같은 비임상 행정 업무 효율화 기법이 포함된다.
- 자격을 갖춘 참가자는 최대 5.0 평생의학교육(CME) 학점을 취득할 수 있다.
- NYU 그로스만 의과대학, 앨라배마 대학교 버밍엄(University of Alabama at Birmingham), 투로 대학교(Touro University)도 교수진과 전공의, 의대생에게 이 과정을 제공하고 있다.

### Search Live, 음성 대화에 새로운 시각적 응답 기능 추가
원문: https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/

- Search Live는 새로운 Gemini 4 Live 모델을 활용해 음성 대화를 보완하는 한눈에 보기 쉬운 시각적 응답을 화면에 제공한다.
- 안드로이드와 iOS용 Google 앱에서 Live 아이콘을 탭하고 비디오를 활성화한 뒤 질문하면 기능을 이용할 수 있다.
- 대화하는 동안 핵심 세부 정보와 더 자세히 살펴볼 수 있는 웹 링크가 화면에 실시간으로 표시된다.
- 화면에 나타나는 텍스트와 시각 자료는 질문에 맞춰 구성되어 단계별 안내, 비교 정보, 지역 매장 목록 등을 대화를 끊지 않고 빠르게 참고할 수 있다.
- 이 업데이트는 전 세계에 출시되어 바로 사용할 수 있다.

### 12월 Demand Gen Drop으로 2027년 신규 수요 창출하기
원문: https://blog.google/products/ads-commerce/demand-gen-drop-december-2026/

- Gemini Omni 기반의 이미지 및 동영상 향상 기능을 활성화하면 유튜브와 구글 디스플레이 채널 전반에 맞춰 에셋을 다양한 형식과 화면 비율로 확장할 수 있다.
- 채널 성과 보고서를 통해 각 Demand Gen 노출 영역의 목표 기여도를 확인하고, 채널 우선순위 지정으로 CPA 또는 ROAS 목표 범위 내에서 성과가 높은 채널에 지출을 유도할 수 있다.
- 유튜브에서 Shoppable CTV와 Commerce Media Suite 내 Demand Gen을 활용해 탐색에서 구매로 이어지는 경로를 단축하는 쇼핑 가능한 광고를 집행할 수 있다.
- Google 태그 게이트웨이와 Data Manager로 데이터 강도를 높이고, 조회 후 전환 최적화 및 캠페인 유형 어트리뷰션을 통해 증분 가치를 입증할 수 있다.
- 2026년 한 해 동안 Demand Gen은 유튜브 등 구글의 시각적 채널에서 고객 확보를 지원했으며, 2027년 캠페인을 위해 The YouTube Performance Four 채택과 Demand Gen Drops Hub 확인이 안내되었다.

### Gemini의 새로운 연결 앱으로 더 많은 할 일 위임하기
원문: https://blog.google/innovation-and-ai/products/gemini-app/connected-apps/

- Gemini에는 현재까지 70개 이상의 연결 앱이 출시되어 여러 앱을 오가지 않고 한곳에서 일상적인 할 일을 위임할 수 있다.
- 생산성 및 업무 분야에서는 any.do로 캘린더와 할 일 목록을 관리하고 ReadAI로 회의 요약을 받을 수 있다.
- 비즈니스·창의성 및 홈 분야에서는 GoDaddy로 도메인 사용 가능 여부를 확인하고, Hublocal로 매장 인사이트를 보며, Realtor.com으로 주택을 검색할 수 있다.
- 건강 및 웰니스 분야에서는 Calm과 Cost Plus Drugs로 휴식 지원 및 약가·지역 약국 비교가 가능하며, 향후 Gemini 앱과 Search에서 Apple Health 등 건강 앱을 연결해 피트니스 인사이트를 제공하는 기능도 추가될 예정이다.
- 연결된 앱은 Gemini 설정에서 연동하거나 채팅 중 @ 멘션을 입력하거나 프롬프트에 앱 이름을 적어 사용할 수 있다.

### Chrome의 Gemini 스킬 3가지 업데이트로 더 많은 작업 처리하기
원문: https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/

- Chrome 내 Gemini의 스킬 기능은 출시 이후 수백만 개가 생성되었으며, 이번 업데이트를 통해 참조 파일 추가, 대화형 제작, 자동 적용의 세 가지 기능이 제공된다.
- 스킬 지침과 함께 스타일 가이드나 식단 제한 사항 같은 참조 파일을 추가하면 긴 프롬프트 없이도 초안 검토, 열린 탭 요약, 예산 기준 제품 비교 등에 맥락을 활용할 수 있다.
- Chrome 내 Gemini와 대화하며 원하는 기능을 설명하면 확인 질문을 거쳐 스킬을 만들어 주며, 기존 라이브러리 스킬을 수정하거나 오픈 SKILL.md 형식으로 가져오고 다운로드할 수 있다.
- 모든 스킬은 저장 전 프롬프트 인젝션 같은 악성 동작과 악성 링크·도메인·피싱 사이트 포함 여부를 확인하기 위해 VirusTotal 검사를 거친다.
- Gemini는 사용자가 보고 있는 페이지와 작업 내용에 맞는 저장된 스킬을 자동으로 적용할 수 있으며, 사용자는 스킬별 자동 사용 설정을 전환하거나 / 또는 +를 통해 직접 실행할 수 있다.

### Fitbit Air, 12가지 신규 운동 및 수영 심박수 측정 등 업데이트 추가
원문: https://blog.google/products-and-platforms/devices/fitbit/fitbit-air-december-updates/

- Google Fitbit Air의 최신 소프트웨어 업데이트가 배포되었다.
- 이번 업데이트를 통해 수영 운동 중 심박수를 측정하는 기능이 추가되었다.
- 농구, 복싱, 산악자전거, 피클볼, 축구 등 12가지 새로운 스포츠 종목을 기록할 수 있다.
- 운동 시 칼로리 소모량 추정 정확도와 걸음 수 추적의 일관성이 향상되었다.
- Google Health 앱에서의 데이터 동기화가 이전보다 안정적으로 개선되었다.

### Dispatch, REPLACED, OKU 등 인디 게임, Googlebook 및 여러 기기용으로 출시
원문: https://blog.google/products-and-platforms/platforms/google-play/googlebook-indie-games/

- 수상 경력을 보유한 게임 Dispatch와 REPLACED가 Google Play에 출시되어 체험 및 구매가 가능하다.
- Chosen by Odin, OKU, Super Battle Golf, over the hill, Wanderburg, Long Gone, Fabledom, Low Budget Repairs, Airframe Ultra 등 2027년 출시 예정작의 사전 등록이 시작되었다.
- 각 타이틀은 새로운 Googlebook을 비롯해 Android 모바일, 태블릿, Windows PC 환경에 최적화된다.
- 클라우드 저장 기능을 통해 Googlebook과 다른 기기 간에 진행 상황을 유지하며 이어서 플레이할 수 있다.
- 한 번의 구매로 여러 화면에서 게임을 이용하는 Buy Once, Play Anywhere 정책이 적용되며 구매 시 게임 아이템, 향후 구매, 실물 상품에 활용 가능한 Play Points가 적립된다.

## Google DeepMind

### 실제 환경 오디오를 위한 정확하고 견고한 음성 전사 모델 공개
원문: https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/

- Google DeepMind는 새로운 명명 체계를 도입한 첫 Gemini Audio 모델인 Gemini Transcribe Live 1과 Gemini Transcribe 1을 발표했으며, 두 모델 모두 인식률 향상을 위해 최대 1,000개의 사용자 지정 용어를 추가할 수 있다.
- Gemini Transcribe Live 1은 88개 언어를 지원하고 실시간 스트리밍 음성 에이전트 및 8kHz 전화 통화에 맞춰 설계되었으며, 잡음이 섞인 짧은 발화와 영숫자 인식 성능을 강화했다.
- Gemini Transcribe 1은 93개 언어를 지원하고 최대 8시간 분량의 오디오 일괄 전사를 처리하며, 단어 수준 타임스탬프와 15분 미만 녹음에서의 최대 8명 화자 인식을 제공한다.
- Gemini Transcribe Live 1은 Voice Arena 스트리밍 부문에서 단어 오류율(WER)과 개체 정확도 1위(평가된 7개 억양 모두 최고 성능) 및 사전 녹음 오디오 3위를 기록했고, 12개 로케일 대상 SVQ 스트리밍 벤치마크에서도 경쟁 모델과 기존 Gemini 3.5 Transcribe Live를 앞섰다.
- Artificial Analysis 벤치마크에서 Gemini Transcribe Live 1은 스트리밍 WER 2.6%(전체 3위)를 기록했고, Gemini Transcribe 1은 비스트리밍 WER 2.2%를 달성해 이전 모델의 2.6% 대비 오류율을 낮췄다.

## OpenAI

### 인권 옹호자들을 기리며
원문: https://openai.com/index/honoring-human-rights-defenders

- OpenAI는 인권이 자사 사명의 토대임을 밝히며 세계 인권의 날을 맞아 인권 옹호자들의 활동을 기렸다.
- 인권 옹호자는 지역사회 조직가, 변호사, 언론인, 연구자 등을 포함하며 침해 사례 기록과 지역사회 지원 등을 통해 정부와 기업이 인권을 보호하고 존중하도록 평화롭게 활동하는 사람들이다.
- 저스티시아 랩의 로드리고 카마레나 팀은 뉴욕 법률지원그룹과 협력해 이민자 노동자들이 자국어로 임금 체불을 이해하고 법률 도움을 찾도록 돕는 레클라모 AI를 개발했다.
- OpenAI는 시민사회와의 기존 협력에 더해 인권 옹호자들과 직접 대화하며 AI 역량 확대가 업무에 미치는 영향과 위험 요소 및 필요한 지원을 파악하고 있다.
- AI는 원격 자료 검토, 다국어 번역, 패턴 탐색, 증거 정리를 지원해 인권 옹호자가 신뢰 구축과 증거 평가에 더 집중할 수 있게 하며, 출처·증인·동료·본인과 가족의 신원을 보호하기 위한 안전장치와 그 한계도 중요한 고려 사항이다.

### 샌프란시스코에 대한 투자
원문: https://openai.com/index/investing-in-san-francisco-housing

- OpenAI는 샌프란시스코 내 주택 건설 확대를 지원하기 위해 주택가속기금(HAF)이 시의 지원을 받아 주도하는 SF 하우징 카탈리스트 펀드 이니셔티브에 최대 1억 달러 규모의 대출을 약정했다.
- 이 자금은 인허가를 받았으나 높은 건설비와 자금 조달 비용 때문에 착공이 지연된 저렴한 주택, 혼합 소득 주택, 시장가 주택 프로젝트에 저비용 금융을 제공해 착공을 돕는 것을 목표로 한다.
- 기금의 첫 예정 투자는 머시 하우징 캘리포니아가 트레저 아일랜드에 노인을 위한 저렴한 주택을 짓는 사업에 3,000만 달러를 지원하는 것이며, 남동부·서부·센트럴 마켓 코리도 인근 등 주택이 필요한 샌프란시스코 전역의 사업들이 포함된다.
- 이번 최대 1억 달러 약정은 2026년 11월 유권자들이 통과시킨 샌프란시스코 프로포지션 C와 캘리포니아 프로포지션 1에 대한 OpenAI의 기존 주택 이니셔티브 지지에 이어 이뤄졌다.
- OpenAI는 신규 자금 약정과 함께 시 기관 및 지역 파트너들과 협력해 소상공인 대상 AI 교육·자원 제공, 노인 대상 AI 교육, 지역 기관 및 교육자들과의 파트너십으로 지역 사업체와 주민들의 디지털 역량 강화를 지원하고 있다.
