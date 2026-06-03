# SLAVBOT — night-build landing kit

Production-oriented MVP for a commercial robotics website: premium landing, animated sections, lead form, Telegram notifications, optional CRM webhook, Yandex Metrica integration, and AI-agent instructions.

## Quick start

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

## What is inside

- `app/page.tsx` — main commercial landing page.
- `app/globals.css` — premium visual system and animations.
- `app/components/*` — interactive UI blocks: reveal animations, tabs, calculator, FAQ, lead form.
- `app/api/leads/route.ts` — lead endpoint for Telegram and CRM webhook.
- `app/lib/content.ts` — editable business content.
- `docs/ONE_NIGHT_MANUAL.md` — step-by-step launch plan.
- `docs/CLAUDE_PROJECT_INSTRUCTIONS.md` — paste into Claude Project Instructions.
- `AGENTS.md` — instructions for Codex/GitHub coding agents.

## Environment variables

```bash
NEXT_PUBLIC_SITE_URL=https://your-domain.ru
NEXT_PUBLIC_YANDEX_METRIKA_ID=12345678
NEXT_PUBLIC_WHATSAPP_NUMBER=79999999999
NEXT_PUBLIC_TELEGRAM_USERNAME=your_username
TELEGRAM_BOT_TOKEN=123456:ABC
TELEGRAM_CHAT_ID=123456789
CRM_WEBHOOK_URL=https://example.com/webhook
```

Only `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are needed for Telegram lead delivery. `CRM_WEBHOOK_URL` is optional.

## Deploy to Vercel

1. Push this repository to GitHub.
2. Import the repository in Vercel.
3. Add environment variables.
4. Deploy.
5. Test the form on production.

## One-night priority

1. Replace contacts and domain in `.env.local`.
2. Update commercial copy in `app/lib/content.ts`.
3. Add robot photos/videos to `public/` and swap hero visuals.
4. Deploy to Vercel.
5. Connect Yandex Metrica.
6. Run ads only after the lead form is verified.

## Notes

This kit intentionally avoids heavy animation libraries. Most motion is CSS-based with a small IntersectionObserver component. It is easier to deploy fast and less likely to break under deadline pressure.
