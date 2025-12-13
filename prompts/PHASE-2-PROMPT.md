# Phase 2: API Interface Standard
## Claude Code 작업 프롬프트

---

**Phase**: 2 of 4  
**목표**: 소프트웨어 개발자를 위한 표준 API 인터페이스 정의  
**난이도**: ★★★★☆  
**예상 작업량**: 스펙 문서 1개 + TypeScript/Python SDK + 예제 코드

---

## 🎯 Phase 2 목표

### 핵심 질문
```
"Phase 1에서 센서 신호 형식을 표준화했다.
 이제 소프트웨어 개발자가 이 신호를 어떻게 처리할까?

 표준 API 인터페이스를 정의하면,
 어떤 AAC 소프트웨어든 동일한 방식으로 센서를 사용할 수 있다."
```

### 목표
```
AAC 소프트웨어 개발자를 위한 표준 API 인터페이스를 정의한다.

- 센서 연결/해제
- 입력 이벤트 수신
- 글자/단어 선택
- 텍스트 출력
- WIA 생태계 연동 (ISP, Braille, Talk)
```

---

## 📋 사전 조사 (웹서치 필수)

### 1단계: 기존 AAC SDK/API 조사

| SDK/API | 조사 대상 | 웹서치 키워드 |
|---------|----------|--------------|
| **Tobii SDK** | Eye Tracking API | "Tobii SDK API reference documentation" |
| **OpenBCI** | BCI API | "OpenBCI JavaScript Python API" |
| **Intel ACAT** | 소스 코드 구조 | "Intel ACAT GitHub source structure" |
| **Web Speech API** | 음성 인식 API | "W3C Web Speech API specification" |
| **Web Bluetooth API** | BLE 연결 API | "Web Bluetooth API specification" |

### 2단계: 글로벌 API 설계 패턴 조사

| 패턴 | 조사 내용 | 참고 |
|------|----------|------|
| **Event-Driven** | 이벤트 기반 설계 | Node.js EventEmitter |
| **Observer Pattern** | 옵저버 패턴 | RxJS Observable |
| **Promise/Async** | 비동기 처리 | JavaScript Promise |
| **RESTful** | HTTP API | OpenAPI/Swagger |
| **WebSocket** | 실시간 통신 | Socket.IO |

### 3단계: 조사 결과 정리

조사 후 `/spec/RESEARCH-PHASE-2.md`에 정리

---

## 🏗️ API 설계

### 핵심 인터페이스 (제안)

#### 1. WiaAAC 메인 클래스

```typescript
// TypeScript
import { WiaAAC, SensorType, Signal } from 'wia-aac-standard';

// 인스턴스 생성
const aac = new WiaAAC({
  debug: false,
  locale: 'ko-KR'
});

// 센서 연결
await aac.connect({
  type: SensorType.EYE_TRACKER,
  device: 'tobii-5',
  config: {
    samplingRate: 60,
    calibration: true
  }
});

// 연결 상태 확인
console.log(aac.isConnected); // true
console.log(aac.sensorInfo);  // { type, device, firmware, ... }
```

#### 2. 이벤트 리스너

```typescript
// 신호 수신 (Phase 1 포맷)
aac.on('signal', (signal: Signal) => {
  console.log(signal.type);       // 'eye_tracker'
  console.log(signal.data.gaze);  // { x: 0.45, y: 0.32 }
});

// 선택 이벤트 (글자/버튼 선택됨)
aac.on('selection', (selection: Selection) => {
  console.log(selection.target);  // 'key_A'
  console.log(selection.char);    // 'A'
  console.log(selection.method);  // 'dwell' | 'click' | 'blink'
});

// 텍스트 완성 이벤트
aac.on('text', (text: TextOutput) => {
  console.log(text.value);        // '안녕하세요'
  console.log(text.confirmed);    // true
});

// 에러 이벤트
aac.on('error', (error: AACError) => {
  console.error(error.code, error.message);
});
```

#### 3. 글자 선택 인터페이스

```typescript
// 키보드 레이아웃 설정
aac.setKeyboard({
  layout: 'qwerty',       // 'qwerty' | 'abc' | 'frequency' | 'custom'
  language: 'ko',
  prediction: true,       // 단어 예측
  scanning: false         // 스캐닝 모드
});

// 선택 방식 설정
aac.setSelectionMethod({
  method: 'dwell',        // 'dwell' | 'click' | 'blink' | 'switch'
  dwellTime: 800,         // ms (dwell 방식일 때)
  confirmSound: true
});

// 현재 입력 버퍼
console.log(aac.buffer);  // '안녕하세'
aac.backspace();          // 마지막 글자 삭제
aac.clear();              // 버퍼 비우기
aac.confirm();            // 텍스트 확정 → 'text' 이벤트 발생
```

#### 4. WIA 생태계 연동

```typescript
// TTS (음성 출력)
await aac.speak('안녕하세요', {
  voice: 'ko-KR-Wavenet-A',
  rate: 1.0
});

// ISP 변환 (수어 코드)
const isp = await aac.toISP('안녕하세요');
console.log(isp); // ISP 코드

// WIA Braille 변환
const braille = await aac.toBraille('안녕하세요');
console.log(braille); // 점자 유니코드

// WIA Talk 전송
await aac.sendToWiaTalk({
  text: '안녕하세요',
  recipient: 'user@wia.family'
});
```

#### 5. 센서 어댑터 인터페이스

```typescript
// 커스텀 센서 어댑터 구현
class MyCustomSensorAdapter implements SensorAdapter {
  type = SensorType.CUSTOM;
  name = 'my-custom-sensor';
  
  async connect(config: SensorConfig): Promise<void> {
    // 연결 로직
  }
  
  async disconnect(): Promise<void> {
    // 해제 로직
  }
  
  onSignal(callback: (signal: Signal) => void): void {
    // 신호 수신 로직
  }
}

// 커스텀 어댑터 등록
aac.registerAdapter(new MyCustomSensorAdapter());
```

---

## 📁 산출물 목록

Phase 2 완료 시 다음 파일을 생성해야 합니다:

### 1. 조사 문서
```
/spec/RESEARCH-PHASE-2.md
```

### 2. 표준 스펙 문서
```
/spec/PHASE-2-API-INTERFACE.md

내용:
1. 개요 (Overview)
2. 용어 정의 (Terminology)
3. 아키텍처 (Architecture)
4. 핵심 인터페이스 (Core Interfaces)
   - WiaAAC Class
   - Event System
   - Selection Interface
   - Output Interface
5. 센서 어댑터 (Sensor Adapters)
6. WIA 생태계 연동 (Ecosystem Integration)
7. 에러 처리 (Error Handling)
8. 예제 (Examples)
9. 참고문헌 (References)
```

### 3. TypeScript SDK
```
/api/core/
├── index.ts
├── WiaAAC.ts
├── types.ts
├── events.ts
├── keyboard.ts
├── selection.ts
└── integration.ts

/api/adapters/
├── index.ts
├── SensorAdapter.ts
├── EyeTrackerAdapter.ts
├── SwitchAdapter.ts
├── MuscleSensorAdapter.ts
├── BrainInterfaceAdapter.ts
├── BreathAdapter.ts
└── HeadMovementAdapter.ts

/api/converters/
├── index.ts
├── ISPConverter.ts
├── BrailleConverter.ts
└── TTSEngine.ts
```

### 4. Python SDK
```
/api/python/
├── __init__.py
├── wia_aac.py
├── types.py
├── events.py
├── adapters/
│   ├── __init__.py
│   ├── base.py
│   ├── eye_tracker.py
│   ├── switch.py
│   └── ...
└── converters/
    ├── __init__.py
    ├── isp.py
    └── braille.py
```

### 5. 예제 코드
```
/examples/api-usage/
├── basic-usage.ts
├── basic-usage.py
├── custom-adapter.ts
├── wia-integration.ts
└── README.md
```

### 6. API 문서 (선택)
```
/docs/api/
├── index.html (OpenAPI/Swagger UI)
└── openapi.yaml
```

---

## ✅ 완료 체크리스트

Phase 2 완료 전 확인:

```
□ 웹서치로 기존 AAC SDK/API 조사 완료
□ /spec/RESEARCH-PHASE-2.md 작성 완료
□ /spec/PHASE-2-API-INTERFACE.md 작성 완료
□ TypeScript SDK 구현 완료
□ Python SDK 구현 완료
□ 예제 코드 작성 완료
□ Phase 1 Signal Format과 호환 확인
□ 타입 정의 완료 (TypeScript, Python typing)
□ README 업데이트 (Phase 2 완료 표시)
```

---

## 🔄 작업 순서

```
1. 웹서치로 기존 SDK/API 조사
   ↓
2. /spec/RESEARCH-PHASE-2.md 작성
   ↓
3. API 아키텍처 설계
   ↓
4. /spec/PHASE-2-API-INTERFACE.md 작성
   ↓
5. TypeScript SDK 구현
   ↓
6. Python SDK 구현
   ↓
7. 예제 코드 작성
   ↓
8. Phase 1과 통합 테스트
   ↓
9. 완료 체크리스트 확인
   ↓
10. Phase 3 시작 가능
```

---

## ⚠️ 주의사항

### DO (해야 할 것)

```
✅ Phase 1 Signal Format과 완벽 호환
✅ 이벤트 기반 비동기 설계
✅ TypeScript strict mode
✅ Python type hints 사용
✅ 에러 처리 포함
✅ WIA 생태계 연동 API 포함
```

### DON'T (하지 말 것)

```
❌ Phase 1 포맷과 불일치
❌ 동기 블로킹 API
❌ any 타입 남용
❌ 에러 무시
❌ 하드코딩된 설정값
```

---

## 📊 Phase 1 → Phase 2 연결

```
Phase 1 (Signal Format):
센서 → JSON 신호 → 표준 형식

Phase 2 (API Interface):
표준 형식 → API 처리 → 이벤트 → 애플리케이션

연결점:
- Phase 2 API는 Phase 1 Signal 타입을 그대로 사용
- /spec/schemas/*.schema.json을 TypeScript/Python 타입으로 변환
```

---

## 🚀 작업 시작

이제 Phase 2 작업을 시작하세요.

첫 번째 단계: **웹서치로 Tobii SDK API 구조 조사**

```
검색 키워드: "Tobii SDK API reference C# JavaScript"
```

화이팅! 🤟

---

<div align="center">

**Phase 2 of 4**

API Interface Standard

</div>
