# OrderDesk AI

An order, inventory and demand-planning platform for small online businesses in Bangladesh.

OrderDesk AI brings daily order entry, payment tracking, courier settlement and stock management into one workspace. Sellers can import historical sales from Excel and review a 15-day or 30-day purchase plan.

> **Project status** — Planning stage. This repository currently contains the project README. The application, Compose files, tests and CI workflows described below are planned. Setup commands are the intended developer workflow and will work once those components are implemented.

## Who is it for?

- Facebook clothing sellers managing sizes and colors
- Small e-commerce businesses handling cash on delivery
- Owners and staff who need a daily order and stock dashboard

## Core workflow

~~~mermaid
flowchart LR
    A[Create order] --> B[Reserve stock]
    B --> C[Dispatch parcel]
    C --> D[Confirm delivery]
    D --> E[Reconcile courier payout]
    F[Excel sales history] --> G[Demand forecast]
    D --> G
    G --> H[Purchase plan]
    H --> I[Receive stock]
    I --> A
~~~

## Features

| Area | Planned functionality |
| --- | --- |
| Orders / POS | Draft and confirm orders, track status, search orders and view history |
| Catalog | Products, size/color variants, SKU, price and purchase cost |
| Inventory | Stock receipts, reservations, dispatch, adjustments and inspected returns |
| Payments | Partial advances, COD, bKash, Nagad, bank transfers and refunds |
| Delivery | Manual courier tracking, returns and payout reconciliation |
| Excel import | Template, column mapping, validation, duplicate review and import history |
| Forecasting | 15/30-day demand estimates, quality flags and backtesting |
| Purchase planning | Editable reorder suggestions using stock, incoming units and lead times |
| Reporting | Daily dashboard, sales, payment and inventory exports |

Courier API integration is planned for a later phase, subject to provider access. Recording a payment in the pilot does not initiate a money transfer.

## Technology stack

| Layer | Proposed tools |
| --- | --- |
| Frontend | React, TypeScript, Vite, TanStack Query |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy |
| Database | PostgreSQL, Alembic |
| Background jobs | Celery, Redis, PostgreSQL job records and transactional outbox |
| Forecasting | pandas, NumPy, statsmodels; scikit-learn or XGBoost when justified |
| Excel | openpyxl |
| Testing | pytest, Vitest, React Testing Library, browser-level tests |
| Delivery | Docker, Docker Compose, GitHub Actions |

## Architecture

~~~mermaid
flowchart TD
    UI[React application] --> API[FastAPI]
    API --> DB[(PostgreSQL)]
    DB --> D[Outbox dispatcher]
    D --> R[(Redis broker)]
    R --> W[Celery workers]
    W --> DB
    W --> FS[File storage]
    API --> FS
~~~

The API handles interactive requests. Workers handle imports, forecasts and large exports. PostgreSQL stores durable business records and job results. Redis transports task messages. Workers must tolerate duplicate delivery.

## Planned repository structure

~~~text
backend/
  app/
    api/v1/          # HTTP routes and response schemas
    modules/         # Business modules and application services
    db/              # Database sessions and shared persistence
    worker/          # Celery tasks and outbox dispatcher
  migrations/        # Alembic migrations
  tests/             # Backend and integration tests
  Dockerfile
frontend/
  src/
    app/             # Routing and application shell
    features/        # Screens grouped by module
    shared/          # Forms, API client and translations
  tests/
  Dockerfile
docs/
  architecture/
  decisions/
compose.yaml
compose.override.yaml
.env.example
.github/workflows/
~~~

## Getting started

### Prerequisites

- Git
- Docker with Docker Compose
- Python and Node.js for development outside containers, using the versions pinned by the project when implemented

### Planned local workflow

After the application and Compose configuration are available, copy the example environment file and start the services.

~~~bash
cp .env.example .env
docker compose up --build -d
docker compose run --rm api alembic upgrade head
docker compose run --rm api python -m app.seed_demo
~~~

| Service | Planned local address |
| --- | --- |
| React app | http://localhost:5173 |
| FastAPI | http://localhost:8000 |
| OpenAPI UI | http://localhost:8000/docs |

View service status and logs.

~~~bash
docker compose ps
docker compose logs -f api worker forecast-worker dispatcher
~~~

Stop the stack while keeping local volumes.

~~~bash
docker compose down
~~~

Service names and commands are proposed contracts. Update this section alongside the actual implementation.

## Testing

The intended checks include business-rule tests, PostgreSQL integration tests, frontend tests and end-to-end seller workflows.

~~~bash
docker compose run --rm api pytest
docker compose run --rm frontend npm run test
~~~

Important scenarios include partial advances followed by COD, stock reservation and dispatch, returned item inspection, duplicate import handling and forecast evaluation against a baseline.

## Forecasting approach

1. Import dated sales by SKU or use delivered orders from OrderDesk.
2. Build daily sales series with explicit coverage and stockout flags.
3. Generate a baseline forecast and evaluate it on historical time windows.
4. Forecast 15 or 30 days of demand for each variant with sufficient history.
5. Combine uncommitted demand, available stock, eligible incoming stock and a buffer into an editable purchase suggestion.

Forecasts are estimates. Show the data cutoff, model version and limitations. A purchase plan never places a supplier order automatically.

## CI/CD

The proposed GitHub Actions pipeline runs backend and frontend checks, integration tests, migration checks and container builds on pull requests. Release workflows publish tested image versions, deploy to staging, run smoke checks and promote the same image digests to production after approval.

## Roadmap

- [ ] Set up the repository, Compose stack and automated checks
- [ ] Implement business profiles, catalog and inventory
- [ ] Implement orders, payments and manual delivery tracking
- [ ] Add returns, courier settlement and reports
- [ ] Add Excel import and data validation
- [ ] Add forecasting, evaluation and purchase plans
- [ ] Run a pilot with online sellers
- [ ] Evaluate courier API access and additional models

## Project conventions

- Store BDT amounts as decimals and return them as strings in JSON.
- Track stock by variant. Confirming an order reserves stock and dispatch deducts physical stock.
- Keep customer payment status separate from courier settlement status.
- Preserve financial and inventory history through recorded corrections.
- Keep business records scoped to the active business.
- Use fictional data in examples and automated fixtures.
- Record assumptions and architecture decisions in `docs/decisions/`.

## Documentation

The planned `docs/` directory will contain the product requirements, developer handoff, API contracts and architecture decisions. Keep documentation and acceptance tests updated as modules are implemented.

## License

A license has not been selected. Add a license file before distributing the project under an open-source license.
