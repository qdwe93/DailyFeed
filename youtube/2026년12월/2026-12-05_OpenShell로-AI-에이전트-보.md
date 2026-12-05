# YouTube Tech — 2026-12-05

## NVIDIA Developer

### OpenShell로 AI 에이전트 보안을 구현하는 방법 | Nemotron Labs
https://www.youtube.com/watch?v=XzRPsWW4ROQ

- 장시간 자율 실행되는 AI 에이전트를 외부에서 통제하고 관찰하기 위한 풀스택 설계인 NVIDIA OpenShell 참조 아키텍처를 다루는 라이브스트림이다.
- 이 아키텍처는 OpenShell 보안 런타임, NVIDIA Vera CPU, BlueField-4 DPU 기반 NVIDIA Sentry, NVIDIA Vera Rubin GPU를 포함하며 라이브로 동작을 시연한다.
- OpenShell Gateway, Supervisor, Sandbox, Policy Prover가 모든 에이전트 작업에 신원, 정책, 감사를 적용하는 방식을 설명한다.
- 보안 제어를 에이전트 하네스 아래의 런타임 계층에 두어야 하는 이유와 Vera 및 BlueField-4 Sentry의 연속 실리콘 수준 모니터링 연동 방식을 다룬다.
- GitHub에서 OpenShell을 시작하는 방법을 안내하며, OpenShell을 개발한 엔지니어들이 런타임 설계, 정책, 배포 관련 질문에 실시간으로 답변한다.

## Unity Korea

### 게임 개발 Quick Tips ⚡ 스크린 스페이스 리플렉션(SSR)
https://www.youtube.com/watch?v=8u-ydhYYOb0

- Unity Korea의 게임 개발 Quick Tips 시리즈로 스크린 스페이스 리플렉션(SSR)을 다룬 영상이다.
- SSR은 화면에 이미 존재하는 정보를 재활용해 반사를 만들어내는 기법이다.
- 적당한 비용으로 비교적 정확한 반사를 구현할 수 있지만 화면 밖의 물체는 반사하지 못하는 한계가 있다.
- Unity 6.7부터 URP에서도 SSR이 지원되며, 영상에서는 약점을 가리고 효과적으로 활용하는 방법을 소개한다.
- 해당 영상은 AI를 활용하여 제작되었다고 명시되어 있다.

## OpenAI

### 첫 번째 Site 만들기 | ChatGPT Sites 시작하기 · Ep. 1
https://www.youtube.com/watch?v=tivikEpFTIY

- 개발자가 아니어도 ChatGPT Sites를 활용해 사이트를 제작하는 방법을 안내하는 시리즈의 첫 번째 에피소드이다.
- 이번 화에서는 달리기 계획을 세우고 기록하는 러닝 앱을 직접 만들며, ChatGPT에 명확화 질문을 요청하는 과정을 보여준다.
- 제작을 시작하기 전에 ChatGPT에 세 가지 레이아웃을 먼저 보여달라고 요청해 마음에 드는 요소를 조합하는 팁을 소개한다.
- 생성된 Site를 직접 사용해 보고 수정 사항을 주석으로 표시하는 과정과 공유형 Site 아이디어를 다룬다.
- 이어지는 네 개의 에피소드에서는 Site 공유, 다른 도구 연결, AI 추가, dot을 이용한 수정 방법을 다룰 예정이다.

### dot으로 사이트 만들기 | ChatGPT Sites 시작하기 · Ep. 5
https://www.youtube.com/watch?v=rjs6HzIq_xc

- dot이 Sites와 관련해 수행할 수 있는 기능을 소개합니다.
- 이동 중에도 dot에 전화를 걸어 Site를 수정하는 방법을 설명합니다.
- 코트 예약용 Site를 예시로 사용하여 통화로 다크 모드 적용 모습을 요청하는 과정을 시연합니다.
- 수정할 때마다 변경 전후 비교 화면을 확인하기 위한 설정 요구사항을 다룹니다.
- 미리보기를 매번 볼 수 있도록 dot의 사용자 지정 지침(custom instructions)에 이를 추가하는 방법을 안내합니다.

### 사이트에 AI 추가하기 | ChatGPT Sites 시작하기 · Ep. 4
https://www.youtube.com/watch?v=7WAElql7uJM

- Site 제작에 AI를 쓰는 것에서 나아가 Site 자체 내부에 AI 기능을 넣는 방법을 다룹니다.
- OpenAI API의 역할과 OpenAI Developers 플러그인 및 API 키를 활용하는 시작 절차를 설명합니다.
- API 과금 방식이 기존 ChatGPT 구독과 어떻게 다른지 안내합니다.
- 사진을 올리면 만화책 스타일 초상화로 바꿔주는 파티 포토부스 예시와 메뉴 번역 및 영수증 읽기 사례를 소개합니다.
- 기능에 맞춰 OpenAI API 모델을 선택하는 방법을 설명합니다.

### 사이트에 도구 연결하기 | ChatGPT Sites 시작하기 · Ep. 3
https://www.youtube.com/watch?v=Y0TCFh57s2A

- Site를 다른 도구와 연결할 때 누구의 계정이 사용되는지 설명하고 Sites에서 플러그인이 작동하는 방식을 다룹니다.
- 본인의 연결 계정을 사용해 Stripe 결제, HubSpot 거래, Linear 마일스톤을 하나의 대시보드에 모으는 방법을 보여줍니다.
- 연결된 도구로 구성한 대시보드의 업데이트 일정을 예약하는 방법을 안내합니다.
- 디자인 요청을 제출하는 방문자 역할로 전환해 본인의 Slack 계정을 연결하고 게시 전 메시지를 검토하는 과정을 설명합니다.
- 템플릿으로부터 Gmail 초안을 생성하는 기능도 함께 다룹니다.

### 다른 사람도 사용할 수 있는 사이트 만들기 | ChatGPT Sites 시작하기 · Ep. 2
https://www.youtube.com/watch?v=la8wDFOcAbM

- 게임, 공유 쇼핑 리스트, 디자인 요청 수집 사례를 통해 다른 사람도 쓸 수 있는 Site를 구축하는 방법을 다룹니다.
- 식단 플래너를 예시로 들어 Site가 데이터베이스와 파일 스토리지에 목록을 저장하고 모두에게 최신 상태로 유지하는 방식을 설명합니다.
- ChatGPT로 로그인(Sign in with ChatGPT) 기능을 소개합니다.
- 개인 플랜(personal plan) 환경에서 Site를 공유하는 방법을 안내합니다.
- 워크스페이스에서 Site의 뷰어와 편집자 권한을 지정해 관리하는 방법을 설명합니다.

## kakao tech

### 샤드키 후보 3개 중 유저 ID가 남은 이유 | 한계를 경계로 바꾸다: 대규모 커머스 DB 샤딩 전환기 | 거버넌스
https://www.youtube.com/watch?v=Y-7Fr141zUs

- 카카오 커머스 주문 시스템이 서비스 성장에 따른 스케일업의 비용 및 성능 한계를 넘기 위해 데이터베이스 샤딩을 도입한 사례를 다룬다.
- 샤드 키 후보 3개 중 유저 ID가 남은 이유와 샤드 키 및 샤드 수 결정 기준을 설명한다.
- 데이터 정합성을 유지하면서 읽기 및 쓰기 경로를 전환한 과정을 소개한다.
- 트래픽을 분산시키는 실전 아키텍처와 운영 노하우를 공유한다.
- 카카오에서 커머스 주문 시스템 개발 및 샤딩 전환 프로젝트를 이끈 유정민이 이프카카오 2026 세션에서 발표한 내용이다.

## NVIDIA Developer

### AI 데이터센터와 전력망 유연성 설명
https://www.youtube.com/watch?v=8dk-Gbkrhr8

- Inside the Architecture 에피소드에서 Nate Dwarika가 스마트 그리드 유연성을 활용해 AI 팩토리가 전력망 피크 시간대의 전력 소비를 줄이는 방식을 설명한다.
- NVIDIA DSX Flex가 전력 요청을 정의하고 DSX Exchange가 전력회사와 AI 팩토리 간에 요청을 전달하는 과정을 다룬다.
- 워크로드 우선순위 지정을 통해 시급한 작업을 유지하면서 전력망 수요 부담을 낮추는 방법을 소개한다.
- NVIDIA DSX MaxLPS가 GPU 간 에너지 예산을 동적으로 재분배해 고정된 전력 예산 안에서 더 많은 연산을 처리하는 구조를 설명한다.
- 피닉스의 Emerald AI Conductor 현장 실증(Nature Energy), 런던 전력망 유연성 테스트(arXiv), 아이슬란드 Nscale 사례 연구 링크를 제공한다.

## OpenAI

### ChatGPT의 dot 시작하기
https://www.youtube.com/watch?v=HyOg_PdrvGg

- ChatGPT 내 능동형 어시스턴트인 dot의 설정 및 활용법을 안내하는 OpenAI 영상이다.
- dot은 대화 사이에도 작업을 계속 이어가며 사용자의 선호 방식을 학습하고, 확인이 필요할 때 먼저 알림을 보낸다.
- 영상에서는 dot을 설정하고 개인화하는 방법과 이메일 및 캘린더를 연결해 첫 작업을 맡기는 과정을 보여준다.
- 웹, 데스크톱, 모바일 환경의 ChatGPT에서 dot을 이용할 수 있다.
- 미국, 캐나다, 멕시코 사용자는 iMessage 또는 안드로이드의 RCS를 통해서도 dot에 접근할 수 있다.

## Google Cloud Tech

### A2UI를 활용한 생성형 UI
https://www.youtube.com/watch?v=gHULwPDLQrI

- Google Cloud Tech의 'Real Talk About AI' 에피소드로, 진행자 아자 해멀리(Aja Hammerly)가 리드 프로덕트 매니저 비샬 모트와니(Vishal Motwani)와 생성형 UI 및 A2UI를 논의한다.
- A2UI(Agent-to-UI)는 AI 에이전트가 텍스트 나열 대신 UI를 직접 생성해 소통할 수 있도록 설계된 오픈 프로토콜이다.
- 미리 정의된 컴포넌트를 조립하는 방식이 모델의 행동 공간을 제한하므로, 자유 형식의 LLM 응답보다 생성형 UI가 테스트와 평가가 더 쉽다는 점이 소개된다.
- A2UI는 에이전트에게 컴포넌트 카탈로그를 제공하며, 클라이언트 측 렌더러가 웹·모바일·웨어러블 환경에서 구성 단계를 해독해 표시한다.
- 3~5개의 핵심 워크플로로 시작하는 모범 사례, Gemini Notebook 같은 실제 사례, 사용자 습관 유지와 롱테일 워크플로 지원 간의 균형 등을 다룬다.

## Unreal Engine

### Companion Group의 EOS 기반 RuneScape: Dragonwilds 모더레이션 구축 사례
https://www.youtube.com/watch?v=ix4wyLJkT9I

- Unreal Engine의 'Inside Unreal' 프로그램에서 에픽 온라인 서비스(EOS) 파트너인 Companion Group의 마르크-안톤 뵘-폰 테넨과 리 그레이엄이 발표를 진행한다.
- 발표자들은 'RuneScape: Dragonwilds'의 플레이어 및 월드 모더레이션 시스템을 구축한 경험을 공유한다.
- 해당 모더레이션 시스템은 EOS의 Reports API와 Sanctions API를 사용해 구현되었다.
- 구현 과정에서 적용한 우회 해결책(workarounds)과 실제 개발을 통해 얻은 교훈을 설명한다.
- EOS 기반 모더레이션 기능의 향후 계획과 다음 단계에 대해서도 다룬다.

## OpenAI

### GoDaddy가 OpenAI Daybreak로 보안을 확장하는 방법
https://www.youtube.com/watch?v=v_8JKG3rwQc

- GoDaddy CISO 사라스 기타쿠마르(Sarath Geethakumar)는 현재 개발 속도에 맞춰 인력만으로 보안을 확장하는 것이 불가능하다고 밝히며 AI 도입 배경을 설명한다.
- GoDaddy 보안팀은 제품 개발 속도에 보조를 맞추기 위해 AI를 보안 업무 전반에 활용하고 있다.
- 구체적으로 제품 설계와 위협 모델링부터 코드 리뷰, 자동화된 침투 테스트까지 보안 프로세스에 AI를 적용한다.
- GoDaddy는 OpenAI Daybreak를 통해 일상적인 보안 업무에 AI를 도입하고 있다.
- 이를 통해 GoDaddy를 이용해 비즈니스를 구축하고 성장시키는 수백만 명의 사업자를 보호하고자 하며, 전체 고객 사례는 OpenAI 웹페이지에 공개되어 있다.

## Cole Medin

### 문서, 표, 이미지를 아우르는 프로덕션 RAG 플랫폼 구축과 확장
https://www.youtube.com/watch?v=JyM5PgNwF2o

- Dell과 협업한 광고(#Ad) 영상으로, 문서·표·이미지를 아우르는 프로덕션 RAG 환경에 Dell AI Data Platform과 Dell AI Factory 구조를 소개한다.
- Dell AI Data Platform은 데이터를 먼저 이동하지 않고도 단일 쿼리로 문서, 표, 이미지를 함께 검색할 수 있는 데이터 계층으로 설명된다.
- 초기에는 Dell Pro Precision 워크스테이션(GB10 사양 기준 128GB 통합 메모리, 30B~200B 파라미터 모델 지원)에서 NVIDIA AI 소프트웨어를 실행해 로컬로 전체 RAG 파이프라인을 구축·검증하는 과정을 다룬다.
- 이후 실제 사용자가 유입되면 Dell PowerEdge 서버와 Dell AI Data Platform으로 확장하는 방식과 함께 데모 RAG의 프로덕션 한계, 데이터 주권, 엔드투엔드 파이프라인, 토큰 비용 등을 챕터별로 살펴본다.
- Dell PowerScale 관련 블로그 글과 2026년 9월 Signal65 및 Futurum Group의 에이전틱 AI 비용 분석 보고서 등을 참고 출처로 제시한다.

## kakao tech

### 빠른 로컬 디스크 대신 Ceph를 고른 이유 | 수백 테라의 증권 데이터를 품는 법: 카카오페이증권의 Vitess 도입기 | 거버넌스
https://www.youtube.com/watch?v=w0Xizkbx47s

- 오라클 디스크 한계와 증가하는 TPS, 폭증하는 수백 테라바이트 규모의 증권 데이터를 감당하기 위해 카카오페이증권이 분산 DB Vitess를 도입한 과정을 소개한다.
- 빠른 로컬 디스크 대신 Ceph를 선택한 이유를 포함해 Vitess 선정 배경과 클러스터 인프라 구축 과정을 다룬다.
- 샤드 키 설계와 정합성 모니터링 등 도입 과정에서 DBA와 개발자가 함께 겪은 시행착오와 아키텍처 변화 과정을 공유한다.
- 카카오페이증권 인프라플랫폼팀 DBA 김용은 다양한 DBMS 운영과 CDC 기반 실시간 데이터 복제, Vitess 분산 DB 구축·운영 담당자로서 발표에 참여한다.
- 대용량데이터플랫폼팀 백엔드 개발자 김광훈도 함께 참여하며, 이프카카오 2026(if(kakao)26) 세션 발표자료 링크가 함께 제공된다.
