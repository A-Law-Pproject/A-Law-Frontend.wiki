# API 연동

## 기본 정보

- **Base URL**: `https://api.a-law.site/api/v1` (환경변수: `VITE_API_BASE_URL`)
- **인증**: `Authorization: Bearer {kakao_access_token}` (axios 인터셉터가 자동 추가)
- **쿠키**: `withCredentials: true`

---

## 계약서 API (`contractApi.ts`)

### OCR 업로드

```
POST /contracts/ocr
Content-Type: multipart/form-data
```

**Request**

| 필드 | 타입 | 설명 |
|------|------|------|
| file | Binary | 계약서 이미지 (PNG/JPEG) |

**Response**

```typescript
{
  success: true,
  data: {
    contract_id: number,
    full_text: string,       // OCR 추출 텍스트 (마크다운)
    job_id: string,          // SSE 구독용 키
    words: OcrWord[]         // 단어별 좌표 (x, y, width, height: %)
  }
}
```

---

### AI 분석 SSE 구독

```
GET /contracts/analysis/{jobId}/stream
Accept: text/event-stream
```

**이벤트 목록**

| 이벤트명 | 설명 |
|---------|------|
| `summary_result` | 요약 분석 완료 |
| `analysis_result` | 위험도 분석 완료 |
| `analysis_complete` | 전체 분석 완료 (자동 종료) |

**`summary_result` 데이터**

```typescript
{
  title: string,
  summaryText: string,    // 마크다운 형식
  keyTerms: string[]
}
```

**`analysis_result` 데이터**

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

### 계약서 목록 조회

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

### 북마크 추가 / 삭제

```
PATCH  /contracts/{id}/bookmark   → 북마크 추가
DELETE /contracts/{id}/bookmark   → 북마크 삭제
```

---

### 문구 쉬운 말 설명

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

## 음성 녹음 API (`voiceApi.ts`)

### 녹음 업로드 (계약서 연결)

```
POST /contracts/{id}/voice-records
Content-Type: multipart/form-data
```

| 필드 | 타입 | 설명 |
|------|------|------|
| file | Binary | 녹음 파일 (audio/webm) |
| duration | number | 녹음 시간 (초) |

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

### 녹음 업로드 (단독)

```
POST /voice-records
Content-Type: multipart/form-data
```

| 필드 | 타입 | 설명 |
|------|------|------|
| file | Binary | 녹음 파일 (audio/webm) |
| duration | number | 녹음 시간 (초) |

---

### 녹음 목록 조회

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

### 녹음 삭제

```
DELETE /voice-records/{id}
```

**Response**

```typescript
{ success: true }
```

---

## 챗봇 API (`chatApi.ts`)

### 챗봇 메시지 전송 (SSE 스트리밍)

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

**Response 형식**

```
data: <텍스트 청크>
data: <텍스트 청크>
data: [DONE]
```

---

## 인증 API (`kakaoAuth.ts`)

### 로그아웃

```
DELETE /auth
```

### 개발용 강제 로그인

```
POST /auth/dev
```
