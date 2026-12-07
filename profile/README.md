# 핸즈온(HandsOn)

**말로 남기고, 말로 따라 하는 작업 절차.**
숙련자가 말로 설명한 작업 방법을 절차로 정리하고, 신규 작업자가 그 절차를 손을 쓰지 않고 음성으로 따라가도록 돕는 온디바이스 AI 시스템입니다. 음성 인식부터 명령 해석, 음성 안내까지 Orange Pi 5 Plus 보드 안에서 인터넷 없이 돌아갑니다.

한성대학교 모바일시스템응용프로젝트(2026학년도 2학기) · 산학협력 (주)마음AI · 8분반 5팀 온디

<img width="3000" height="1688" alt="8 5팀(온디) 최종발표자료_page-0001" src="https://github.com/user-attachments/assets/f5a224de-e09c-4178-b840-141a5a042a58" />


---

## 팀 소개

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| [윤혜성(팀장)](https://github.com/hyesngy) | AI | 명령 해석 모델 데이터 설계와 LoRA 학습, 보드 모델 배치, 보드 음성(STT·TTS) 연결 |
| [김가람](https://github.com/gr0111) | 앱 | 신규 연구생 화면(실험 준비·실행·완료·결과 제출), 디자인 적용 |
| [김서희](https://github.com/Kimsuhhee04) | 서버 | 백엔드 API(세션·상태 전이·복구·제출), 앱 연동, 보드 배포 |
| [신영서](https://github.com/yurnnseo) | 하드웨어 | 보드 네트워크, 초음파 거리·조도 센서와 LED 연동, 실물 검증 |
| [이재원](https://github.com/jwon0523) | 앱 | 앱 기반 구조와 디자인 시스템, 숙련자 화면(초안 편집·기준값·승인·검토), 보드 API 연동, E2E 테스트 |

- 지도교수: 정병덕(한성대학교 IT공과대학 컴퓨터공학부)
- 산업체 멘토: (주)마음AI

## 프로젝트 소개

### 문제

실습실과 소규모 작업장의 노하우는 대부분 말로 전해집니다. 숙련자가 자리를 비우면 물어볼 곳이 없고, "적당히 조여" 같은 설명으로는 언제 끝내야 할지 알 수 없습니다. 도구를 든 손으로 설명서를 넘기기 어렵고, 작업이 끊기면 어디까지 했는지 헷갈립니다.

### 해결: AI가 틀려도 작업은 틀리지 않게

- **숙련자**는 작업 순서를 말로 녹음합니다. 보드가 텍스트로 바꾸고 단계·준비물·기준값이 담긴 초안을 만듭니다. 숙련자가 검토해 승인한 절차만 실행할 수 있습니다.
- **신규 작업자**는 "작업 시작해", "다 했어"처럼 말로 진행합니다. AI는 명령을 **제안만** 하고, 상태를 바꾸는 명령은 앱 확인 카드와 센서 재검사를 통과해야 실행됩니다.
- **검토자**는 단계 이벤트, 측정 근거, 보류와 재개 이력을 확인합니다.

### 시스템 구성

![시스템 구성](https://raw.githubusercontent.com/HandsOn-ondevice/.github/main/profile/assets/system.png)

- **명령 해석**: 마음AI SUDA의 함수 호출 구조를 참고해, 말 한마디를 함수 이름과 인자가 담긴 JSON 하나로 바꿉니다. Llama 3.2 1B Instruct를 팀이 만든 3,830문장으로 LoRA 미세조정하고, Q8_0 GGUF로 변환해 llama.cpp로 실행합니다. GBNF 문법으로 출력 형식을 강제합니다.
- **음성**: SenseVoice(STT)와 VITS(TTS)를 보드에서 실행합니다.
- **센서·장치**: 초음파 거리 센서(HC-SR04), 조도 센서(LDR + MCP3202 ADC), GPIO LED
- **앱**: Expo + React Native(TypeScript), Android 대상. 공유기 내부망으로 보드 백엔드에 접속합니다.
- **백엔드**: FastAPI + SQLite. 보드에서 systemd 서비스로 실행합니다.


## 저장소

| 저장소 | 내용 | 기술 스택 | 기준 브랜치 |
|---|---|---|---|
| [HandsOn-Frontend](https://github.com/HandsOn-ondevice/HandsOn-Frontend) | 숙련자·연구생 모바일 앱 | Expo, React Native, TypeScript, Jest, Playwright | `main` |
| [HandsOn-Backend](https://github.com/HandsOn-ondevice/HandsOn-Backend) | 세션·절차·센서·이력 API, 보드 AI·음성 연결 | Python, FastAPI, SQLite, pytest | `suhhee/feat-simulation-api` (통합 코드, `main` 병합 PR 진행 중) |
| [HandsOn-AI](https://github.com/HandsOn-ondevice/HandsOn-AI) | 명령 해석 모델 학습·평가, 명령 제안 서비스, 보드 STT·TTS 서비스 | Llama 3.2 1B, LoRA, llama.cpp, sherpa-onnx | `main` |
