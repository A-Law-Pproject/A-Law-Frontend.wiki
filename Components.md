# 주요 컴포넌트

## ContractCarousel

**경로**: `src/pages/contract/ContractCarousel.tsx`  
**라우트**: `/contract/view`

계약서 분석 결과를 3개의 탭으로 보여주는 메인 화면입니다.  
`location.state`로 OCR 결과와 jobId를 수신하고, 백그라운드에서 SSE 구독을 시작합니다.

### location.state 구조

```typescript
{
  contractId: number,
  capturedImageData: string,  // data URL
  ocrText: string,
  ocrWords: OcrWord[],
  jobId: string               // SSE 구독용
}
```

### 탭 구성

| 탭 인덱스 | 컴포넌트 | 데이터 의존성 |
|---------|---------|-------------|
| 0 | ContractOriginalPage | ocrText, ocrWords, capturedImageData |
| 1 | ClauseSummaryPage | summaryData (SSE 수신) |
| 2 | RiskAnalysisPage | riskData (SSE 수신) |

---

## ChatbotPanel

**경로**: `src/pages/contract/ChatbotPanel.tsx`

SSE 스트리밍 기반 AI 챗봇 패널입니다.  
대화 기록은 `localStorage`(`contract_chat_history_v2`)에 자동 저장됩니다.

### Props

```typescript
interface ChatbotPanelProps {
  contractId?: number;  // 없으면 일반 상담 모드
  onClose: () => void;
}
```

### 메시지 형식

```typescript
interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}
```

---

## ContractOverlay

**경로**: `src/components/ContractOverlay.tsx`

원문 탭에서 텍스트를 드래그하면 하단에서 올라오는 바텀시트입니다.  
선택한 문구에 대해 쉬운 말 설명을 보여줍니다.

### Props

```typescript
interface ContractOverlayProps {
  contractId: number;
  selectedText: string;
  onClose: () => void;
}
```

---

## BottomNav

**경로**: `src/components/BottomNav.tsx`

3개 탭(홈, 계약서, 마이페이지)을 가진 하단 네비게이션 바입니다.  
`/`, `/mycontracts`, `/mypage` 경로에서만 렌더링됩니다.

---

## RecordingContext

**경로**: `src/contexts/RecordingContext.tsx`

음성 녹음 관련 전역 상태를 관리합니다. `App.tsx`의 최상위에서 `RecordingProvider`로 감싸져 있습니다.

### 제공하는 값

```typescript
interface RecordingContextValue {
  isRecording: boolean;
  recordingSeconds: number;      // 녹음 중 경과 시간
  finalSeconds: number;          // 녹음 종료 후 최종 시간
  micPermission: 'unknown' | 'granted' | 'denied';
  showSaveModal: boolean;
  showContractModal: boolean;
  audioBlobRef: RefObject<Blob | null>;
  savedContractId: number | null;
  toggleRecording: () => void;
  handleSaveConfirm: () => void;
  handleSaveCancel: () => void;
  handleContractSelect: (contractId: number) => Promise<void>;
  handleContractSkip: () => Promise<void>;
  formatSeconds: (sec: number) => string;
  setSavedContractId: (id: number | null) => void;
}
```

### 사용 예시

```typescript
import { useRecording } from '../contexts/RecordingContext';

const MyComponent = () => {
  const { isRecording, toggleRecording, recordingSeconds, formatSeconds } = useRecording();

  return (
    <button onClick={toggleRecording}>
      {isRecording ? formatSeconds(recordingSeconds) : '녹음 시작'}
    </button>
  );
};
```
