# FrotaSync

**Idiomas / Languages:** [English](README.md) · **[Português (Brasil)](README.pt-BR.md)**

**Sistema de Gestão de Unidades, Documentos e Tarefas** — aplicação web frontend para acompanhar filiais, pátios, documentos de conformidade e tarefas relacionadas.

O **FrotaSync** é uma aplicação **100% frontend** em **Next.js** e **TypeScript** que centraliza a gestão de **unidades** (filiais e pátios), **documentos** com status de validade calculado automaticamente e **tarefas** vinculadas a cada unidade. Regras de negócio (autenticação, unidades inativas, validade documental, fluxo de tarefas) são simuladas com **dados mockados** via **TanStack Query**, alinhados ao contrato de API futuro em [`plan/versao_1.2.0/`](plan/versao_1.2.0/).

Cenário: transportadora fictícia **FrotaSync**. Documentos exemplo: Licença Ambiental, Registro na ANTT, Seguro de Carga. Tarefa exemplo: _“Renovar licença do pátio de Recife”_.

> **Projeto acadêmico / portfólio** — squad da Residência Motiron Technologies.

## Badges

![Licença: MIT](https://img.shields.io/badge/Licença-MIT-blue.svg)
![Next.js](https://img.shields.io/badge/Next.js-App%20Router-black?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?logo=tailwind-css&logoColor=white)

<!-- Substitua quando CI/deploy existirem:
![Build](https://img.shields.io/github/actions/workflow/status/OWNER/frotasync/ci.yml)
![Deploy](https://img.shields.io/badge/deploy-Vercel-black?logo=vercel)
-->

## Credênciais de acesso (https://frotasync.vercel.app/login)

`email: marialuiza@logisticaexpress.com.br`

<p></p>

`senha: #02Senha2000`

## Capa / demonstração

Indicadores do Dashboard
![Indicadores do dashboard](image.png)
Lista global de documentos
![Lista Global de Documentos](image-1.png)
Detalhe da unidade
![Detalhe da unidade](image-2.png)

Inclua capturas em `docs/images/` e atualize os links quando a interface estiver pronta.

**Regra de validade do documento** (calculada na leitura — nunca persistida nem editada manualmente):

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

## Índice

- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Instalação e uso](#instalação-e-uso)
- [Tecnologias](#tecnologias)
- [Documentação do projeto](#documentação-do-projeto)
- [Contribuidores e licença](#contribuidores-e-licença)

## Funcionalidades

- **Autenticação** — Login com e-mail e senha validados por Zod; rotas protegidas redirecionam para `/login` sem sessão válida (RNF 004).
- **Dashboard** — Totais de unidades, documentos, tarefas pendentes e **total de pendências** (documentos a vencer/vencidos + tarefas pendentes/em andamento), com atualização automática via cache (RF 002–003).
- **Unidades** — Listagem com pesquisa, filtros e paginação (TanStack Table); cadastro e edição; detalhamento com documentos e tarefas; unidades inativas não recebem novos vínculos (RF 004–007).
- **Documentos** — Listas global e por unidade; cadastro em unidades ativas; status automático: Válido / Próximo do vencimento (≤15 dias) / Expirado (RF 008–011).
- **Tarefas** — Listas global e por unidade; cadastro em unidades ativas; fluxo de status (Pendente → Em andamento → Concluída) com confirmação ao concluir (RF 012–015).
- **UX e qualidade** — Layout responsivo, estados de carregamento/erro/vazio, componentes reutilizáveis, schemas Zod como contrato de dados (RNF 009–014).
- **Opcionais (backlog v1.1)** — Bloqueio de exclusão de unidade com pendências; histórico de alterações; tema claro/escuro; camada de API simulada (MSW/Route Handlers); testes automatizados; deploy.

## Funcionalidade | Status

| Funcionalidade      | Status |
| ------------------- | ------ |
| Login               | Pronto |
| Cadastro (unidades) | Pronto |
| Documentos          | Pronto |
| Tarefas             | Pronto |

## Arquitetura

```text
┌─────────────────────────────────────────────────────────────┐
│  Next.js (App Router) + React + Tailwind CSS                │
├─────────────────────────────────────────────────────────────┤
│  Telas: Login · Dashboard · Unidades · Documentos · Tarefas │
├─────────────────────────────────────────────────────────────┤
│  TanStack Query (estado servidor) │ TanStack Table (listas) │
│  React Hook Form + Zod (formulários e validação)            │
├─────────────────────────────────────────────────────────────┤
│  Camada mock (RNF 008) — substituível por API REST v1       │
└─────────────────────────────────────────────────────────────┘
```

Referência de backend futuro (fora do escopo atual): **NestJS**, **PostgreSQL**, **JWT** — ver [`Design_de_API_v1_1.md`](plan/versao_1.2.0/Design_de_API_v1_1.md) e [`Modelagem_de_Dados_v1_1.md`](plan/versao_1.2.0/Modelagem_de_Dados_v1_1.md).

## Instalação e uso

### Pré-requisitos

- **Node.js** 20 LTS ou superior
- **npm**, **pnpm** ou **yarn**

### Configuração

```bash
git clone https://github.com/valdirluz-dev/frotasync.git
cd frotasync
npm run install:app
cp frontend/.env.example frontend/.env.local
npm run dev
```

Antes de iniciar, gere uma chave com `node -e "console.log(require('node:crypto').randomBytes(32).toString('base64url'))"` e use o resultado como valor de `FROTASYNC_SESSION_SECRET` em `frontend/.env.local`. Não compartilhe nem versione essa chave.

Acesse [http://localhost:3000](http://localhost:3000). Use as credenciais mock definidas na camada de usuários do projeto (exemplo do design de API: `colaborador@frotasync.com.br`).

### Scripts (padrão Next.js esperado)

| Comando         | Descrição                   |
| --------------- | --------------------------- |
| `npm run dev`   | Servidor de desenvolvimento |
| `npm run build` | Build de produção           |
| `npm run start` | Executa o build de produção |
| `npm run lint`  | Lint (quando configurado)   |

## Tecnologias

| Categoria                  | Stack                           |
| -------------------------- | ------------------------------- |
| Linguagem                  | JavaScript, TypeScript          |
| Framework                  | Next.js, React                  |
| Estilização                | Tailwind CSS                    |
| Formulários e validação    | React Hook Form, Zod            |
| Dados e tabelas            | TanStack Query, TanStack Table  |
| Persistência (atual)       | Dados mockados (sem banco real) |
| Persistência (ref. futura) | PostgreSQL, migrações Flyway    |
| API (ref. futura)          | NestJS, JWT, Swagger/OpenAPI    |
| IDE                        | Visual Studio Code              |

## Documentação do projeto

| Documento                                                                                              | Descrição                                     |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| [`Analise_de_Requisitos_v1_1_FrotaSync.md`](plan/versao_1.2.0/Analise_de_Requisitos_v1_1_FrotaSync.md) | Requisitos funcionais e não funcionais (v1.1) |
| [`Estorias_de_Usuario_e_Backlog_v1_1.md`](plan/versao_1.2.0/Estorias_de_Usuario_e_Backlog_v1_1.md)     | Estórias de usuário e backlog MoSCoW          |
| [`Design_de_API_v1_1.md`](plan/versao_1.2.0/Design_de_API_v1_1.md)                                     | Contrato REST (integração futura)             |
| [`Modelagem_de_Dados_v1_1.md`](plan/versao_1.2.0/Modelagem_de_Dados_v1_1.md)                           | Modelagem de dados (referência PostgreSQL)    |

## Contribuidores e licença

**Squad de desenvolvimento (Residência Motiron):**

Valdir · Filipe · Gabrielly · Lucas Vinícius · Murilo · Niedson · Silas

**Licença:** [MIT](LICENSE) — Copyright (c) 2026 valdir_luz
