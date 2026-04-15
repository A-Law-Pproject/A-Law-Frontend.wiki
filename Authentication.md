# Authentication

## Kakao OAuth2 Login Flow

```
1. User taps "Login with Kakao"
2. loginWithKakao() → window.Kakao.Auth.authorize()
3. Redirect to Kakao auth server
4. Auth complete → return to /oauth/callback?code=...
5. KakaoCallback: send code to server (POST /auth/kakao/callback)
6. Server responds with accessToken and userInfo
7. saveKakaoSession() → store in cookies
8. Redirect to home (/)
```

---

## Cookie Structure

| Cookie Name | Content | Expiry |
|-------------|---------|--------|
| `kakao_access_token` | Bearer token | 7 days |
| `kakao_user` | `{ id, nickname, profileImage?, email? }` JSON | 7 days |
| `is_logged_in` | `"true"` | 7 days |

**Cookie options**: `secure: true`, `sameSite: 'strict'`, `path: '/'`

---

## Checking Login State

```typescript
import { isKakaoLoggedIn, getKakaoUser } from '../services/kakaoAuth';

const loggedIn = isKakaoLoggedIn();   // checks is_logged_in cookie
const user = getKakaoUser();          // parses kakao_user cookie
```

---

## Automatic Request Authentication

The axios interceptor automatically attaches the token to every API request:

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

## Logout

```typescript
import { logoutKakao } from '../services/kakaoAuth';

await logoutKakao();
// 1. DELETE /api/v1/auth  (invalidate server session)
// 2. Clear all client-side cookies
// 3. Kakao SDK logout
```

---

## Dev Login (Development Only)

Use this to test without setting up Kakao OAuth:

```typescript
import { devLogin } from '../services/kakaoAuth';

await devLogin();
// POST /api/v1/auth/dev → issues a test token
```

Accessible via the **[DEV] Force Login** button on the My Page screen.
