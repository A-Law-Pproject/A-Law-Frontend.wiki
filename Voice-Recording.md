# Voice Recording

## Overview

Voice recording state is managed globally via `RecordingContext`.  
`RecordingProvider` wraps the entire app in `App.tsx`, making recording state accessible from any page.

---

## Recording Flow

```
toggleRecording() called (microphone button on home screen)
  │
  ├─ [Start Recording]
  │    └─ getUserMedia({ audio: true })
  │    └─ Create MediaRecorder (audio/webm)
  │    └─ Increment recordingSeconds every second
  │
  └─ [Stop Recording]
       └─ MediaRecorder.stop()
       └─ Create Blob: new Blob(chunks, { type: 'audio/webm' })
       └─ showSaveModal: true

[Save Confirmation Modal]
  ├─ "Cancel" → clear audioBlobRef
  └─ "Save" → showContractModal: true

[Contract Link Modal]
  ├─ Select a contract
  │    └─ uploadVoiceRecordWithContract(contractId, blob, duration)
  │    └─ POST /contracts/{id}/voice-records
  └─ "Save without linking"
       └─ uploadVoiceRecord(blob, duration)
       └─ POST /voice-records
```

---

## Microphone Permission

Microphone permission is requested automatically when the app first loads.

```typescript
const { micPermission } = useRecording();
// 'unknown' | 'granted' | 'denied'
```

If permission is `denied`, an alert prompting the user to update browser settings is shown when recording is attempted.

---

## useRecording Hook

```typescript
import { useRecording } from '../contexts/RecordingContext';

const {
  isRecording,          // whether recording is in progress
  recordingSeconds,     // elapsed recording time (seconds)
  finalSeconds,         // total duration after stop
  toggleRecording,      // start / stop toggle
  formatSeconds,        // converts seconds → "MM:SS"
} = useRecording();
```

---

## Recordings Page (`/recordings`)

- Fetches list via `GET /voice-records`
- Tap an item to open a bottom sheet with details
- Delete via `DELETE /voice-records/{id}`
- `duration` (seconds) is automatically formatted to `MM:SS` for display

---

## Recording File Format

| Property | Value |
|----------|-------|
| Format | audio/webm |
| Filename | recording.webm |
| Transfer | multipart/form-data |
| Duration unit | seconds (number) |
