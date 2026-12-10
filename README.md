<div align="center">
  <img src="./public/logo.png" alt="FenoHook Logo" width="160" />
  <h1>FenoHOOK</h1>
  <p><strong>Real-Time HTTP Webhook Capture &amp; Request Inspector</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Next.js-15-111114?style=for-the-badge&labelColor=17171c&logo=nextdotjs&logoColor=e11d48" alt="Next.js 15" />
    <img src="https://img.shields.io/badge/React-19-111114?style=for-the-badge&labelColor=17171c&logo=react&logoColor=f4f4f6" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5-111114?style=for-the-badge&labelColor=17171c&logo=typescript&logoColor=f4f4f6" alt="TypeScript 5" />
    <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-111114?style=for-the-badge&labelColor=17171c&logo=tailwindcss&logoColor=f4f4f6" alt="Tailwind CSS" />
    <a href="./LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-e11d48?style=for-the-badge&labelColor=111114" alt="MIT License" />
    </a>
  </p>
</div>

---

**FenoHOOK** is a self-hosted webhook inspection and HTTP debugging tool inspired by webhook.site. It provides an instant endpoint to capture, inspect, and test incoming HTTP requests—including headers, query parameters, and payloads—in real time.

> **Disclaimer:** Designed strictly for API development, debugging, educational use, and authorized security testing. Never send sensitive credentials to public instances, and always obtain explicit authorization before security testing.

---

## Highlights

- **Dedicated Webhook Endpoint**: Instant `/api/webhook` capture URL ready on startup with one-click copy.
- **Full Request Inspection**: Examine HTTP methods, headers, query parameters, and JSON/raw payloads cleanly.
- **Multi-Method Support**: Captures `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` traffic.
- **Live Polling Dashboard**: Automatically refreshes incoming requests with one-click clear/reset.
- **Programmatic API Control**: Fetch or clear captured requests via dedicated control headers.

## Preview

<div align="center">
  <img src="./public/dashboard.png" alt="FenoHOOK Dashboard" width="85%" />
</div>

---

## Quick Start

### Prerequisites
- **Node.js 18+**
- **npm** or **yarn**

### Install & Run
```bash
git clone https://github.com/fenokingtr/FenoHOOK.git
cd FenoHOOK
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build
```bash
npm run build
npm start
```

---

## API Reference & Examples

| Endpoint | Method | Headers | Description |
| :--- | :--- | :--- | :--- |
| `/api/webhook` | `GET` / `POST` / `PUT` / `PATCH` / `DELETE` | — | Captures and stores the incoming request |
| `/api/webhook` | `GET` | `X-Get-Requests: true` | Returns all captured requests as JSON |
| `/api/webhook` | `GET` | `X-Clear-Requests: true` | Clears all stored requests from memory |

### Send a Test `POST` Request
```bash
curl -X POST http://localhost:3000/api/webhook \
  -H "Content-Type: application/json" \
  -d '{"event":"webhook.test","status":"ok"}'
```

### Fetch Captured Requests
```bash
curl http://localhost:3000/api/webhook \
  -H "X-Get-Requests: true"
```

### Clear Captured Requests
```bash
curl http://localhost:3000/api/webhook \
  -H "X-Clear-Requests: true"
```

---

## Project Structure

```text
FenoHOOK/
├── src/app/
│   ├── page.tsx                 # Main inspector UI, live polling & request viewer
│   ├── layout.tsx               # Root layout & metadata
│   ├── globals.css              # Tailwind styling & theme variables
│   └── api/webhook/route.ts     # In-memory HTTP capture & management API
├── public/                      # Logo & dashboard preview assets
├── next.config.ts
└── package.json
```

### Current Notes
- Requests are stored **in memory** and reset when the server restarts.
- Intended for local or private self-hosted testing environments.

---

## License

MIT License — see [LICENSE](./LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/fenokingtr"><strong>Bedrettin Kökcü (FenoKingTR)</strong></a> · <a href="https://fenokingtr.xyz">fenokingtr.xyz</a></sub>
</div>
