# Components

## ContractCarousel

**Path**: `src/pages/contract/ContractCarousel.tsx`  
**Route**: `/contract/view`

The main analysis result screen showing contract data across 3 swipeable tabs.  
Receives OCR results and a `jobId` via `location.state`, then starts an SSE subscription in the background.

### location.state Shape

```typescript
{
  contractId: number,
  capturedImageData: string,  // data URL
  ocrText: string,
  ocrWords: OcrWord[],
  jobId: string               // used for SSE subscription
}
```

### Tab Layout

| Tab Index | Component | Data Dependency |
|-----------|-----------|----------------|
| 0 | ContractOriginalPage | ocrText, ocrWords, capturedImageData |
| 1 | ClauseSummaryPage | summaryData (received via SSE) |
| 2 | RiskAnalysisPage | riskData (received via SSE) |

---

## ChatbotPanel

**Path**: `src/pages/contract/ChatbotPanel.tsx`

SSE streaming-based AI chatbot panel.  
Conversation history is automatically saved to `localStorage` under the key `contract_chat_history_v2`.

### Props

```typescript
interface ChatbotPanelProps {
  contractId?: number;  // if omitted, runs in general consultation mode
  onClose: () => void;
}
```

### Message Shape

```typescript
interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}
```

---

## ContractOverlay

**Path**: `src/components/ContractOverlay.tsx`

A bottom sheet that slides up when the user drags to select text in the Original tab.  
Displays a plain-language AI explanation for the selected clause.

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

**Path**: `src/components/BottomNav.tsx`

Bottom navigation bar with 3 tabs: Home, Contracts, and My Page.  
Only rendered on `/`, `/mycontracts`, and `/mypage`.

---

## RecordingContext

**Path**: `src/contexts/RecordingContext.tsx`

Manages all global state for voice recording. Wrapped by `RecordingProvider` at the top level in `App.tsx`.

### Provided Values

```typescript
interface RecordingContextValue {
  isRecording: boolean;
  recordingSeconds: number;      // elapsed time while recording
  finalSeconds: number;          // total duration after stop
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

### Usage Example

```typescript
import { useRecording } from '../contexts/RecordingContext';

const MyComponent = () => {
  const { isRecording, toggleRecording, recordingSeconds, formatSeconds } = useRecording();

  return (
    <button onClick={toggleRecording}>
      {isRecording ? formatSeconds(recordingSeconds) : 'Start Recording'}
    </button>
  );
};
```
