# 프로젝트 구조

## 디렉토리 구조

```
src/
├── api/                        # API 호출 함수
│   ├── contractApi.ts          # 계약서 관련 API
│   ├── voiceApi.ts             # 음성 녹음 API
│   └── chatApi.ts              # 챗봇 API
│
├── assets/
│   └── icons/                  # 아이콘 이미지
│
├── components/                 # 공통 컴포넌트
│   ├── BottomNav.tsx           # 하단 네비게이션 바
│   └── ContractOverlay.tsx     # 문구 설명 바텀시트
│
├── contexts/
│   └── RecordingContext.tsx    # 음성 녹음 전역 상태
│
├── pages/
│   ├── MainScreen.tsx          # 홈 화면
│   ├── MyContracts.tsx         # 계약서 목록
│   ├── KakaoCallback.tsx       # 카카오 OAuth 콜백
│   ├── TermsAgreePage.tsx      # 약관 동의
│   │
│   ├── scan/
│   │   ├── ScanPage.tsx        # 스캔 방식 선택
│   │   ├── CameraPage.tsx      # 카메라 촬영
│   │   ├── ScanLoading.tsx     # OCR 처리 로딩
│   │   └── ScanFailed.tsx      # OCR 실패 화면
│   │
│   ├── contract/
│   │   ├── ContractCarousel.tsx          # 분석 결과 (3탭 캐러셀)
│   │   ├── ContractOriginalPage.tsx      # 원문 탭
│   │   ├── ClauseSummaryPage.tsx         # 요약 탭
│   │   ├── RiskAnalysisPage.tsx          # 위험 분석 탭
│   │   ├── DocumentSavePage.tsx          # 저장 설정
│   │   ├── DocumentSavedCompletePage.tsx # 저장 완료
│   │   ├── ChatbotPanel.tsx              # 챗봇 패널
│   │   └── ChatbotFloatingButton.tsx     # 챗봇 플로팅 버튼
│   │
│   └── mypage/
│       ├── MyPage.tsx          # 마이페이지
│       ├── RecordingsPage.tsx  # 녹음 목록
│       ├── TermsPage.tsx       # 이용약관
│       ├── PrivacyPage.tsx     # 개인정보처리방침
│       └── SupportPage.tsx     # 고객지원
│
├── services/
│   └── kakaoAuth.ts            # 카카오 인증 서비스
│
└── types/
    └── contract.ts             # 계약서 관련 타입 정의
```

---

## 라우팅 구조

| 경로 | 컴포넌트 | 설명 |
|------|---------|------|
| `/` | MainScreen | 홈 화면 |
| `/scan` | ScanPage | 스캔 방식 선택 |
| `/camera` | CameraPage | 카메라 촬영 |
| `/loading` | ScanLoading | OCR 처리 중 |
| `/scan/failed` | ScanFailed | OCR 실패 |
| `/contract/view` | ContractCarousel | 분석 결과 (3탭) |
| `/contract/save` | DocumentSavePage | 저장 설정 |
| `/contract/saved` | DocumentSavedCompletePage | 저장 완료 |
| `/mycontracts` | MyContracts | 계약서 목록 |
| `/mypage` | MyPage | 마이페이지 |
| `/recordings` | RecordingsPage | 녹음 목록 |
| `/oauth/callback` | KakaoCallback | 카카오 로그인 콜백 |
| `/terms-agree` | TermsAgreePage | 약관 동의 |
| `/terms` | TermsPage | 이용약관 |
| `/privacy` | PrivacyPage | 개인정보처리방침 |
| `/support` | SupportPage | 고객지원 |

> 하단 네비게이션(BottomNav)은 `/`, `/mycontracts`, `/mypage` 경로에서만 표시됩니다.
