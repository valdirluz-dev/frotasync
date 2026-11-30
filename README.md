# FrotaSync

**Languages / Idiomas:** **[English](README.md)** · [Português (Brasil)](README.pt-BR.md)

**Unit, Document and Task Management System**: a front-end web application for tracking branches, yards, compliance documents and related tasks.

**FrotaSync** is a **100% front-end** application built with **Next.js** and **TypeScript** that centralizes the management of **units** (branches and yards), **documents** with automatically calculated validity status, and **tasks** linked to each unit. Business rules (authentication, inactive units, document validity, task workflow) are simulated with **mock data** via **TanStack Query**, aligned with the future API contract in [`plan/versao_1.2.0/`](plan/versao_1.2.0/).

Scenario: a fictional carrier called **FrotaSync**. Sample documents: Environmental License, ANTT Registration, Cargo Insurance. Sample task: _"Renew the license for the Recife yard"_.

> **Academic / portfolio project**: Motiron Technologies Residency squad.

## Badges

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-App%20Router-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?logo=tailwind-css&logoColor=white)

<!-- Replace when CI/deploy exist:
![Build](https://img.shields.io/github/actions/workflow/status/OWNER/frotasync/ci.yml)
![Deploy](https://img.shields.io/badge/deploy-Vercel-black?logo=vercel)
-->

## Login credentials (https://frotasync.vercel.app/login)

`email: marialuiza@logisticaexpress.com.br`

<p></p>

`password: #02Senha2000`

## Cover / demo

Dashboard indicators
![Dashboard indicators](image.png)
Global document list
![Global document list](image-1.png)
Unit details
![Unit details](image-2.png)

Add screenshots to `docs/images/` and update the links once the interface is ready.

**Document validity rule** (calculated on read, never persisted or manually edited):

```ts
// lib/status.ts — UTC, Math.floor
const DAY_MS = 24 * 60 * 60 * 1000;
function utcDay(value: Date | string): number { ... }
export function calcularStatusDocumento(
  dataValidade: Date | string,
  hoje: Date = new Date(),
): DocumentoStatus {
  const diasRestantes = Math.floor(
    (utcDay(dataValidade) - utcDay(hoje)) / DAY_MS,
  );
  if (diasRestantes < 0) return "Expirado";
  if (diasRestantes <= 15) return "Próximo do vencimento";
  return "Válido";
}
```

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Installation and usage](#installation-and-usage)
- [Technologies](#technologies)
- [Project documentation](#project-documentation)
- [Contributors and license](#contributors-and-license)

## Features

- **Authentication**: Login with email and password validated by Zod; protected routes redirect to `/login` when there is no valid session (NFR 004).
- **Dashboard**: Totals for units, documents, pending tasks and **total pending items** (documents expiring/expired + pending/in-progress tasks), with automatic updates via cache (FR 002–003).
- **Units**: Listing with search, filters and pagination (TanStack Table); create and edit; detail view with documents and tasks; inactive units cannot receive new links (FR 004–007).
- **Documents**: Global and per-unit lists; creation in active units; automatic status: Valid / Near expiry (≤15 days) / Expired (FR 008–011).
- **Tasks**: Global and per-unit lists; creation in active units; status workflow (Pending → In progress → Completed) with confirmation on completion (FR 012–015).
- **UX and quality**: Responsive layout, loading/error/empty states, reusable components, Zod schemas as the data contract (NFR 009–014).
- **Optional (v1.1 backlog)**: Block unit deletion when there are pending items; change history; light/dark theme; simulated API layer (MSW/Route Handlers); automated tests; deployment.

## Feature | Status

| Feature      | Status |
| ------------ | ------ |
| Login        | Done   |
| Units (CRUD) | Done   |
| Documents    | Done   |
| Tasks        | Done   |

## Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│  Next.js (App Router) + React + Tailwind CSS                │
├─────────────────────────────────────────────────────────────┤
│  Screens: Login · Dashboard · Units · Documents · Tasks     │
├─────────────────────────────────────────────────────────────┤
│  TanStack Query (server state) │ TanStack Table (lists)     │
│  React Hook Form + Zod (forms and validation)               │
├─────────────────────────────────────────────────────────────┤
│  Mock layer (NFR 008), replaceable by a REST API v1         │
└─────────────────────────────────────────────────────────────┘
```

Future backend reference (out of current scope): **NestJS**, **PostgreSQL**, **JWT**. See [`Design_de_API_v1_1.md`](plan/versao_1.2.0/Design_de_API_v1_1.md) and [`Modelagem_de_Dados_v1_1.md`](plan/versao_1.2.0/Modelagem_de_Dados_v1_1.md).

## Installation and usage

### Prerequisites

- **Node.js** 20 LTS or higher
- **npm**, **pnpm** or **yarn**

### Setup

```bash
git clone https://github.com/valdirluz-dev/frotasync.git
cd frotasync
npm run install:app
cp frontend/.env.example frontend/.env.local
npm run dev
```

Before starting, generate a key with `node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))"` and use the result as the value of `FROTASYNC_SESSION_SECRET` in `frontend/.env.local`. Do not share or commit this key.

Open [http://localhost:3000](http://localhost:3000). Use the mock credentials defined in the project's users layer (example from the API design: `colaborador@frotasync.com.br`).

### Scripts (standard Next.js setup)

| Command         | Description               |
| --------------- | ------------------------- |
| `npm run dev`   | Development server        |
| `npm run build` | Production build          |
| `npm run start` | Runs the production build |
| `npm run lint`  | Lint (when configured)    |

## Technologies

| Category              | Stack                          |
| --------------------- | ------------------------------ |
| Language              | JavaScript, TypeScript         |
| Framework             | Next.js, React                 |
| Styling               | Tailwind CSS                   |
| Forms and validation  | React Hook Form, Zod           |
| Data and tables       | TanStack Query, TanStack Table |
| Persistence (current) | Mock data (no real database)   |
| Persistence (future)  | PostgreSQL, Flyway migrations  |
| API (future)          | NestJS, JWT, Swagger/OpenAPI   |
| IDE                   | Visual Studio Code             |

## Project documentation

| Document                                                                                               | Description                                       |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| [`Analise_de_Requisitos_v1_1_FrotaSync.md`](plan/versao_1.2.0/Analise_de_Requisitos_v1_1_FrotaSync.md) | Functional and non-functional requirements (v1.1) |
| [`Estorias_de_Usuario_e_Backlog_v1_1.md`](plan/versao_1.2.0/Estorias_de_Usuario_e_Backlog_v1_1.md)     | User stories and MoSCoW backlog                   |
| [`Design_de_API_v1_1.md`](plan/versao_1.2.0/Design_de_API_v1_1.md)                                     | REST contract (future integration)                |
| [`Modelagem_de_Dados_v1_1.md`](plan/versao_1.2.0/Modelagem_de_Dados_v1_1.md)                           | Data model (PostgreSQL reference)                 |

## Contributors and license

**Development squad (Motiron Residency):**

Valdir · Filipe · Gabrielly · Lucas Vinícius · Murilo · Niedson · Silas

**License:** [MIT](LICENSE). Copyright (c) 2026 valdir_luz
