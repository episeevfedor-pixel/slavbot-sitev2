# SLAVBOT coding-agent instructions

You are working on SLAVBOT, a real commercial robotics project. Treat every change as production work for a B2B lead-generation website.

## Priorities

1. Preserve lead generation and form reliability.
2. Keep the site fast, readable, and deployable on Vercel.
3. Prefer small, reviewable changes over large rewrites.
4. Keep copy business-oriented: benefits, scenarios, process, trust, CTA.
5. Respect existing structure unless a better structure is clearly justified.

## Technical rules

- Next.js App Router, TypeScript, React Server Components by default.
- Use client components only for interactivity.
- Keep animations accessible and respect `prefers-reduced-motion`.
- Do not add heavy dependencies without explaining the reason.
- Do not hardcode secrets. Use environment variables.
- Validate lead form changes against `/api/leads`.
- Never break mobile layout.

## Definition of done

Before finalizing a PR/task, check:

```bash
npm run check
npm run build
```

If you cannot run commands, say so explicitly and provide what should be checked locally.
