# WIA AAC 표준

**보완대체의사소통(AAC)을 위한 오픈 표준**

> 센서 인터페이스 프로토콜 & API 스펙

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/WIA-Official/wia-aac-standard)
[![Standard](https://img.shields.io/badge/standard-WIA%20AAC-orange.svg)](https://aac.wia.live)

---

<div align="center">

🤟 **WIA 접근성 생태계의 일부**

[ISP](https://wia.live/isp) • [WIA Braille](https://wia.live/wia-braille) • [WIA Talk](https://wia.live/wia-talk)

---

**弘益人間 (홍익인간)** - *널리 인간을 이롭게*

[English Documentation](README.md)

</div>

---

## 🌍 개요

WIA AAC Standard는 전 세계 AAC(보완대체의사소통) 기기의 센서 인터페이스를 통합하는 오픈 표준입니다.

### 문제점

```
현재 AAC 시장:
- 제조사마다 다른 센서 형식
- 소프트웨어 간 호환 불가
- 기기 변경 시 사용자 재학습 필요
- ALS 환자의 병 진행에 따른 고통
```

### 해결책

```
WIA AAC Standard:
- 모든 AAC 센서의 통합 신호 형식
- 소프트웨어 개발자를 위한 표준 API
- 공통 통신 프로토콜 (BLE, USB, WebSocket, Serial)
- WIA 생태계 연동 (ISP, Braille, Talk)
```

---

## 📋 스펙 단계

| Phase | 제목 | 설명 | 상태 |
|:-----:|------|------|:----:|
| **1** | [신호 형식](spec/ko/PHASE-1-SIGNAL-FORMAT.md) | 센서 신호 JSON 형식 | ✅ 완료 |
| **2** | [API 인터페이스](spec/ko/PHASE-2-API-INTERFACE.md) | TypeScript + Python SDK | ✅ 완료 |
| **3** | [통신 프로토콜](spec/ko/PHASE-3-PROTOCOL.md) | BLE, USB, WebSocket, Serial | ✅ 완료 |
| **4** | [생태계 연동](spec/ko/PHASE-4-INTEGRATION.md) | ISP, Braille, Talk 연동 | ✅ 완료 |

---

## 🎯 지원 센서

| 센서 유형 | 설명 | 사용 사례 |
|----------|------|----------|
| 👁️ 시선 추적 | 눈동자 추적 | 눈으로 입력 |
| 🔘 스위치 | 버튼/스위치 | 단일/다중 스위치 |
| 💪 근육 센서 | EMG 신호 | 근육으로 입력 |
| 🧠 뇌파 인터페이스 | EEG/BCI | 뇌-컴퓨터 인터페이스 |
| 💨 호흡 | 불기/빨기 | 호흡으로 입력 |
| 🔄 머리 움직임 | 머리 추적 | 머리로 입력 |

---

## 🚀 빠른 시작

### TypeScript

```typescript
import { WiaAAC, MockAdapter } from 'wia-aac-standard';

const aac = new WiaAAC();
const adapter = new MockAdapter();

await aac.connect(adapter);

aac.on('signal', (signal) => {
  console.log('수신:', signal);
});

aac.on('text', (text) => {
  console.log('텍스트:', text.value);
});
```

### Python

```python
from wia_aac import WiaAAC, MockAdapter

aac = WiaAAC()
adapter = MockAdapter()

await aac.connect(adapter)

@aac.on('signal')
def on_signal(signal):
    print(f'수신: {signal}')

@aac.on('text')
def on_text(text):
    print(f'텍스트: {text.value}')
```

---

## 📁 저장소 구조

```
wia-aac-standard/
├── spec/                    # 영어 스펙 (기본)
│   ├── PHASE-1-SIGNAL-FORMAT.md
│   ├── PHASE-2-API-INTERFACE.md
│   ├── PHASE-3-PROTOCOL.md
│   ├── PHASE-4-INTEGRATION.md
│   ├── schemas/             # JSON Schema
│   └── ko/                  # 한글 번역
│       └── *.md
├── api/
│   ├── typescript/          # TypeScript SDK
│   └── python/              # Python SDK
├── examples/
│   ├── api-usage/
│   ├── integration/
│   └── sample-data/
├── docs/
│   └── KS-APPLICATION-GUIDE.md  # KS 표준 신청 가이드
└── prompts/                 # Claude Code 프롬프트
```

---

## 📊 전체 파이프라인

```
┌─────────────────────────────────────────────────────────────┐
│                    AAC 사용자 입력                          │
│              (눈/뺨/뇌파/숨/스위치/머리)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                      Phase 1: 신호 형식
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Phase 2: API 인터페이스                   │
│                      텍스트 생성                             │
└─────────────────────────────────────────────────────────────┘
                              │
                      Phase 3: 프로토콜
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Phase 4: 생태계 연동                         │
│                                                              │
│         ┌──────────┬──────────┬──────────┐                  │
│         ▼          ▼          ▼                             │
│      🔊 TTS     🤟 ISP     ⠿ Braille                       │
│       음성      수어         점자                            │
│         │          │          │                             │
│         ▼          ▼          ▼                             │
│      비장애인     농인       맹인                            │
└─────────────────────────────────────────────────────────────┘

        = 한 번의 입력으로 모든 사람과 소통! =
```

---

## 🔗 링크

| 자료 | URL |
|------|-----|
| **웹사이트** | https://aac.wia.live |
| **API 포털** | https://api.wia.live |
| **WIA 메인** | https://wia.live |
| **GitHub** | https://github.com/WIA-Official/wia-aac-standard |

---

## 📜 라이선스

```
MIT License

Copyright (c) 2025 SmileStory Inc. / WIA

이 표준은 인류의 것입니다.
특허 없음. 영원히 무료.
```

---

## 🤝 기여하기

[CONTRIBUTING.md](CONTRIBUTING.md) 참조

---

<div align="center">

**弘益人間**

*널리 인간을 이롭게*

🤟

---

**WIA AAC Standard v1.0.0**

© 2025 SmileStory Inc. / WIA (세계인증산업협회)

</div>
