# Phase 4: WIA Ecosystem Integration
## Claude Code 작업 프롬프트

---

**Phase**: 4 of 4 (마지막!)  
**목표**: AAC 표준과 WIA 생태계(ISP, Braille, Talk) 연동  
**난이도**: ★★★★☆  
**예상 작업량**: 스펙 문서 1개 + 통합 API + 예제 + 데모

---

## 🎯 Phase 4 목표

### 핵심 질문
```
"Phase 1-3에서 센서, API, 통신을 표준화했다.
 이제 AAC 사용자가 입력한 텍스트를 어떻게 활용할까?

 WIA 생태계와 연동하면:
 - 텍스트 → ISP(수어 코드) → 수어 아바타
 - 텍스트 → WIA Braille → 점자 디스플레이
 - 텍스트 → WIA Talk → 실시간 소통

 AAC 사용자가 모든 장애인과 소통할 수 있다!"
```

### 목표
```
AAC 표준과 WIA 생태계 완전 통합

1. AAC → ISP 변환 (텍스트 → 수어 코드)
2. AAC → WIA Braille 변환 (텍스트 → 점자)
3. AAC → WIA Talk 연동 (실시간 소통)
4. 통합 데모 애플리케이션
```

---

## 🌍 WIA 생태계 개요

### 현재 WIA 표준

| 표준 | 설명 | URL |
|------|------|-----|
| **ISP** | International Sign Phonetic - 수어 음소 코드 | https://wia.live/isp |
| **WIA Braille** | 통합 점자 체계 (211개 언어) | https://wia.live/wia-braille |
| **WIA Talk** | 수어 소통 플랫폼 | https://wia.live/wia-talk |

### 통합 비전

```
┌─────────────────────────────────────────────────────────────┐
│                      AAC 사용자                              │
│              (ALS, 뇌성마비, 사지마비 등)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                         [센서 입력]
                         눈/뺨/뇌파/숨
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    WIA AAC Standard                          │
│           Phase 1: Signal → Phase 2: API → Phase 3: Protocol │
└─────────────────────────────────────────────────────────────┘
                              │
                         [텍스트 출력]
                         "안녕하세요"
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
      ┌──────────┐     ┌──────────┐     ┌──────────┐
      │   ISP    │     │   WIA    │     │   WIA    │
      │  수어    │     │ Braille  │     │  Talk    │
      │  코드    │     │  점자    │     │  소통    │
      └──────────┘     └──────────┘     └──────────┘
            │                 │                 │
            ▼                 ▼                 ▼
      ┌──────────┐     ┌──────────┐     ┌──────────┐
      │  수어    │     │  점자    │     │  실시간  │
      │ 아바타   │     │디스플레이│     │  채팅    │
      └──────────┘     └──────────┘     └──────────┘
            │                 │                 │
            ▼                 ▼                 ▼
         농인              맹인            모든 사람
```

---

## 📋 사전 조사 (웹서치 필수)

### 1단계: WIA 생태계 조사

| 항목 | 조사 대상 | URL |
|------|----------|-----|
| **ISP** | ISP 코드 구조, 변환 방식 | https://wia.live/isp |
| **WIA Braille** | 점자 변환 API | https://wia.live/wia-braille |
| **WIA Talk** | 소통 플랫폼 구조 | https://wia.live/wia-talk |
| **api.wia.live** | WIA API 포털 | https://api.wia.live |

### 2단계: 유사 통합 사례 조사

| 시스템 | 조사 내용 | 웹서치 키워드 |
|--------|----------|--------------|
| **Grid 3** | AAC + TTS 통합 | "Grid 3 AAC text to speech integration" |
| **Proloquo2Go** | AAC + 음성 합성 | "Proloquo2Go voice output system" |
| **NVDA** | 스크린리더 + 점자 | "NVDA braille display integration API" |
| **Apple VoiceOver** | 접근성 + 점자 | "VoiceOver braille API BrailleBack" |

### 3단계: 조사 결과 정리

조사 후 `/spec/RESEARCH-PHASE-4.md`에 정리

---

## 🏗️ 통합 설계

### 1. ISP 통합 (텍스트 → 수어)

#### 변환 흐름
```
AAC 텍스트: "안녕하세요"
     │
     ▼
ISP Converter
     │
     ├── 형태소 분석
     ├── 수어 어순 변환
     └── ISP 코드 생성
     │
     ▼
ISP 코드: [ISP 표기]
     │
     ▼
수어 아바타 렌더링
```

#### TypeScript API
```typescript
import { WiaAAC } from 'wia-aac-standard';
import { ISPConverter } from 'wia-aac-standard/integration';

const aac = new WiaAAC();
const isp = new ISPConverter({
  language: 'ko',      // 입력 언어
  targetSign: 'KSL',   // 한국수어
  includeNMS: true     // 비수지 신호 포함
});

// AAC 텍스트 완성 이벤트
aac.on('text', async (text) => {
  // ISP 변환
  const ispCode = await isp.convert(text.value);
  console.log(ispCode);
  // {
  //   text: "안녕하세요",
  //   isp: [...],
  //   gloss: ["HELLO"],
  //   avatar_url: "https://..."
  // }
  
  // 수어 아바타 표시
  await isp.renderAvatar(ispCode, targetElement);
});
```

#### Python API
```python
from wia_aac import WiaAAC
from wia_aac.integration import ISPConverter

aac = WiaAAC()
isp = ISPConverter(language='ko', target_sign='KSL')

@aac.on('text')
async def on_text(text):
    isp_code = await isp.convert(text.value)
    print(isp_code)
```

---

### 2. WIA Braille 통합 (텍스트 → 점자)

#### 변환 흐름
```
AAC 텍스트: "안녕하세요"
     │
     ▼
Braille Converter
     │
     ├── 언어 감지
     ├── 점자 규칙 적용
     └── 유니코드 점자 생성
     │
     ▼
점자: ⠤⠒⠇⠱⠤⠒⠇⠕
     │
     ▼
점자 디스플레이 / 햅틱 출력
```

#### TypeScript API
```typescript
import { WiaAAC } from 'wia-aac-standard';
import { BrailleConverter } from 'wia-aac-standard/integration';

const aac = new WiaAAC();
const braille = new BrailleConverter({
  language: 'ko',
  grade: 2,              // 약자 사용
  standard: 'wia-braille' // WIA Braille 표준
});

aac.on('text', async (text) => {
  // 점자 변환
  const result = await braille.convert(text.value);
  console.log(result);
  // {
  //   text: "안녕하세요",
  //   braille: "⠤⠒⠇⠱⠤⠒⠇⠕",
  //   cells: [0x2524, 0x2512, ...],
  //   language: "ko"
  // }
  
  // 점자 디스플레이로 전송
  await braille.sendToDisplay(result);
  
  // 햅틱 출력 (스마트폰)
  await braille.hapticOutput(result);
});
```

---

### 3. WIA Talk 통합 (실시간 소통)

#### 통신 흐름
```
AAC 사용자 A                        상대방 B (농인)
     │                                   │
[센서 입력]                              │
     │                                   │
     ▼                                   │
"안녕하세요"                             │
     │                                   │
     ├────── WIA Talk ─────────────────→│
     │       (WebSocket)                 │
     │                                   ▼
     │                            [ISP 수신]
     │                                   │
     │                            [아바타 표시]
     │                                   │
     │←───── WIA Talk ──────────────────┤
     │       (상대 응답)                 │
     ▼                                   │
[TTS 출력]                               │
"네, 반갑습니다"                         │
```

#### TypeScript API
```typescript
import { WiaAAC } from 'wia-aac-standard';
import { WiaTalkClient } from 'wia-aac-standard/integration';

const aac = new WiaAAC();
const talk = new WiaTalkClient({
  userId: 'user@wia.family',
  serverUrl: 'wss://talk.wia.live'
});

// WIA Talk 연결
await talk.connect();

// AAC 텍스트 → WIA Talk 전송
aac.on('text', async (text) => {
  await talk.send({
    type: 'message',
    text: text.value,
    format: ['text', 'isp', 'braille'], // 다중 형식 전송
    to: 'recipient@wia.family'
  });
});

// WIA Talk 메시지 수신
talk.on('message', async (msg) => {
  // 텍스트 표시
  displayMessage(msg.text);
  
  // TTS 출력 (AAC 사용자용)
  await aac.speak(msg.text);
});
```

---

### 4. 통합 데모 애플리케이션

#### 데모 구조
```
/examples/integration-demo/
├── index.html           # 메인 데모 페이지
├── demo.ts              # TypeScript 데모
├── demo.py              # Python 데모
├── components/
│   ├── AACInput.ts      # AAC 입력 컴포넌트
│   ├── ISPAvatar.ts     # 수어 아바타 컴포넌트
│   ├── BrailleDisplay.ts # 점자 표시 컴포넌트
│   └── TalkChat.ts      # WIA Talk 채팅 컴포넌트
└── README.md
```

#### 데모 시나리오
```
1. 시뮬레이션 센서로 텍스트 입력
2. 입력된 텍스트 표시
3. ISP 변환 → 수어 아바타 표시
4. Braille 변환 → 점자 표시
5. WIA Talk 전송 시뮬레이션
6. TTS 출력
```

---

## 📁 산출물 목록

Phase 4 완료 시 다음 파일을 생성해야 합니다:

### 1. 조사 문서
```
/spec/RESEARCH-PHASE-4.md
```

### 2. 표준 스펙 문서
```
/spec/PHASE-4-ECOSYSTEM-INTEGRATION.md

내용:
1. 개요 (Overview)
2. WIA 생태계 구조
3. ISP 통합
   - 변환 알고리즘
   - API 인터페이스
   - 아바타 렌더링
4. WIA Braille 통합
   - 변환 규칙
   - 점자 디스플레이 연동
   - 햅틱 출력
5. WIA Talk 통합
   - 프로토콜
   - 메시지 형식
   - 실시간 통신
6. 통합 아키텍처
7. 예제
8. 참고문헌
```

### 3. 통합 모듈 (TypeScript)
```
/api/typescript/src/integration/
├── index.ts
├── ISPConverter.ts
├── BrailleConverter.ts
├── WiaTalkClient.ts
├── UnifiedOutput.ts      # 통합 출력 관리
└── types.ts
```

### 4. 통합 모듈 (Python)
```
/api/python/wia_aac/integration/
├── __init__.py
├── isp_converter.py
├── braille_converter.py
├── wia_talk_client.py
├── unified_output.py
└── types.py
```

### 5. 통합 데모
```
/examples/integration-demo/
├── index.html
├── demo.ts
├── demo.py
├── styles.css
├── components/
│   ├── AACInput.ts
│   ├── ISPAvatar.ts
│   ├── BrailleDisplay.ts
│   └── TalkChat.ts
└── README.md
```

### 6. 테스트
```
/api/typescript/tests/integration/
├── isp-converter.test.ts
├── braille-converter.test.ts
└── wia-talk-client.test.ts

/api/python/tests/integration/
├── test_isp_converter.py
├── test_braille_converter.py
└── test_wia_talk_client.py
```

---

## ✅ 완료 체크리스트

Phase 4 완료 전 확인:

```
□ WIA 생태계 (ISP, Braille, Talk) 조사 완료
□ /spec/RESEARCH-PHASE-4.md 작성 완료
□ /spec/PHASE-4-ECOSYSTEM-INTEGRATION.md 작성 완료
□ ISPConverter 구현 완료 (TS + Python)
□ BrailleConverter 구현 완료 (TS + Python)
□ WiaTalkClient 구현 완료 (TS + Python)
□ 통합 데모 작성 완료
□ Phase 1, 2, 3과 통합 테스트 완료
□ README 업데이트 (Phase 4 완료 표시)
□ 전체 WIA AAC Standard v1.0.0 완성!
```

---

## 🔄 작업 순서

```
1. WIA 생태계 (ISP, Braille, Talk) 조사
   ↓
2. /spec/RESEARCH-PHASE-4.md 작성
   ↓
3. 통합 아키텍처 설계
   ↓
4. /spec/PHASE-4-ECOSYSTEM-INTEGRATION.md 작성
   ↓
5. ISPConverter 구현
   ↓
6. BrailleConverter 구현
   ↓
7. WiaTalkClient 구현
   ↓
8. 통합 데모 작성
   ↓
9. 전체 통합 테스트
   ↓
10. WIA AAC Standard v1.0.0 완성! 🎉
```

---

## ⚠️ 주의사항

### DO (해야 할 것)

```
✅ 실제 WIA 표준 문서 참조 (wia.live)
✅ Phase 1-3 API와 완벽 호환
✅ 비동기 처리 (async/await)
✅ 에러 처리 및 폴백
✅ 오프라인 모드 지원 (기본 변환)
✅ 데모는 브라우저에서 실행 가능하게
```

### DON'T (하지 말 것)

```
❌ 외부 API 의존성 하드코딩
❌ 동기 블로킹 호출
❌ 에러 무시
❌ 테스트 없이 구현
❌ Phase 1-3과 불일치
```

---

## 📊 전체 Phase 연결

```
Phase 1 (Signal Format):
센서 → JSON 신호

Phase 2 (API Interface):
JSON 신호 → API 처리 → 텍스트

Phase 3 (Communication Protocol):
물리 연결 → 바이트 → JSON

Phase 4 (Ecosystem Integration):
텍스트 → ISP/Braille/Talk → 모든 사람과 소통!

┌─────────────────────────────────────────────────┐
│              WIA AAC Standard v1.0.0            │
│                                                 │
│  센서 → 신호 → API → 프로토콜 → 생태계 연동    │
│                                                 │
│  Phase 1 + Phase 2 + Phase 3 + Phase 4 = 완성! │
└─────────────────────────────────────────────────┘
```

---

## 🎯 최종 목표

```
ALS 환자가 눈으로 글자를 선택하면:

1. Eye Tracker → Phase 1 Signal
2. Signal → Phase 2 API → 텍스트 "안녕하세요"
3. 텍스트 → Phase 3 Protocol → 기기 전송
4. 텍스트 → Phase 4 Integration:
   ├── → ISP → 수어 아바타 → 농인이 봄
   ├── → Braille → 점자 → 맹인이 읽음
   └── → TTS → 음성 → 비장애인이 들음

= 한 번의 입력으로 모든 사람과 소통!

이것이 WIA AAC Standard의 완성!
```

---

## 🚀 작업 시작

이제 Phase 4 작업을 시작하세요.

첫 번째 단계: **WIA 생태계 조사**

```
1. https://wia.live/isp 방문하여 ISP 구조 파악
2. https://wia.live/wia-braille 방문하여 점자 변환 방식 파악
3. https://api.wia.live 방문하여 API 구조 파악
```

**이것이 마지막 Phase입니다!**

WIA AAC Standard v1.0.0 완성을 향해! 🔥

---

<div align="center">

**Phase 4 of 4**

WIA Ecosystem Integration

🤟 **弘益人間** 🤟

*널리 인간을 이롭게*

</div>
