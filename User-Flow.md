# 화면 흐름

## 1. 계약서 스캔 & AI 분석

사용자가 계약서를 촬영하면 OCR → AI 분석 → 결과 표시까지 자동으로 진행됩니다.

```
홈 화면
  └─ "내 계약서 스캔하기" 클릭
       └─ /scan (방식 선택)
            ├─ 카메라 촬영 → /camera
            │    └─ 촬영 → canvas 9:16 크롭 → data URL 생성
            └─ 앨범 불러오기
                 └─ file input → FileReader → data URL 생성

            ↓ navigate('/loading', { capturedImageData })

/loading (ScanLoading)
  └─ 이미지 압축 (최대 2000px, JPEG 0.85)
  └─ POST /contracts/ocr
       ├─ 성공 → navigate('/contract/view', { contractId, ocrText, ocrWords, jobId, capturedImageData })
       └─ 실패 → navigate('/scan/failed')

/contract/view (ContractCarousel)
  └─ [백그라운드] SSE 구독: GET /contracts/analysis/{jobId}/stream
       ├─ summary_result  → 요약 탭 데이터 수신
       ├─ analysis_result → 위험 분석 탭 데이터 수신
       └─ analysis_complete → 구독 종료

  └─ 3탭 캐러셀 (스와이프 or 탭 클릭)
       ├─ [탭 0] 원문 보기
       │    ├─ 촬영 이미지 + OCR 단어 오버레이
       │    └─ 텍스트 드래그 → ContractOverlay
       │         └─ POST /contracts/{id}/easy-explanation → 쉬운 말 설명
       ├─ [탭 1] 요약 보기 (SSE 수신 전: 스켈레톤)
       │    └─ 제목, 요약 텍스트, 주요 용어 태그
       └─ [탭 2] 안전 분석 (SSE 수신 전: 스켈레톤)
            └─ 조항별 위험/주의/안전 등급 + 분석 사유

  └─ "저장하기" 클릭
       └─ navigate('/contract/save', { contractId })

/contract/save
  └─ 문서 이름 입력 + 중요 문서 설정
  └─ 저장 → /contract/saved
```

---

## 2. 음성 녹음 & 저장

```
홈 화면 (마이크 버튼)
  └─ toggleRecording()
  └─ getUserMedia() → MediaRecorder 시작 (WebM)
  └─ 녹음 중: 경과 시간 표시

마이크 버튼 재클릭
  └─ stopRecording() → Blob 생성

[저장 확인 모달]
  ├─ "취소" → 녹음 폐기
  └─ "저장"
       └─ [계약서 연결 모달]
            ├─ 계약서 선택 → POST /contracts/{id}/voice-records
            └─ "연결 없이 저장" → POST /voice-records
       └─ 토스트 알림 표시
```

---

## 3. 챗봇 상담

```
홈 화면 또는 계약서 분석 화면
  └─ 챗봇 버튼 클릭 → ChatbotPanel 열기
  └─ localStorage에서 이전 대화 기록 복원

메시지 입력 or 빠른 질문 버튼
  └─ POST /chat/{contractId} (SSE 스트리밍)
  └─ "data: <chunk>" 토큰 단위 수신 → 실시간 표시
  └─ "data: [DONE]" → 스트림 종료
  └─ 대화 기록 localStorage 자동 저장
```

---

## 4. 카카오 로그인

```
마이페이지 (미로그인 상태)
  └─ "카카오톡 로그인" 클릭
  └─ Kakao SDK → 카카오 인증 서버 리다이렉트
  └─ 인증 완료 → /oauth/callback?code=...
  └─ KakaoCallback: 코드를 서버로 전송
  └─ saveKakaoSession() → 쿠키 저장
       ├─ kakao_access_token (7일)
       ├─ kakao_user (nickname, profileImage)
       └─ is_logged_in: "true"
  └─ 홈으로 리다이렉트
```

---

## 5. 화면 간 데이터 전달

`navigate(path, { state })` 방식으로 데이터를 전달합니다.

| 출발 화면 | 도착 화면 | 전달 데이터 |
|---------|---------|-----------|
| CameraPage / ScanPage | /loading | `capturedImageData` (data URL) |
| /loading (OCR 완료) | /contract/view | `contractId`, `capturedImageData`, `ocrText`, `ocrWords`, `jobId` |
| ContractCarousel | /contract/save | `contractId` |
