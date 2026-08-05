# SWAPP - Full-Stack Laptop Marketplace

SWAPP is a marketplace platform for buying and swapping laptops. It combines commerce, device-to-device exchange, trust and safety, real-time messaging, reviews, disputes, notifications, privacy controls, and administration in one full-stack application.

## Highlights

- Buy, list, and swap laptops through separate transaction workflows.
- Match potential swaps and negotiate additional payment/logistics.
- Real-time Socket.IO messaging, typing indicators, read receipts, and offline queues.
- Reviews, helpful voting, seller responses, reporting, and reputation analytics.
- Purchase returns, payout status, disputes, escalation, and admin resolution.
- Admin analytics, user moderation, listing moderation, bulk actions, and activity logs.
- User data export, consent preferences, and deletion-request workflow.

## Tech stack

**Frontend:** React 18, Vite, React Router, Zustand, TanStack React Query, Axios, Tailwind CSS, React Hook Form, Zod, Framer Motion, Recharts, Socket.IO Client.  
**Backend:** Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs, Helmet, CORS, express-rate-limit, Socket.IO, SendGrid, Jest, Supertest.

## Architecture

![System architecture](docs/diagrams/system_architecture.png)

## Database model

![ER diagram](docs/diagrams/er_diagram.png)

## Repository structure

```text
SWAPP/
├── Backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── seeds/
│   │   └── utils/
│   └── tests/
├── Frontend/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── context/
│       ├── hooks/
│       ├── pages/
│       ├── store/
│       └── utils/
└── docs/
```

## Local setup

### Backend

```bash
cd Backend
npm install
cp .env.example .env
npm run dev
```

Required environment variables:

```env
MONGODB_URI=
JWT_SECRET=
PORT=5000
NODE_ENV=development
PLATFORM_FEE_RATE=
FRONTEND_URL=http://localhost:3000
```

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

## Seed data

```bash
npm run seed:laptop-models
npm run seed:admin
npm run seed:dummy-laptops
```

## Testing

```bash
cd Backend
npm test
```

## Documentation

- [Technical documentation](docs/TECHNICAL_DOCUMENTATION.md)
- [API documentation](docs/API_DOCUMENTATION.md)
- [Database documentation](docs/DATABASE_DOCUMENTATION.md)
- [Architecture source](docs/diagrams/system_architecture.dot)
- [Sequence diagrams](docs/diagrams/)

## Security notice before publishing

The original archive included `Backend/.env`. Do not publish it. Remove it from the repository and Git history, rotate the MongoDB/JWT credentials, remove startup logging of `MONGODB_URI`, create `.env.example` with blank values, and verify that no secrets appear in the built frontend.

## Roadmap

- Verified payment provider integration and signed webhooks.
- Redis-backed presence, queues, caching, and rate limits.
- Object storage and signed uploads for listing/evidence images.
- OpenAPI/Swagger generation and stronger request validation.
- Unit, integration, authorization, and end-to-end test expansion.
- CI/CD, containers, observability, audit retention, and production deployment.

## Portfolio talking points

This project demonstrates domain modeling, REST API design, real-time events, authentication and RBAC, transaction state machines, trust-and-safety workflows, MongoDB indexing, privacy features, analytics, and operational administration.


