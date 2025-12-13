# WIA AAC Standard

**Open Standard for Augmentative and Alternative Communication (AAC)**

> Sensor Interface Protocol & API Specification

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/WIA-Official/wia-aac-standard)
[![Standard](https://img.shields.io/badge/standard-WIA%20AAC-orange.svg)](https://aac.wia.live)

---

<div align="center">

🤟 **Part of WIA Accessibility Ecosystem**

[ISP](https://wia.live/isp) • [WIA Braille](https://wia.live/wia-braille) • [WIA Talk](https://wia.live/wia-talk)

---

**弘益人間** - *Benefit All Humanity*

[한국어 문서 (Korean)](#korean-documentation)

</div>

---

## 🌍 Overview

WIA AAC Standard is an open standard that unifies sensor interfaces for AAC (Augmentative and Alternative Communication) devices worldwide.

### The Problem

```
Current AAC Market:
- Each manufacturer uses different sensor formats
- Software incompatibility between devices
- Users must relearn when changing devices
- Especially painful for ALS patients as disease progresses
```

### The Solution

```
WIA AAC Standard:
- Unified signal format for all AAC sensors
- Standard API for software developers
- Common communication protocols (BLE, USB, WebSocket, Serial)
- Integration with WIA ecosystem (ISP, Braille, Talk)
```

---

## 📋 Specification Phases

| Phase | Title | Description | Status |
|:-----:|-------|-------------|:------:|
| **1** | [Signal Format](spec/PHASE-1-SIGNAL-FORMAT.md) | Sensor signal JSON format | ✅ Complete |
| **2** | [API Interface](spec/PHASE-2-API-INTERFACE.md) | TypeScript + Python SDK | ✅ Complete |
| **3** | [Communication Protocol](spec/PHASE-3-PROTOCOL.md) | BLE, USB, WebSocket, Serial | ✅ Complete |
| **4** | [Ecosystem Integration](spec/PHASE-4-INTEGRATION.md) | ISP, Braille, Talk integration | ✅ Complete |

---

## 🎯 Supported Sensors

| Sensor Type | Description | Use Case |
|-------------|-------------|----------|
| 👁️ Eye Tracker | Gaze tracking | Eye-controlled input |
| 🔘 Switch | Button/switch | Single/multiple switch access |
| 💪 Muscle Sensor | EMG signals | Muscle-controlled input |
| 🧠 Brain Interface | EEG/BCI | Brain-computer interface |
| 💨 Breath | Sip-and-puff | Breath-controlled input |
| 🔄 Head Movement | Head tracking | Head-controlled input |

---

## 🚀 Quick Start

### TypeScript

```typescript
import { WiaAAC, MockAdapter } from 'wia-aac-standard';

const aac = new WiaAAC();
const adapter = new MockAdapter();

await aac.connect(adapter);

aac.on('signal', (signal) => {
  console.log('Received:', signal);
});

aac.on('text', (text) => {
  console.log('Text:', text.value);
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
    print(f'Received: {signal}')

@aac.on('text')
def on_text(text):
    print(f'Text: {text.value}')
```

---

## 📁 Repository Structure

```
wia-aac-standard/
├── spec/                    # English specifications
│   ├── PHASE-1-SIGNAL-FORMAT.md
│   ├── PHASE-2-API-INTERFACE.md
│   ├── PHASE-3-PROTOCOL.md
│   ├── PHASE-4-INTEGRATION.md
│   ├── RESEARCH-*.md
│   ├── schemas/             # JSON Schemas
│   └── ko/                  # Korean translations
│       └── *.md
├── api/
│   ├── typescript/          # TypeScript SDK
│   └── python/              # Python SDK
├── examples/
│   ├── api-usage/
│   ├── integration/
│   └── sample-data/
├── docs/
│   └── KS-APPLICATION-GUIDE.md  # Korean standard application
└── prompts/                 # Claude Code prompts (Korean)
```

---

## 📊 Full Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                    AAC User Input                            │
│              (Eye / Cheek / Brain / Breath)                  │
└─────────────────────────────────────────────────────────────┘
                              │
                      Phase 1: Signal Format
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Phase 2: API Interface                    │
│                      Text Generation                         │
└─────────────────────────────────────────────────────────────┘
                              │
                      Phase 3: Protocol
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Phase 4: Ecosystem Integration               │
│                                                              │
│         ┌──────────┬──────────┬──────────┐                  │
│         ▼          ▼          ▼                             │
│      🔊 TTS     🤟 ISP     ⠿ Braille                       │
│      Voice    Sign Lang    Braille                          │
│         │          │          │                             │
│         ▼          ▼          ▼                             │
│     Hearing    Deaf       Blind                             │
│     Person     Person     Person                            │
└─────────────────────────────────────────────────────────────┘

        = One input, communicate with everyone! =
```

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| **Website** | https://aac.wia.live |
| **API Portal** | https://api.wia.live |
| **WIA Main** | https://wia.live |
| **GitHub** | https://github.com/WIA-Official/wia-aac-standard |

---

## 📜 License

```
MIT License

Copyright (c) 2025 SmileStory Inc. / WIA

This standard belongs to humanity.
No patents. Free forever.
```

---

## 🌏 Korean Documentation

한국어 문서는 다음 위치에 있습니다:

- **스펙 문서**: [`/spec/ko/`](spec/ko/)
- **KS 표준 신청 가이드**: [`/docs/KS-APPLICATION-GUIDE.md`](docs/KS-APPLICATION-GUIDE.md)

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

---

<div align="center">

**弘益人間**

*Benefit All Humanity*

🤟

---

**WIA AAC Standard v1.0.0**

© 2025 SmileStory Inc. / WIA (World Certification Industry Association)

</div>
