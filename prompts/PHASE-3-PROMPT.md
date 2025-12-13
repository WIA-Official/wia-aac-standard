# Phase 3: Communication Protocol
## Claude Code 작업 프롬프트

---

**Phase**: 3 of 4  
**목표**: AAC 센서와 소프트웨어 간 통신 프로토콜 표준화  
**난이도**: ★★★★★  
**예상 작업량**: 스펙 문서 1개 + 프로토콜 정의 + 레퍼런스 구현

---

## 🎯 Phase 3 목표

### 핵심 질문
```
"Phase 1에서 데이터 형식을, Phase 2에서 API를 정의했다.
 이제 센서와 소프트웨어가 어떻게 '물리적으로' 통신할까?

 Bluetooth? USB? WiFi?
 각 통신 방식의 표준 프로토콜을 정의하면,
 어떤 센서든 어떤 기기와도 연결할 수 있다."
```

### 목표
```
AAC 센서와 호스트 디바이스 간 통신 프로토콜 표준화

- Bluetooth Low Energy (BLE) GATT Profile
- USB HID Report Descriptor
- WiFi/TCP WebSocket Protocol
- Serial (Legacy) Protocol
```

---

## 📋 사전 조사 (웹서치 필수)

### 1단계: 기존 통신 프로토콜 조사

| 프로토콜 | 조사 대상 | 웹서치 키워드 |
|----------|----------|--------------|
| **Bluetooth LE** | GATT Profile 구조 | "Bluetooth GATT profile specification" |
| **BLE HID** | HID over GATT | "Bluetooth HID over GATT HOGP specification" |
| **USB HID** | Report Descriptor | "USB HID report descriptor specification" |
| **WebSocket** | 실시간 통신 | "WebSocket protocol RFC 6455" |
| **Serial** | UART 통신 | "serial communication protocol format" |

### 2단계: 기존 AAC/보조기기 통신 조사

| 기기/표준 | 조사 내용 | 웹서치 키워드 |
|----------|----------|--------------|
| **Tobii Eye Tracker** | 연결 방식 | "Tobii eye tracker connection protocol USB" |
| **AbleNet Switch** | 통신 방식 | "AbleNet switch interface protocol" |
| **OpenBCI** | BLE 프로토콜 | "OpenBCI Bluetooth protocol Ganglion" |
| **NeuroSky** | 통신 규격 | "NeuroSky MindWave protocol specification" |
| **ASHA** | 보청기 BLE | "Audio Streaming for Hearing Aids ASHA protocol" |

### 3단계: 조사 결과 정리

조사 후 `/spec/RESEARCH-PHASE-3.md`에 정리

---

## 🏗️ 프로토콜 설계

### 1. Bluetooth Low Energy (BLE) GATT Profile

#### Service UUID
```
WIA AAC Service: 0000AAC0-0000-1000-8000-00805F9B34FB
```

#### Characteristics

| Characteristic | UUID | Properties | 설명 |
|----------------|------|------------|------|
| **Signal** | AAC1 | Notify | 센서 신호 스트림 (Phase 1 형식) |
| **Control** | AAC2 | Write | 제어 명령 |
| **Config** | AAC3 | Read/Write | 설정 값 |
| **Status** | AAC4 | Read/Notify | 연결 상태, 배터리 등 |
| **Device Info** | AAC5 | Read | 기기 정보 |

#### Signal Characteristic (AAC1) 데이터 형식
```
Byte 0:     Message Type (0x01 = Signal)
Byte 1:     Sensor Type (0x01=Eye, 0x02=Switch, ...)
Byte 2-3:   Sequence Number (uint16, little-endian)
Byte 4-7:   Timestamp (uint32, milliseconds)
Byte 8-19:  Data (sensor-specific, 12 bytes max)
Byte 20:    Confidence (0-100)
Byte 21:    Checksum (XOR of bytes 0-20)

Total: 22 bytes (fits in single BLE packet)
```

#### Sensor Type 코드
```
0x01: Eye Tracker
0x02: Switch
0x03: Muscle Sensor (EMG)
0x04: Brain Interface (BCI)
0x05: Breath (Sip-and-Puff)
0x06: Head Movement
0x07-0xFE: Reserved
0xFF: Custom
```

#### Control Commands (AAC2)
```
0x01: Start Streaming
0x02: Stop Streaming
0x03: Calibrate
0x04: Reset
0x05: Set Sampling Rate
0x06: Set Threshold
```

#### 연결 파라미터 권장값
```
Connection Interval: 7.5ms - 15ms (저지연)
Slave Latency: 0
Supervision Timeout: 2000ms
MTU: 최소 23, 권장 247
```

---

### 2. USB HID Report Descriptor

#### Report ID 구조
```
Report ID 1: Signal Report (Input)
Report ID 2: Control Report (Output)
Report ID 3: Config Report (Feature)
Report ID 4: Status Report (Input)
```

#### Signal Report (ID 1) - 64 bytes
```c
// USB HID Report Descriptor (pseudocode)
0x06, 0x00, 0xFF,  // Usage Page (Vendor Defined)
0x09, 0x01,        // Usage (Vendor Usage 1)
0xA1, 0x01,        // Collection (Application)

// Report ID 1: Signal
0x85, 0x01,        //   Report ID (1)
0x09, 0x01,        //   Usage (Signal)
0x15, 0x00,        //   Logical Minimum (0)
0x26, 0xFF, 0x00,  //   Logical Maximum (255)
0x75, 0x08,        //   Report Size (8 bits)
0x95, 0x40,        //   Report Count (64 bytes)
0x81, 0x02,        //   Input (Data, Variable, Absolute)

// ... (Control, Config, Status reports)

0xC0               // End Collection
```

#### Signal Report 데이터 형식
```
Byte 0:      Report ID (0x01)
Byte 1:      Sensor Type
Byte 2-3:    Sequence Number
Byte 4-7:    Timestamp (ms)
Byte 8-55:   Data (Phase 1 JSON compressed or binary)
Byte 56-63:  Reserved / Checksum
```

---

### 3. WiFi/TCP WebSocket Protocol

#### 엔드포인트
```
ws://[device-ip]:8080/wia-aac
wss://[device-ip]:8443/wia-aac (TLS)
```

#### 메시지 형식 (JSON)
```json
{
  "type": "signal",
  "version": "1.0.0",
  "timestamp": 1702468800000,
  "payload": {
    // Phase 1 Signal Format 그대로 사용
  }
}
```

#### 메시지 타입
```
signal:     센서 신호 (서버 → 클라이언트)
control:    제어 명령 (클라이언트 → 서버)
config:     설정 (양방향)
status:     상태 (서버 → 클라이언트)
error:      에러 (서버 → 클라이언트)
ping/pong:  연결 유지
```

#### 연결 핸드셰이크
```
1. 클라이언트 → 서버: WebSocket 연결 요청
2. 서버 → 클라이언트: 연결 수락 + 기기 정보
3. 클라이언트 → 서버: 설정 요청
4. 서버 → 클라이언트: 설정 응답
5. 클라이언트 → 서버: Start Streaming
6. 서버 → 클라이언트: Signal 스트림 시작
```

---

### 4. Serial (Legacy) Protocol

#### 기본 설정
```
Baud Rate: 115200 (기본), 9600-921600 지원
Data Bits: 8
Parity: None
Stop Bits: 1
Flow Control: None (또는 Hardware RTS/CTS)
```

#### 패킷 형식
```
Byte 0:      Start Byte (0xAA)
Byte 1:      Message Type
Byte 2:      Payload Length (N)
Byte 3-N+2:  Payload
Byte N+3:    Checksum (XOR)
Byte N+4:    End Byte (0x55)
```

#### 예시: Eye Tracker Signal
```
AA 01 0C [12 bytes payload] [checksum] 55
│  │  │   └─ gaze_x(2) + gaze_y(2) + fixation(1) + dwell(2) + confidence(1) + reserved(4)
│  │  └─ Payload Length: 12
│  └─ Message Type: Signal (0x01)
└─ Start Byte
```

---

## 📁 산출물 목록

Phase 3 완료 시 다음 파일을 생성해야 합니다:

### 1. 조사 문서
```
/spec/RESEARCH-PHASE-3.md
```

### 2. 표준 스펙 문서
```
/spec/PHASE-3-COMMUNICATION-PROTOCOL.md

내용:
1. 개요 (Overview)
2. 용어 정의 (Terminology)
3. 프로토콜 선택 가이드
4. Bluetooth LE GATT Profile
   - Service/Characteristic 정의
   - 데이터 형식
   - 연결 파라미터
5. USB HID Protocol
   - Report Descriptor
   - 데이터 형식
6. WebSocket Protocol
   - 메시지 형식
   - 핸드셰이크
7. Serial Protocol
   - 패킷 형식
   - 설정
8. 보안 고려사항
9. 예제
10. 참고문헌
```

### 3. 프로토콜 정의 파일
```
/spec/protocols/
├── ble-gatt-profile.md
├── ble-gatt-profile.json        (GATT 구조 JSON)
├── usb-hid-descriptor.md
├── usb-hid-descriptor.h         (C 헤더)
├── websocket-protocol.md
├── websocket-schema.json        (메시지 JSON Schema)
├── serial-protocol.md
└── serial-protocol.h            (C 헤더)
```

### 4. 레퍼런스 구현
```
/examples/protocols/
├── ble/
│   ├── README.md
│   ├── peripheral.py            (Python BLE 서버 예제)
│   └── central.ts               (TypeScript BLE 클라이언트)
├── usb/
│   ├── README.md
│   └── hid-device.c             (C USB HID 예제)
├── websocket/
│   ├── README.md
│   ├── server.py                (Python WebSocket 서버)
│   └── client.ts                (TypeScript 클라이언트)
└── serial/
    ├── README.md
    ├── device.py                (Python Serial 예제)
    └── host.ts                  (TypeScript 호스트)
```

### 5. 테스트 도구
```
/tools/
├── ble-scanner.py               (BLE 기기 스캔)
├── usb-hid-tester.py            (USB HID 테스트)
├── websocket-tester.html        (브라우저 WebSocket 테스트)
└── serial-monitor.py            (시리얼 모니터)
```

---

## ✅ 완료 체크리스트

Phase 3 완료 전 확인:

```
□ 웹서치로 BLE, USB HID, WebSocket, Serial 프로토콜 조사 완료
□ /spec/RESEARCH-PHASE-3.md 작성 완료
□ /spec/PHASE-3-COMMUNICATION-PROTOCOL.md 작성 완료
□ BLE GATT Profile 정의 완료
□ USB HID Report Descriptor 정의 완료
□ WebSocket 메시지 형식 정의 완료
□ Serial 패킷 형식 정의 완료
□ 레퍼런스 구현 작성 완료
□ Phase 1, 2와 호환 확인
□ README 업데이트 (Phase 3 완료 표시)
```

---

## 🔄 작업 순서

```
1. 웹서치로 통신 프로토콜 조사
   ↓
2. /spec/RESEARCH-PHASE-3.md 작성
   ↓
3. 각 프로토콜 설계
   ↓
4. /spec/PHASE-3-COMMUNICATION-PROTOCOL.md 작성
   ↓
5. 프로토콜 정의 파일 생성
   ↓
6. 레퍼런스 구현 작성
   ↓
7. 테스트 도구 작성
   ↓
8. Phase 1, 2와 통합 테스트
   ↓
9. 완료 체크리스트 확인
   ↓
10. Phase 4 시작 가능
```

---

## ⚠️ 주의사항

### DO (해야 할 것)

```
✅ 실제 BLE/USB/Serial 스펙 문서 참조
✅ 기존 보조기기 프로토콜 참고 (ASHA, HID)
✅ 저전력, 저지연 고려 (배터리 기기)
✅ Phase 1 Signal Format 그대로 전송 가능하도록
✅ Phase 2 API와 연동 가능하도록
✅ 에러 처리 및 재연결 로직 포함
```

### DON'T (하지 말 것)

```
❌ 비표준 UUID 사용 (BLE)
❌ 너무 큰 패킷 크기 (BLE MTU 초과)
❌ 보안 무시 (페어링, 암호화)
❌ 레거시 기기 무시 (Serial 지원 필요)
❌ 하드코딩된 값 (설정 가능해야 함)
```

---

## 📊 Phase 1 → 2 → 3 연결

```
Phase 1 (Signal Format):
센서 → JSON 신호

Phase 2 (API Interface):
JSON 신호 → API 처리 → 이벤트

Phase 3 (Communication Protocol):
물리 연결 → 바이트 스트림 → JSON 신호 → API
     │
     ├── BLE: 22 bytes compact → JSON 변환
     ├── USB: 64 bytes report → JSON 변환
     ├── WebSocket: JSON 그대로
     └── Serial: 패킷 → JSON 변환
```

---

## 🔗 참고 자료

| 자료 | URL |
|------|-----|
| Bluetooth GATT | https://www.bluetooth.com/specifications/gatt/ |
| USB HID | https://www.usb.org/hid |
| ASHA (보청기) | https://source.android.com/docs/core/connect/bluetooth/asha |
| WebSocket RFC | https://datatracker.ietf.org/doc/html/rfc6455 |
| OpenBCI Protocol | https://docs.openbci.com/Cyton/CytonDataFormat/ |

---

## 🚀 작업 시작

이제 Phase 3 작업을 시작하세요.

첫 번째 단계: **웹서치로 Bluetooth LE GATT Profile 구조 조사**

```
검색 키워드: "Bluetooth LE GATT profile custom service characteristic"
```

화이팅! 🤟

---

<div align="center">

**Phase 3 of 4**

Communication Protocol

</div>
