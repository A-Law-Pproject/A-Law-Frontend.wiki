# 시작하기

## 요구 사항

- Node.js 18+
- npm 또는 yarn
- 카카오 개발자 계정 (로그인 기능 사용 시)

---

## 설치

```bash
git clone https://github.com/A-Law-Pproject/A-Law-Frontend.git
cd A-Law-Frontend
npm install
```

---

## 환경변수 설정

프로젝트 루트에 `.env` 파일을 생성합니다.

```env
# API 서버 주소
VITE_API_BASE_URL=https://api.a-law.site/api/v1

# 카카오 JavaScript App Key (카카오 개발자 콘솔에서 발급)
VITE_KAKAO_APP_KEY=your_kakao_app_key
```

> 카카오 앱 키는 [카카오 개발자 콘솔](https://developers.kakao.com)에서 발급받을 수 있습니다.

---

## 개발 서버 실행

```bash
npm run dev
```

기본적으로 `http://localhost:5173` 에서 실행됩니다.

---

## 빌드

```bash
npm run build
```

빌드 결과물은 `dist/` 디렉토리에 생성됩니다.

---

## 개발용 로그인

카카오 OAuth 설정 없이 개발 서버에서 테스트하려면 마이페이지의 **[DEV] 강제 로그인** 버튼을 사용합니다.  
이 버튼은 `NODE_ENV=development` 환경에서만 표시됩니다.

---

## 브랜치 전략

| 브랜치 | 용도 |
|--------|------|
| `main` | 배포용 안정 브랜치 |
| `feat/*` | 기능 개발 |
| `fix/*` | 버그 수정 |
| `chore/*` | 설정, 문서 등 기타 작업 |
