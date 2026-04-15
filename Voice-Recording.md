# 음성 녹음

## 개요

음성 녹음 기능은 `RecordingContext`로 전역 상태를 관리합니다.  
`RecordingProvider`가 `App.tsx` 최상위를 감싸고 있어 어느 페이지에서도 녹음 상태에 접근할 수 있습니다.

---

## 녹음 흐름

```
toggleRecording() 호출 (홈 화면 마이크 버튼)
  │
  ├─ [녹음 시작]
  │    └─ getUserMedia({ audio: true })
  │    └─ MediaRecorder 생성 (audio/webm)
  │    └─ 1초마다 recordingSeconds 증가
  │
  └─ [녹음 종료]
       └─ MediaRecorder.stop()
       └─ Blob 생성: new Blob(chunks, { type: 'audio/webm' })
       └─ showSaveModal: true

[저장 확인 모달]
  ├─ "취소" → audioBlobRef 초기화
  └─ "저장" → showContractModal: true

[계약서 연결 모달]
  ├─ 계약서 선택
  │    └─ uploadVoiceRecordWithContract(contractId, blob, duration)
  │    └─ POST /contracts/{id}/voice-records
  └─ "연결 없이 저장"
       └─ uploadVoiceRecord(blob, duration)
       └─ POST /voice-records
```

---

## 마이크 권한

앱 진입 시 자동으로 마이크 권한을 요청합니다.

```typescript
// 권한 상태: 'unknown' | 'granted' | 'denied'
const { micPermission } = useRecording();
```

권한이 `denied`인 경우 녹음 시도 시 브라우저 설정 안내 알림이 표시됩니다.

---

## useRecording 훅

```typescript
import { useRecording } from '../contexts/RecordingContext';

const {
  isRecording,          // 현재 녹음 중 여부
  recordingSeconds,     // 녹음 경과 시간 (초)
  finalSeconds,         // 최종 녹음 시간 (종료 후)
  toggleRecording,      // 녹음 시작/종료 토글
  formatSeconds,        // 초 → "MM:SS" 변환
} = useRecording();
```

---

## 녹음 목록 페이지 (`/recordings`)

- `GET /voice-records` 로 목록 조회
- 각 항목 클릭 시 바텀시트에서 상세 정보 표시
- 삭제: `DELETE /voice-records/{id}`
- `duration`(초)은 자동으로 `MM:SS` 형식으로 변환하여 표시

---

## 녹음 파일 형식

| 항목 | 내용 |
|------|------|
| 포맷 | audio/webm |
| 파일명 | recording.webm |
| 전송 방식 | multipart/form-data |
| duration 단위 | 초 (number) |
