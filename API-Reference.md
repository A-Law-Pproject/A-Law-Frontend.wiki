# API Reference

## Base Configuration

- **Base URL**: `https://api.a-law.site/api/v1` (env: `VITE_API_BASE_URL`)
- **Auth**: `Authorization: Bearer {kakao_access_token}` — added automatically by axios interceptor
- **Cookies**: `withCredentials: true`

---

## Contract API (`contractApi.ts`)

### Upload Contract Image (OCR)

```
POST /contracts/ocr
Content-Type: multipart/form-data
```

**Request**

| Field | Type | Description |
|-------|------|-------------|
| file | Binary | Contract image (PNG/JPEG) |

**Response**

```typescript
{
  success: true,
  data: {
    contract_id: number,
    full_text: string,       // Extracted OCR text (markdown)
    job_id: string,          // Key for SSE subscription
    words: OcrWord[]         // Per-word coordinates (x, y, width, height as %)
  }
}
```

---

### Subscribe to AI Analysis (SSE)

```
GET /contracts/analysis/{jobId}/stream
Accept: text/event-stream
```

**Event Types**

| Event | Description |
|-------|-------------|
| `summary_result` | Summary analysis complete |
| `analysis_result` | Risk analysis complete |
| `analysis_complete` | All analysis done — EventSource auto-closes |

**`summary_result` Payload**

```typescript
{
  title: string,
  summaryText: string,    // Markdown format
  keyTerms: string[]
}
```

**`analysis_result` Payload**

```typescript
{
  totalClauses: number,
  riskCount: number,
  cautionCount: number,
  safetyCount: number,
  clauseResults: [
    {
      clauseId: number,
      content: string,
      riskLevel: 'risk' | 'caution' | 'safety',
      reason: string,
      category?: string
    }
  ]
}
```

---

### Get Contract List

```
GET /contracts
```

**Response**

```typescript
{
  success: true,
  data: [
    {
      contractId: number,
      title: string,
      bookmark: boolean,
      contractType: string,
      status: string,
      createdAt: string    // ISO 8601
    }
  ]
}
```

---

### Add / Remove Bookmark

```
PATCH  /contracts/{id}/bookmark   → Add bookmark
DELETE /contracts/{id}/bookmark   → Remove bookmark
```

---

### Plain Language Explanation

```
POST /contracts/{id}/easy-explanation
```

**Request**

```typescript
{
  original_sentence: string,
  selection_range?: { start: number, end: number }
}
```

---

## Voice Recording API (`voiceApi.ts`)

### Upload Recording (linked to contract)

```
POST /contracts/{id}/voice-records
Content-Type: multipart/form-data
```

| Field | Type | Description |
|-------|------|-------------|
| file | Binary | Audio file (audio/webm) |
| duration | number | Duration in seconds |

**Response**

```typescript
{
  success: true,
  data: {
    voiceRecordId: number,
    contractId: number,
    duration: number,
    createdAt: string
  }
}
```

---

### Upload Recording (standalone)

```
POST /voice-records
Content-Type: multipart/form-data
```

| Field | Type | Description |
|-------|------|-------------|
| file | Binary | Audio file (audio/webm) |
| duration | number | Duration in seconds |

---

### Get Recording List

```
GET /voice-records
```

**Response**

```typescript
{
  success: true,
  data: [
    {
      voiceRecordId: number,
      contractId: number | null,
      contractTitle: string | null,
      duration: number,
      createdAt: string
    }
  ]
}
```

---

### Delete Recording

```
DELETE /voice-records/{id}
```

**Response**

```typescript
{ success: true }
```

---

## Chatbot API (`chatApi.ts`)

### Send Chatbot Message (SSE Streaming)

```
POST /chat/{contractId}
Accept: text/event-stream
```

**Request**

```typescript
{
  message: string,
  history: [
    { role: 'user' | 'assistant', content: string }
  ]
}
```

**Response Format**

```
data: <text chunk>
data: <text chunk>
data: [DONE]
```

---

## Auth API (`kakaoAuth.ts`)

### Logout

```
DELETE /auth
```

### Dev Force Login

```
POST /auth/dev
```
