# Getting Started

## Requirements

- Node.js 18+
- npm or yarn
- Kakao Developer account (required for login functionality)

---

## Installation

```bash
git clone https://github.com/A-Law-Pproject/A-Law-Frontend.git
cd A-Law-Frontend
npm install
```

---

## Environment Variables

Create a `.env` file in the project root:

```env
# API server base URL
VITE_API_BASE_URL=https://api.a-law.site/api/v1

# Kakao JavaScript App Key (issued from Kakao Developers Console)
VITE_KAKAO_APP_KEY=your_kakao_app_key
```

> You can get a Kakao App Key from the [Kakao Developers Console](https://developers.kakao.com).

---

## Running the Development Server

```bash
npm run dev
```

The app runs at `http://localhost:5173` by default.

---

## Build

```bash
npm run build
```

The build output is generated in the `dist/` directory.

---

## Dev Login (No Kakao Setup Required)

To test the app without configuring Kakao OAuth, use the **[DEV] Force Login** button on the My Page screen.  
This button is only visible in `NODE_ENV=development`.

---

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Stable production branch |
| `feat/*` | Feature development |
| `fix/*` | Bug fixes |
| `chore/*` | Config, docs, and other maintenance |
