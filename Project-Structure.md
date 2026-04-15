# Project Structure

## Directory Layout

```
src/
├── api/                        # API call functions
│   ├── contractApi.ts          # Contract-related APIs
│   ├── voiceApi.ts             # Voice recording APIs
│   └── chatApi.ts              # Chatbot API
│
├── assets/
│   └── icons/                  # Icon images
│
├── components/                 # Shared components
│   ├── BottomNav.tsx           # Bottom navigation bar
│   └── ContractOverlay.tsx     # Clause explanation bottom sheet
│
├── contexts/
│   └── RecordingContext.tsx    # Global voice recording state
│
├── pages/
│   ├── MainScreen.tsx          # Home screen
│   ├── MyContracts.tsx         # Contract list
│   ├── KakaoCallback.tsx       # Kakao OAuth callback handler
│   ├── TermsAgreePage.tsx      # Terms agreement screen
│   │
│   ├── scan/
│   │   ├── ScanPage.tsx        # Scan method selection
│   │   ├── CameraPage.tsx      # Camera capture
│   │   ├── ScanLoading.tsx     # OCR processing screen
│   │   └── ScanFailed.tsx      # OCR failure screen
│   │
│   ├── contract/
│   │   ├── ContractCarousel.tsx          # Analysis result (3-tab carousel)
│   │   ├── ContractOriginalPage.tsx      # Original text tab
│   │   ├── ClauseSummaryPage.tsx         # Summary tab
│   │   ├── RiskAnalysisPage.tsx          # Risk analysis tab
│   │   ├── DocumentSavePage.tsx          # Save settings
│   │   ├── DocumentSavedCompletePage.tsx # Save complete
│   │   ├── ChatbotPanel.tsx              # Chatbot panel
│   │   └── ChatbotFloatingButton.tsx     # Chatbot floating button
│   │
│   └── mypage/
│       ├── MyPage.tsx          # My page
│       ├── RecordingsPage.tsx  # Recording list
│       ├── TermsPage.tsx       # Terms of service
│       ├── PrivacyPage.tsx     # Privacy policy
│       └── SupportPage.tsx     # Customer support
│
├── services/
│   └── kakaoAuth.ts            # Kakao authentication service
│
└── types/
    └── contract.ts             # Contract-related type definitions
```

---

## Routing

| Path | Component | Description |
|------|-----------|-------------|
| `/` | MainScreen | Home screen |
| `/scan` | ScanPage | Scan method selection |
| `/camera` | CameraPage | Camera capture |
| `/loading` | ScanLoading | OCR processing |
| `/scan/failed` | ScanFailed | OCR failure |
| `/contract/view` | ContractCarousel | Analysis result (3 tabs) |
| `/contract/save` | DocumentSavePage | Save settings |
| `/contract/saved` | DocumentSavedCompletePage | Save complete |
| `/mycontracts` | MyContracts | Contract list |
| `/mypage` | MyPage | My page |
| `/recordings` | RecordingsPage | Recording list |
| `/oauth/callback` | KakaoCallback | Kakao login callback |
| `/terms-agree` | TermsAgreePage | Terms agreement |
| `/terms` | TermsPage | Terms of service |
| `/privacy` | PrivacyPage | Privacy policy |
| `/support` | SupportPage | Customer support |

> The bottom navigation bar (BottomNav) is only rendered on `/`, `/mycontracts`, and `/mypage`.
