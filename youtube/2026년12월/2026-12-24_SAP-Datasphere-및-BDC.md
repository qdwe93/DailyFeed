# YouTube Tech — 2026-12-24

## SAP

### SAP Datasphere 및 BDC 2026년 12월 주요 신규 기능
https://www.youtube.com/watch?v=v5bwHca3ut4

- 클라우스-페터 자우어(KP)가 SAP Datasphere 2026.23 및 2026.24 릴리스와 SAP Business Data Cloud의 2026년 12월 주요 업데이트를 소개한다.
- SAP Business Data Cloud에서는 데이터 프로덕트 상태 및 최신성 추적, 대사 불일치 식별, 파이프라인 이력 확인, 이상 자동 탐지 및 SAP Cloud ALM 연동 중앙 알림을 지원한다.
- SAP HANA와 로컬 테이블에 데이터를 쓸 때 초기 적재 없이 변경분만 캡처하는 Delta Only 로드 유형을 제공하며, 데이터 통합 모니터에서 실패 작업 식별과 로컬 테이블 컴퓨팅 메트릭 확인이 가능해졌다.
- 태스크 체인에서 사전 정의된 기본값이 없는 입력 매개변수 뷰를 저장하고 SAP Analytics Cloud 데이터 가져오기를 직접 트리거할 수 있으며, CSV 파일 업로드 한도가 25MB에서 250MB 비동기 처리로 확대되었다.
- 피크 메모리 사용량 상위 5개 스페이스·그룹 식별 및 IP 허용 목록 한도 확장(240개에서 886개)과 함께 변환 플로우에서 Apache Spark 기반 분산 모드로 Python 연산자를 실행할 수 있다.

## Microsoft Developer

### Copilot Extensibility Summit Winter 2026 - Work IQ 신규 기능
https://www.youtube.com/watch?v=iVfbOgAnMXI

- 마이크로소프트의 파올로 피알로르시가 컨텍스트, 액션, 신뢰 세 가지 영역을 중심으로 Microsoft IQ와 Work IQ의 최신 기능을 다룬다.
- Work IQ는 Microsoft 365, Dynamics 365 및 연결된 시스템의 데이터를 통합하고 여러 경험에 걸쳐 메모리를 유지하는 방식을 제공한다.
- 세션에서는 에이전트 구현 시 Ask와 Retrieve 기능을 각각 언제 사용해야 하는지 구분해 설명한다.
- 새로운 SharePoint 도구의 작동 방식과 폴링 없이 에이전트가 이벤트에 반응하도록 하는 Listen 기능을 소개한다.
- Work IQ를 활용해 에이전트의 컨텍스트를 확장하는 라이브 데모와 관련 스타터 팩 리소스가 함께 제공된다.

## Google for Developers

### Google Antigravity와 Gemini Neon을 활용한 하드웨어 해킹
https://www.youtube.com/watch?v=2wvRG12xP1c

- Google DeepMind의 Thor Schaeff가 Google Antigravity에서 Gemini Neon을 사용해 소형 ESP32 전자잉크(e-paper) 보드를 휴대용 AI 기기로 구현하는 과정을 시연합니다.
- 사용자가 음성 프롬프트를 입력하면 기기가 전자잉크 화면에 실시간 전사를 표시하고 이미지, 음성 답변 또는 노래로 응답합니다.
- 터미널에서 직접 핀 배열(pin outs), 오디오 코덱, 빌드 및 런타임 오류를 해결하는 하드웨어 인 더 루프(hardware-in-the-loop) 개발 과정을 다룹니다.
- 하드웨어 프로젝트를 위한 세 가지 팁으로 에이전트에 정확한 보드 설정 전달하기, 마이크로컨트롤러를 단순하게 유지하기, 주변장치를 한 번에 하나씩 반복 개발하기를 제시합니다.
- 관련 펌웨어, 빌드 지침, 설정 문서는 GitHub 링크로 제공되며 Google AI Studio 및 Gemini Interactions API 활용 리소스도 함께 안내됩니다.

## Google Cloud Tech

### 동일한 모델로 3배 향상된 성능: Google Antigravity의 첫 1년
https://www.youtube.com/watch?v=dQ6nggaS1fc

- Alex Astrum과 Smitha Kolan이 동일한 Gemini 4 Neon 모델의 작업 해결률이 최소 SWE-sweep 래퍼의 12.8%에서 Google Antigravity 환경의 39%로 3배 상승한 원인을 설명합니다.
- 성능 향상의 요인으로 컨텍스트 관리, 도구 설계, 그리고 에이전트가 작업을 반환하기 전에 직접 실행·테스트하는 검증 루프를 중심으로 한 하네스 엔지니어링을 다룹니다.
- 계획용 Gemini 4 Neon과 기존 Flash 모델보다 2.5배 빠르게 실행하는 Hydrogen 간의 동적 모델 라우팅, 병렬 /swarm 팀, 설계 문서를 파악해 자율 조직되는 /teamwork 플릿을 소개합니다.
- 지원 환경이 데스크톱 앱, ACP(Agent Client Protocol) 기반 CLI, 6개 에디터(Eclipse, JetBrains, Visual Studio, VS Code, Xcode, Zed), LiteRT 기반 로컬 Gemma 4를 지원하는 Python SDK 및 Google Workspace 플러그인으로 확장되었습니다.
- 엔터프라이즈 보안을 위해 Gemini Enterprise, VPC Service Controls, Private Service Connect, Workforce Identity Federation, Cloud Audit Logs, IAM 등의 Google Cloud 가드레일이 적용됩니다.
