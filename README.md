# VK-29 Engineering Portfolio

A focused Next.js portfolio presenting Vardhan Kushwaha's engineering work, technical interests, projects, and an AI-powered portfolio assistant.

**Live:** https://vk-29.vercel.app

## Highlights

- Project and experience-oriented engineering portfolio
- Server-side AI assistant grounded in portfolio context
- Gemini integration with a safe local fallback
- Responsive, accessible Next.js interface
- Local fallback icons for unavailable external brand assets

## Technology

- Next.js
- React
- TypeScript
- Google Gemini / AI Gateway
- Vercel

## Local setup

Requirements:

- Node.js 20 or newer
- npm or pnpm

```powershell
npm install
Copy-Item .env.example .env.local
```

Set the server-side model credentials in `.env.local`:

```text
GEMINI_API_KEY=...
# or
AI_GATEWAY_API_KEY=...
PORTFOLIO_CHAT_MODEL=google/gemini-flash-lite-latest
```

Do not expose credentials through `NEXT_PUBLIC_*` variables.

Start the development server:

```powershell
npm run dev
```

Open the URL printed by Next.js, usually `http://localhost:3000`.

## AI assistant behavior

`GET /api/chat` reports the configured assistant provider and readiness state.

The portfolio assistant:

- Uses server-side API credentials
- Does not expose secrets to the browser
- Falls back when credentials or external provider access are unavailable
- Keeps the response within portfolio-specific context

## Project structure

```text
app/
  api/chat/          AI assistant route
  layout.tsx         Application layout
  page.tsx           Portfolio page
  globals.css        Global styles
public/
  images/            Portfolio and project assets
```

## Production considerations

Before treating the assistant as production infrastructure, add:

- Provider rate limits
- Request size limits
- Abuse protection
- Observability and structured logging
- Model and prompt response tests

## License

MIT
