# Microsites Monorepo

Independent micro-brand sites in the truck insurance niche.

## Architecture

- **7 static HTML sites** (no build step, instant deploy)
- **1 Next.js flagship** (trucksafe-compare/) with interactive comparison tool
- Vercel deploys handle static sites natively
- Each site has its own `vercel.json` for routing/headers

## Apps

See README in each `apps/` subdirectory.

## Deploy

```bash
cd apps/<app-name> && vercel --prod --yes
```

## DNS Setup

See `DNS_SETUP_INSTRUCTIONS.md`.
