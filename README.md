# Hi, I'm Max 👋

Full-stack software engineer (TypeScript, React, Next.js, Node.js) with 5 years of commercial experience.
I own features end to end: from the business request to design, delivery and production support.
Based in Lviv, Ukraine. Open to remote work.

## What I do

- Build multi-tenant B2B SaaS across the whole stack: React and Next.js interfaces, Node.js services, PostgreSQL data models and the Google Cloud infrastructure they run on. The security awareness platform I work on grew from 4,000 to 80,000 learners and up to 90 client companies.
- Authentication and security: SSO (SAML, OpenID Connect, Microsoft Entra ID, Google), TOTP MFA, RBAC, tenant isolation.
- Integrations and background processing: an OpenAPI-driven integration engine, scheduled jobs, email pipelines sending 400–500k emails a month, Cloud Run, Cloud Functions, Cloud Tasks.
- AI-assisted delivery: I run development with Claude Code agents under clear rules, with every change reviewed as a pull request.

## Tech

- **Languages:** TypeScript, JavaScript, SQL
- **Frontend:** React, Next.js (App Router), Tailwind CSS, Redux, i18next, PWA, Telegram Mini Apps
- **Backend:** Node.js, Express, Sequelize, Zod, OpenAPI, Socket.IO
- **Data:** PostgreSQL (schema design, migrations, indexes, query tuning, LISTEN/NOTIFY)
- **Cloud and DevOps:** Google Cloud, Terraform, Docker, GitHub Actions
- **AI:** Claude API, MCP servers, agent development, Claude Code

## Own product: Chatalog

[Chatalog](https://chatalog.com.ua) is a multi-store e-commerce platform for brands that sell through TikTok, Instagram and Telegram: back office, Telegram Mini App storefront, a bot per store, Nova Poshta delivery and monobank payments. Each store has its own catalog, orders, team, bot, API keys and subdomain.

- In production since October 2026. In its first month a live clothing brand processed 300+ orders and over $4,400 in revenue through it.
- Built solo and taken to production in about two months: I own the architecture, data model and code review, and use Claude Code agents for implementation. 500+ integration tests against a real PostgreSQL database, CI on GitHub Actions and continuous deployment.
- Live store: [adeli-mood.chatalog.com.ua](https://adeli-mood.chatalog.com.ua)
- Demo storefront with invented data: [demo.chatalog.com.ua/shop/lumi_studio](https://demo.chatalog.com.ua/shop/lumi_studio) (runs on my own hardware, may occasionally be offline)
- Stack: TypeScript, Next.js, React, Tailwind CSS, Express, PostgreSQL, Docker
- The production code is private. A trimmed, open-source demo of its core (tenant isolation, stock, orders, tests, CI) is here: [storekit](https://github.com/max-shlikhta/storekit)

## Open source: Jobtrove

[Jobtrove](https://github.com/max-shlikhta/jobtrove) is a self-hosted job-search tracker I built for my own search and opened under AGPL-3.0: a pipeline of vacancies and interview stages, feedback, reminders and an overview of how the search is going.

- AI assistants work with it through an MCP server (OAuth or a personal key) and an agent REST API with an OpenAPI description generated from Zod schemas. Agents can add and update vacancies but cannot delete anything.
- Every account's data is isolated by composite foreign keys, and each user-owned entity has a test that another account can neither see nor change it. Integration tests run against a real PostgreSQL in CI, with CodeQL and Dependabot.
- Runs anywhere with `docker compose up -d`; Ukrainian and English, installable as a PWA, light and dark.
- Stack: TypeScript, Next.js, React, Tailwind CSS, Express, PostgreSQL, Zod, Docker

## Certification

[Claude Certified Developer, Foundations](https://www.credly.com/badges/e2fb64aa-1c9b-49b5-a6c2-be9167f4545a) (Anthropic, October 2026).

## Contact

- Email: [maxok.work@gmail.com](mailto:maxok.work@gmail.com)
- Telegram: [@mmaxokk](https://t.me/mmaxokk)
- LinkedIn: [max-shlikhta](https://www.linkedin.com/in/max-shlikhta-217553237/)
- DOU: [max-shlikhta](https://dou.ua/users/max-shlikhta/)
