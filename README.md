# Bimerge AI

**Grow Without Ads. Manage Without Chaos.**

Bimerge AI is an AI-powered organic marketing operating system — B2B SaaS that helps brands reach their ideal audience, grow sustainably, and drive conversions without paid advertising.

---

## Architecture

```
bimerge-ai/
├── apps/
│   └── web/                         # Next.js 14 frontend (port 3000)
├── services/
│   ├── api-gateway/                 # Node.js + Express (port 4000)
│   ├── auth/                        # Node.js + Auth0 (port 3001)
│   ├── platform-integration/        # Node.js + Bull (port 3002)
│   ├── ai-content/                  # Python + FastAPI + LangChain (port 8004)
│   ├── organic-targeting/           # Python + FastAPI + scikit-learn (port 8003)
│   ├── scheduling/                  # Python + Celery + Redis (port 8002)
│   ├── analytics/                   # Python + FastAPI + PostgreSQL (port 8001)
│   └── notifications/               # Node.js + SendGrid + Pusher (port 3003)
├── packages/
│   ├── shared-types/                # TypeScript shared types
│   └── ui/                          # Shared UI components
├── infrastructure/
│   ├── docker/                      # Dockerfiles
│   ├── k8s/                         # Kubernetes manifests
│   └── terraform/                   # Infrastructure as Code (AWS)
└── .github/workflows/               # CI/CD pipelines
```

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, TypeScript, TailwindCSS, shadcn/ui, Recharts, TanStack Query, Zustand |
| API Gateway | Node.js 20, Express 4.x, Kong-compatible rate limiting |
| Auth | Auth0, JWT (RS256), OAuth 2.0, PKCE |
| Platform Integrations | Meta Graph API, X API v2, TikTok Content API, LinkedIn Marketing API |
| AI/ML | OpenAI GPT-4o, Anthropic Claude, LangChain, sentence-transformers, scikit-learn, spaCy |
| Vector DB | Pinecone (brand voice embeddings, audience vectors) |
| Primary Database | PostgreSQL 16 (AWS RDS) |
| Cache / Queue | Redis 7 (AWS ElastiCache), Celery, Bull |
| Storage | AWS S3 + CloudFront CDN |
| Orchestration | Kubernetes (AWS EKS) |
| IaC | Terraform |
| CI/CD | GitHub Actions |
| Monitoring | Datadog APM, Sentry, structured JSON logging |

## Brand

| | |
|---|---|
| **Primary** | Bimerge Navy `#1A3C6E` |
| **Secondary** | Organic Teal `#0A8A7E` |
| **Accent** | Intelligence Gold `#D4A017` |
| **Background** | Cloud White `#F8FBFF` |
| **Success** | Growth Green `#1FAB58` |
| **Alert** | Signal Red `#DC3545` |

## Quick Start (Local Development)

### Prerequisites
- Node.js 20+
- Python 3.12+
- Docker + Docker Compose
- AWS CLI (for infrastructure)

### 1. Clone and install dependencies
```bash
git clone https://github.com/your-org/bimerge-ai.git
cd bimerge-ai
npm install
```

### 2. Environment setup
```bash
cp .env.example .env.local
# Fill in your API keys and credentials
```

### 3. Start all services
```bash
# Start backing services (PostgreSQL, Redis)
docker-compose up -d postgres redis

# Run database migrations
npm run db:migrate

# Seed development data
python scripts/seed-db.py

# Start all services in dev mode
npm run dev
```

### 4. Using Docker Compose (full stack)
```bash
docker-compose up -d
```

Visit [http://localhost:3000](http://localhost:3000)

## API Documentation

Base URL: `https://api.bimerge.ai/v1/`

Authentication: Bearer JWT token in `Authorization` header

### Key Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/workspaces` | GET, POST | List or create brand workspaces |
| `/workspaces/{id}/social-accounts` | GET, POST, DELETE | Manage platform connections |
| `/workspaces/{id}/posts` | GET, POST | List or create scheduled posts |
| `/workspaces/{id}/posts/{postId}/score` | GET | Content-Audience Match Score |
| `/workspaces/{id}/analytics` | GET | Aggregated cross-platform analytics |
| `/workspaces/{id}/audience-profile` | GET | AI-built audience intelligence |
| `/workspaces/{id}/competitors` | GET, POST | Competitor tracking |
| `/auth/connect/{platform}` | GET | Initiate OAuth for social platform |
| `/hashtags` | POST | AI hashtag recommendations |
| `/timing/{socialAccountId}` | GET | Optimal posting windows |

Full API docs available at `https://api.bimerge.ai/docs` (Swagger/ReDoc).

## MVP Feature Set (V1.0)

| Feature | Priority | Status |
|---|---|---|
| Cross-Platform Account Manager (5 platforms) | P0 | ✅ |
| AI Best-Time Scheduler | P0 | ✅ |
| Organic Targeting Engine (Match Score, Hashtags, Reach Optimiser) | P0 | ✅ |
| Content Performance Analytics | P0 | ✅ |
| Unified Inbox | P1 | ✅ |
| Bulk Scheduling / Content Calendar | P1 | ✅ |
| Competitor Gap Analysis | P1 | ✅ |

## Pricing

| Tier | Price | Inclusions |
|---|---|---|
| Free | $0/mo | 3 platforms, 15 AI posts, basic analytics |
| Growth | $20/mo | All platforms, 100 AI posts, scheduling, engagement tools |
| Pro | $99/mo | Unlimited posts, AI video, virality score, 3 team seats |
| Agency | $499/mo | White-label, 25 client accounts, API access, dedicated support |
| Enterprise | Custom | SSO, custom AI training, SLA, unlimited seats |

## Deployment

### Staging
Push to `develop` branch → GitHub Actions builds and deploys to staging.

### Production
Push to `main` branch → requires manual approval → rolling Kubernetes deployment.

```bash
# Infrastructure provisioning (first time only)
cd infrastructure/terraform/environments/prod
terraform init
terraform plan
terraform apply
```

## Security

- OAuth tokens: AES-256-GCM encrypted at rest
- JWT: RS256 signed, 1hr access / 30d refresh tokens
- TLS 1.3 in transit
- Rate limiting: 1,000 req/min per user via API Gateway
- SOC 2 compliance roadmap
- GDPR/CCPA compliant data handling

## Contributing

1. Create a feature branch from `develop`
2. All PRs require: passing tests, linting, 1 senior engineer review
3. No direct commits to `main`
4. Run `npm run lint && npm run test` before pushing

## License

Proprietary — Bimerge AI Inc. All rights reserved.
