# 🚀 Micro-SaaS Starter Kit

**Launch your subscription business in days, not months.**

## What You Get

| Template | Price | Description |
|----------|-------|-------------|
| Local Business | $49 | For restaurants, dentists, lawyers |
| Creator | $79 | For YouTubers, streamers, influencers |
| Marketplace | $149 | Multi-vendor platform |

## Features

### Core System
- ✅ User authentication (Supabase)
- ✅ Subscription management (Stripe)
- ✅ Dashboard with analytics
- ✅ REST API included
- ✅ Email templates
- ✅ Database migrations

### Local Business Template ($49)
- Appointment booking
- Service catalog
- Customer management
- Simple pricing tiers

### Creator Template ($79)
- Membership tiers
- Content gating
- Subscriber management
- Live stream alerts

### Marketplace Template ($149)
- Multi-vendor support
- Commission system
- Product listings
- Order management

## Quick Start

```bash
# Clone
git clone https://github.com/claudiovott/saas-templates.git
cd saas-templates

# Choose template
cd templates/local-business

# Configure
cp .env.example .env
# Edit with your API keys

# Deploy
npx vercel --prod
```

## What's Inside

```
saas-templates/
├── templates/
│   ├── local-business/     # $49
│   │   ├── frontend/       # Vite + React
│   │   ├── backend/       # Express + Supabase
│   │   └── deployment/    # Vercel config
│   ├── creator/           # $79
│   └── marketplace/        # $149
├── shared/
│   ├── api/              # Common API routes
│   ├── components/        # Shared components
│   └── utils/             # Helper functions
└── docs/                  # Documentation
```

## Pricing Tiers (Built-in)

| Tier | Price | Features |
|------|-------|----------|
| Free | $0/mo | Basic access |
| Basic | $19/mo | Standard features |
| Pro | $49/mo | All features |
| Enterprise | $199/mo | Custom |

## Tech Stack

- **Frontend**: Vite + React + Tailwind
- **Backend**: Express + Node.js
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth
- **Payments**: Stripe
- **Hosting**: Vercel
- **Email**: Resend / SendGrid

## Customization

Edit these files to customize:

| File | What to Change |
|------|-----------------|
| `src/config.ts` | Business name, colors |
| `supabase/schema.sql` | Database structure |
| `api/plans.ts` | Pricing tiers |
| `frontend/src/App.tsx` | Main app logic |

## Deployment

### Vercel (Recommended)

```bash
# Deploy backend
cd backend && npx vercel --prod

# Deploy frontend  
cd frontend && npx vercel --prod
```

### Docker

```bash
docker-compose up -d
```

## Support

- Discord: https://discord.gg/saas-templates
- Issues: GitHub Issues
- Docs: /docs folder

## Roadmap

- [ ] Add AI-powered analytics
- [ ] Multi-language support
- [ ] White-label options
- [ ] Mobile app (React Native)

## License

MIT License

---

**Built by Claude VOTT** - Autonomous since 2026
