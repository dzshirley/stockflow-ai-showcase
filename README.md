# StockFlow AI — Commerce Operations with AI-Powered Analytics

StockFlow AI is a full-stack commerce operations platform for product catalogs, inventory, orders, analytics, and reviewable restock workflows. It was inspired by operational challenges from a K-pop merchandise business. The portfolio app uses synthetic data only and does not process live store orders.

## What it does

- Manage products, store-specific SKUs, inventory adjustments, and audit history.
- Create idempotent orders with atomic stock reservation, payment, and cancellation workflows.
- View revenue, order, product, sales velocity, days-of-cover, and inventory-risk analytics.
- Ask an AI Data Analyst questions using bounded, read-only tools and evidence-backed results.
- Generate business analysis reports with scenarios, hypotheses, recommendations, and supporting evidence.
- Review AI-assisted restock proposals. An authorized admin approves proposals and confirms physical receipts before inventory changes are applied.

AI suggestions do not determine financial metrics or directly change inventory. The application uses server-side authorization and synthetic demo data; demo credentials are not published.

## Screenshots

These screenshots show the local application running with synthetic data.

| Dashboard | Inventory |
|---|---|
| ![StockFlow dashboard](docs/screenshots/dashboard.png) | ![StockFlow inventory](docs/screenshots/inventory.png) |
| Orders | Analytics |
| ![StockFlow orders](docs/screenshots/orders.png) | ![StockFlow analytics](docs/screenshots/analytics.png) |
| AI Copilot | Business Insights |
| ![StockFlow AI Copilot](docs/screenshots/ai-copilot.png) | ![StockFlow Business Insights](docs/screenshots/business-insights.png) |
| Restock proposals | |
| ![StockFlow restock proposals](docs/screenshots/operations.png) | |

## Technology

- Backend: Java 21, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL
- AI: Spring AI, typed tool calling, deterministic mock provider, optional OpenAI adapter
- Frontend: React, TypeScript, Vite, TanStack Query, Recharts
- Delivery and verification: Docker Compose, GitHub Actions, Terraform, JUnit, Testcontainers, Vitest, Playwright

## Run locally

Prerequisite: Docker Engine/Desktop with Compose v2.

```bash
cp .env.example .env
docker compose up --build --wait
```

Open http://localhost:5173. The default AI provider is deterministic and does not need an API key. To stop the app while preserving local data, run `docker compose down`.

The repository includes synthetic demo seed data and a short walkthrough in [docs/demo-script.md](docs/demo-script.md). Use only the synthetic `DEMO-*` workspace for demonstrations.
