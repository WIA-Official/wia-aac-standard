# WIA AAC Standard

**Open Standard for Augmentative and Alternative Communication (AAC)**

> Sensor Interface Protocol & API Specification

---

<div align="center">

🤟 **Part of WIA Accessibility Ecosystem**

[ISP](https://wia.live/isp) • [WIA Braille](https://wia.live/wia-braille) • [WIA Talk](https://wia.live/wia-talk)

---

**弘益人間 (홍익인간)** - *널리 인간을 이롭게*

</div>

---

## 🌍 Overview

WIA AAC Standard는 전 세계 AAC(보완대체의사소통) 기기의 센서 인터페이스를 통합하는 오픈 표준입니다.

### 문제 (Problem)

```
현재 AAC 시장:
- 각 회사마다 다른 센서 규격
- 소프트웨어 간 호환 불가
- 기기 교체 시 처음부터 다시 설정
- 표준 없음 → 개발 비용 증가 → 가격 상승 → 접근성 저하
```

### 해결 (Solution)

```
WIA AAC Standard:
- 센서 신호 포맷 표준화
- API 인터페이스 통일
- 통신 프로토콜 규격화
- WIA 생태계 연동 (ISP, WIA Braille, WIA Talk)
```

---

## 🎯 Target Users

| 사용자 | 혜택 |
|--------|------|
| **ALS/MND 환자** | 센서 교체해도 설정 유지 |
| **AAC 기기 제조사** | 표준 따르면 생태계 자동 연동 |
| **소프트웨어 개발사** | 모든 센서 호환 가능 |
| **의료기관/복지시설** | 기기 호환으로 비용 절감 |
| **정부/공공기관** | 국가 접근성 시스템 구축 기반 |

---

## 📊 Supported Input Methods

| 입력 방식 | 설명 | 상태 |
|----------|------|:----:|
| Eye Tracking | 시선 추적 | ✅ |
| Switch | 스위치 (버튼) | ✅ |
| Muscle Sensor | 근육 신호 (EMG) | ✅ |
| Brain Interface | 뇌파 (EEG/BCI) | ✅ |
| Breath | 호흡/숨결 | ✅ |
| Head Movement | 머리 움직임 | ✅ |

---

## 🔗 WIA Ecosystem Integration

```
┌─────────────────────────────────────────────────────┐
│                    AAC 사용자                        │
│            (ALS, 뇌성마비, 사지마비 등)              │
└─────────────────────────────────────────────────────┘
                         │
                    [센서 입력]
                    눈/뺨/뇌파/숨
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│              WIA AAC Standard                        │
│         (Sensor Interface Protocol)                  │
└─────────────────────────────────────────────────────┘
                         │
                    [텍스트 출력]
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
    ┌─────────┐    ┌─────────┐    ┌─────────┐
    │   TTS   │    │   ISP   │    │   WIA   │
    │  음성   │    │  수어   │    │ Braille │
    │  출력   │    │ 아바타  │    │  점자   │
    └─────────┘    └─────────┘    └─────────┘
         │               │               │
         ▼               ▼               ▼
    비장애인          농인            맹인
```

---

## 📁 Repository Structure

```
wia-aac-standard/
├── README.md                 ← 현재 문서
├── LICENSE                   ← MIT License
├── CONTRIBUTING.md           ← 기여 가이드
│
├── docs/                     ← 기반 문서
│   ├── ISP-SCIENTIFIC-FOUNDATION.md
│   ├── WIA-BRAILLE-SCIENTIFIC-FOUNDATION.md
│   ├── WIA-TALK-SCIENTIFIC-FOUNDATION.md
│   └── WIA-AAC-OVERVIEW.md
│
├── spec/                     ← 표준 스펙 (Phase별)
│   ├── RESEARCH-PHASE-1.md   ← 센서 조사 결과
│   ├── PHASE-1-SIGNAL-FORMAT.md ← ✅ 완료
│   ├── PHASE-2-API-INTERFACE.md
│   ├── PHASE-3-PROTOCOL.md
│   ├── PHASE-4-INTEGRATION.md
│   └── schemas/              ← JSON Schema 파일
│       ├── wia-aac-signal-v1.schema.json
│       ├── eye-tracker.schema.json
│       ├── switch.schema.json
│       ├── muscle-sensor.schema.json
│       ├── brain-interface.schema.json
│       ├── breath.schema.json
│       └── head-movement.schema.json
│
├── prompts/                  ← Claude Code 프롬프트
│   ├── MASTER-PROMPT.md
│   ├── PHASE-1-PROMPT.md
│   └── ...
│
├── examples/                 ← 레퍼런스 구현 & 샘플 데이터
│   ├── sample-data/          ← 예제 JSON 파일
│   │   ├── eye-tracker-sample.json
│   │   ├── switch-sample.json
│   │   ├── muscle-sensor-sample.json
│   │   ├── brain-interface-sample.json
│   │   ├── breath-sample.json
│   │   └── head-movement-sample.json
│   ├── validators/           ← 검증 스크립트
│   │   ├── validate.ts
│   │   ├── validate.py
│   │   └── README.md
│   ├── api-usage/            ← API 사용 예제
│   │   ├── typescript-example.ts
│   │   ├── python-example.py
│   │   └── mock-testing-example.py
│   └── integration/          ← Phase 4 통합 예제
│       ├── typescript/       ← Full AAC 파이프라인 데모
│       └── python/
│
└── api/                      ← API 구현 ✅ 완료
    ├── typescript/           ← TypeScript API 라이브러리
    │   ├── src/
    │   │   ├── types/        ← 타입 정의
    │   │   ├── core/         ← 핵심 클래스
    │   │   ├── adapters/     ← 센서 어댑터
    │   │   ├── protocol/     ← 통신 프로토콜 (Phase 3)
    │   │   ├── transport/    ← 전송 계층 (Phase 3)
    │   │   └── output/       ← 출력 어댑터 (Phase 4)
    │   └── tests/
    └── python/               ← Python API 라이브러리
        ├── wia_aac/
        │   ├── types/        ← 타입 정의
        │   ├── core/         ← 핵심 클래스
        │   ├── adapters/     ← 센서 어댑터
        │   ├── protocol/     ← 통신 프로토콜 (Phase 3)
        │   ├── transport/    ← 전송 계층 (Phase 3)
        │   └── output/       ← 출력 어댑터 (Phase 4)
        └── tests/
```

---

## 🚀 Development Phases

| Phase | 내용 | 상태 |
|:-----:|------|:----:|
| **1** | Signal Format Standard | ✅ 완료 |
| **2** | API Interface Specification | ✅ 완료 |
| **3** | Communication Protocol | ✅ 완료 |
| **4** | WIA Ecosystem Integration | ✅ 완료 |

### Phase 1 산출물 (Deliverables)

- `/spec/RESEARCH-PHASE-1.md` - 센서 조사 결과
- `/spec/PHASE-1-SIGNAL-FORMAT.md` - 신호 형식 표준 스펙
- `/spec/schemas/*.json` - JSON Schema 파일 (7개)
- `/examples/sample-data/*.json` - 예제 데이터 파일 (6개)
- `/examples/validators/` - 검증 스크립트 (TypeScript + Python)

### Phase 2 산출물 (Deliverables)

- `/spec/PHASE-2-API-INTERFACE.md` - API 인터페이스 표준 스펙
- `/api/typescript/` - TypeScript API 라이브러리
- `/api/python/` - Python API 라이브러리
- `/examples/api-usage/` - API 사용 예제 (TypeScript + Python)

### Phase 3 산출물 (Deliverables)

- `/spec/RESEARCH-PHASE-3.md` - 통신 프로토콜 조사 결과
- `/spec/PHASE-3-PROTOCOL.md` - 통신 프로토콜 표준 스펙
- `/spec/schemas/wia-aac-protocol-v1.schema.json` - 메시지 형식 스키마
- `/api/typescript/src/protocol/` - TypeScript Protocol 모듈
- `/api/typescript/src/transport/` - TypeScript Transport 모듈
- `/api/python/wia_aac/protocol/` - Python Protocol 모듈
- `/api/python/wia_aac/transport/` - Python Transport 모듈

### Phase 4 산출물 (Deliverables)

- `/spec/RESEARCH-PHASE-4.md` - TTS, 수어 아바타, 점자 기술 조사 결과
- `/spec/PHASE-4-INTEGRATION.md` - WIA 생태계 연동 표준 스펙
- `/api/typescript/src/output/` - TypeScript Output 모듈
  - TTSAdapter (Web Speech API)
  - SignLanguageAdapter (ISP/WIA Talk)
  - BrailleAdapter (WIA Braille)
  - OutputManager (통합 출력 관리)
- `/api/python/wia_aac/output/` - Python Output 모듈
- `/examples/integration/` - 전체 파이프라인 예제 (TypeScript + Python)

---

## 📜 License

MIT License

Copyright (c) 2025 SmileStory Inc. / WIA (World Identity Authentication)

**WIA AAC Standard는 인류의 것입니다. 특허 없음, 영원히 무료.**

---

## 🤝 Contributing

기여를 환영합니다! [CONTRIBUTING.md](CONTRIBUTING.md)를 참조해주세요.

---

## 📞 Contact

- **Organization**: 세계인증산업협회 (WIA) / SmileStory Inc.
- **Website**: https://wia.live
- **Email**: contact@wia.family

---

<div align="center">

**弘益人間** - 널리 인간을 이롭게

🤟

© 2025 SmileStory Inc. / WIA

</div>
