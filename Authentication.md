# 인증

## 카카오 OAuth2 로그인 흐름

```
1. 사용자: "카카오톡 로그인" 클릭
2. loginWithKakao() → window.Kakao.Auth.authorize() 호출
3. 카카오 인증 서버로 리다이렉트
4. 인증 완료 → /oauth/callback?code=... 로 복귀
5. KakaoCallback: 코드를 서버(POST /auth/kakao/callback)로 전달
6. 서버 응답: accessToken, userInfo
7. saveKakaoSession() → 쿠키에 저장
8. 홈(/)으로 리다이렉트
```

---

## 쿠키 구조

| 쿠키 이름 | 내용 | 유효기간 |
|----------|------|---------|
| `kakao_access_token` | Bearer 토큰 | 7일 |
| `kakao_user` | `{ id, nickname, profileImage?, email? }` JSON | 7일 |
| `is_logged_in` | `"true"` | 7일 |

**쿠키 옵션**: `secure: true`, `sameSite: 'strict'`, `path: '/'`

---

## 로그인 상태 확인

```typescript
import { isKakaoLoggedIn, getKakaoUser } from '../services/kakaoAuth';

const loggedIn = isKakaoLoggedIn();   // is_logged_in 쿠키 확인
const user = getKakaoUser();          // kakao_user 쿠키 파싱
```

---

## API 요청 인증

모든 API 요청에 axios 인터셉터가 자동으로 토큰을 첨부합니다.

```typescript
apiClient.interceptors.request.use((config) => {
  const token = getKakaoAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

---

## 로그아웃

```typescript
import { logoutKakao } from '../services/kakaoAuth';

await logoutKakao();
// 1. DELETE /api/v1/auth (서버 세션 삭제)
// 2. 클라이언트 쿠키 전체 제거
// 3. Kakao SDK 로그아웃
```

---

## 개발 환경 로그인

카카오 설정 없이 테스트할 때 사용합니다.

```typescript
import { devLogin } from '../services/kakaoAuth';

await devLogin();
// POST /api/v1/auth/dev → 테스트용 토큰 발급
```

마이페이지에서 **[DEV] 강제 로그인** 버튼으로 호출할 수 있습니다.
