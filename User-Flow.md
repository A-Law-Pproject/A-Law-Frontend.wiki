# User Flow

## 1. Contract Scan & AI Analysis

When a user photographs a contract, the app automatically runs OCR → AI analysis → result display.

```
Home Screen
  └─ Tap "Scan My Contract"
       └─ /scan (select method)
            ├─ Camera → /camera
            │    └─ Capture → canvas 9:16 crop → generate data URL
            └─ Album
                 └─ file input → FileReader → generate data URL

            ↓ navigate('/loading', { capturedImageData })

/loading (ScanLoading)
  └─ Compress image (max 2000px, JPEG 0.85)
  └─ POST /contracts/ocr
       ├─ Success → navigate('/contract/view', { contractId, ocrText, ocrWords, jobId, capturedImageData })
       └─ Failure → navigate('/scan/failed')

/contract/view (ContractCarousel)
  └─ [Background] SSE subscription: GET /contracts/analysis/{jobId}/stream
       ├─ summary_result  → populate Summary tab
       ├─ analysis_result → populate Risk Analysis tab
       └─ analysis_complete → close EventSource

  └─ 3-tab carousel (swipe or tap)
       ├─ [Tab 0] Original Text
       │    ├─ Captured image + OCR word overlay
       │    └─ Text drag selection → ContractOverlay
       │         └─ POST /contracts/{id}/easy-explanation → plain language explanation
       ├─ [Tab 1] Summary (skeleton while waiting for SSE)
       │    └─ Title, summary text, key terms
       └─ [Tab 2] Risk Analysis (skeleton while waiting for SSE)
            └─ Clause list with risk / caution / safe levels
                 └─ Tap clause → expand analysis reason

  └─ Tap "Save"
       └─ navigate('/contract/save', { contractId })

/contract/save
  └─ Enter document title + set importance
  └─ Save → /contract/saved
```

---

## 2. Voice Recording & Upload

```
Home Screen (microphone button)
  └─ toggleRecording()
  └─ getUserMedia() → start MediaRecorder (WebM)
  └─ Recording: elapsed time displayed on button

Tap microphone again
  └─ stopRecording() → create Blob

[Save Confirmation Modal]
  ├─ "Cancel" → discard recording
  └─ "Save"
       └─ [Contract Link Modal]
            ├─ Select a contract → POST /contracts/{id}/voice-records
            └─ "Save without linking" → POST /voice-records
       └─ Toast notification displayed
```

---

## 3. Chatbot Consultation

```
Home screen or contract analysis screen
  └─ Tap chatbot button → open ChatbotPanel
  └─ Restore previous conversation from localStorage

Type a message or tap a quick question button
  └─ POST /chat/{contractId} (SSE streaming)
  └─ Receive "data: <chunk>" tokens → display in real time
  └─ "data: [DONE]" → stream ends
  └─ Conversation history auto-saved to localStorage
```

---

## 4. Kakao Login

```
My Page (not logged in)
  └─ Tap "Login with Kakao"
  └─ Kakao SDK → redirect to Kakao auth server
  └─ Auth complete → /oauth/callback?code=...
  └─ KakaoCallback: send code to server
  └─ saveKakaoSession() → save to cookies
       ├─ kakao_access_token (7 days)
       ├─ kakao_user (nickname, profileImage)
       └─ is_logged_in: "true"
  └─ Redirect to home (/)
```

---

## 5. Data Passed Between Screens

Data is passed via `navigate(path, { state })`.

| From | To | Data |
|------|----|------|
| CameraPage / ScanPage | /loading | `capturedImageData` (data URL) |
| /loading (OCR success) | /contract/view | `contractId`, `capturedImageData`, `ocrText`, `ocrWords`, `jobId` |
| ContractCarousel | /contract/save | `contractId` |
