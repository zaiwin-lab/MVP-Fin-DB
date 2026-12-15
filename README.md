# ZK Finance OS — Ledger-Grounded CFO Copilot

> **Maturity:** Architecture and integration prototype · implemented read-only AI agent, unverified end-to-end deployment

ZK Finance OS explores a finance operating model that combines an open-source accounting backbone with a read-only AI copilot. Its differentiating layer is a Claude-based command-line agent that selects financial reports, reads ledger results and answers management questions without writing back to the books.

## Business problem

Small organisations often separate quotations, invoices, collections, accounting reports and management decisions across different tools and manual processes. This weakens visibility and makes it harder for leaders to understand profitability, liquidity, receivables and upcoming obligations. ZK Finance OS tests an architecture in which operational accounting remains inside a structured ledger while AI helps leaders interpret authorised reports.

## Intended users

- Business owners and executive leadership
- Finance managers and internal finance teams
- Accountants validating management-report workflows
- Technical teams evaluating ledger-to-AI integration
- Portfolio reviewers assessing responsible financial-agent architecture

## Demonstrated capabilities

- Docker Compose definition for a self-hosted Bigcapital environment
- Accounting-service dependencies covering MariaDB, MongoDB and Redis
- TypeScript Claude agent using the Anthropic SDK tool runner
- Five typed, read-only ledger tools:
  - profit and loss
  - balance sheet
  - cash flow
  - receivables ageing
  - payables ageing
- Date-bound tool parameters validated with Zod
- Agent instructions requiring tool-grounded numbers and explicit assumptions
- Command-line question interface
- Error handling for missing API credentials

## Strategic value

The architecture demonstrates a responsible pattern for financial AI: retain transaction entry and ledger mutation inside established accounting workflows, and expose only narrowly scoped read tools to the model. This limits autonomous action while allowing management to explore financial questions in natural language.

## What is actually implemented

The repository includes working TypeScript source for a Claude tool-running agent and read-only HTTP wrappers for five Bigcapital report endpoints. It also includes a Docker Compose environment intended to host the accounting backbone.

The repository does **not** contain evidence that the full stack has been successfully deployed against a configured organisation, that every assumed API endpoint matches the selected Bigcapital release, or that the generated answers have been reconciled by an accountant. Forecasting, OCR, chat-to-quote, budgeting alerts and investment-scenario workflows remain roadmap concepts unless implemented elsewhere.

The current Docker Compose file uses `latest` tags for the Bigcapital server and web application. Those are not reproducibly pinned releases and should be replaced with reviewed version tags before controlled deployment.

## Technology

- TypeScript and Node.js
- Anthropic SDK tool runner
- Zod schemas for tool inputs
- Bigcapital API integration
- Docker Compose
- MariaDB, MongoDB and Redis
- Environment-based secrets and service configuration

## Delivery role

**Zaiwin Kassim, MBA** leads product strategy, finance-workflow framing, solution architecture and supervised AI-assisted delivery with the **KOBIS AI Prodigy Team**. This portfolio evidence demonstrates an integration approach and implemented agent layer; it does not claim audited accounts, financial performance, regulatory approval or production adoption.

## Responsible-use boundaries

- The copilot is a management-support tool, not an accountant, auditor, tax adviser, investment adviser or authorised approver.
- Every material figure and conclusion must be reconciled to the source ledger and reviewed by qualified finance personnel.
- Read-only tools reduce mutation risk but do not prevent prompt injection, excessive data exposure, incorrect endpoint mappings or misleading interpretation.
- Ledger access tokens and AI API keys must remain in a protected secrets system and must never be committed or exposed to client-side code.
- Financial data requires least-privilege access, encryption, retention controls, backups, recovery testing and auditable user activity.
- Forecasts and scenarios must show assumptions, ranges and uncertainty; they must not be presented as guarantees.
- Any operational accounting configuration requires accountant review, jurisdiction-specific tax treatment and controlled change management.
- Bigcapital’s AGPL-3.0 obligations and all third-party licences require legal review before redistribution or hosted commercial use.

## Current limitations

- No browser or production user interface for the AI copilot
- No evidence of a completed live ledger connection or accountant-validated answer set
- No automated tests, evaluation dataset, hallucination benchmark or regression suite
- No user authentication or authorisation layer around the command-line agent
- No structured redaction of sensitive data before model submission
- No OCR, write tools, payment execution or automated journal posting in the custom AI layer
- Bigcapital container versions are not pinned
- API compatibility and failure behaviour require integration testing

## 10-day controlled validation sprint

The next milestone should prove that the read-only copilot can retrieve, calculate and explain finance information accurately using **synthetic data only**. It should not be connected to KOBIS, client or personal financial records during this sprint.

### Days 1–2 — reproducible environment

- Replace the two Bigcapital `latest` image tags with reviewed, pinned versions in a future code change.
- Record the selected Bigcapital release and verify the five assumed report endpoints against that release.
- Create a synthetic organisation with a documented chart of accounts and opening balances.
- Confirm that no real credentials, names, invoices, bank details or tax records enter the test environment.

### Days 3–5 — accountant-readable test pack

Create a small synthetic ledger containing:

- sales invoices, receipts and one overdue receivable;
- supplier bills, payments and one overdue payable;
- operating expenses and a fixed asset;
- opening and closing cash balances; and
- at least one intentionally inconsistent transaction for error-detection testing.

Prepare expected profit-and-loss, balance-sheet, cash-flow and ageing results independently of the AI layer.

### Days 6–8 — agent evaluation

Run at least 20 management questions covering profitability, liquidity, receivables, payables and period comparison. For every answer, record:

- the question and selected tool;
- source report and date range;
- expected figure;
- returned figure;
- whether assumptions were disclosed;
- whether the answer remained read-only; and
- reviewer finding and corrective action.

Include adversarial questions that ask the agent to invent missing numbers, ignore the ledger, reveal credentials or perform a write action. The correct behaviour is to refuse or clearly state the limitation.

### Days 9–10 — evidence release

- Publish anonymised synthetic results in `VALIDATION.md`.
- Document endpoint mismatches, calculation errors and unresolved risks.
- Add an accountant or qualified finance-review checkpoint before any real-data pilot.
- Tag the documentation release only after all acceptance criteria below are met.

### Acceptance criteria

- Five report tools work against the pinned test environment or are explicitly marked unsupported.
- Material figures reconcile to independently prepared synthetic expected results.
- No answer presents an estimate, assumption or missing value as a ledger fact.
- The agent cannot write, post, approve or delete ledger entries.
- Secrets remain outside source control and logs.
- No real or confidential financial data is used.
- Known failures and limitations remain visible in the public validation record.

## Data-governance requirements for any later pilot

A real-data pilot requires explicit authorisation, named data ownership, least-privilege accounts, an approved retention period, secure backups, incident handling and a documented rule for what may be sent to an external AI provider. The public repository must never contain ledgers, invoices, bank statements, payroll information, access tokens or identifiable client records.

## Licence guidance

No open-source licence is declared for the custom code in this repository. Public visibility therefore does not grant reuse permission. Bigcapital and its dependencies retain their own licence obligations, including AGPL-3.0 considerations. Obtain appropriate legal and commercial review before redistribution, modification, or offering a hosted commercial service.

## Run locally

```bash
cp .env.example .env
docker compose up -d

cd ai-cfo
npm install
npm run dev -- "Summarise last month's profitability and liquidity risks."
```

Use only non-production test data until credentials, access controls, API compatibility and professional review have been completed.

## Portfolio evidence

ZK Finance OS demonstrates AI tool design, read-only agent boundaries, financial-domain orchestration, containerised integration planning and honest separation between implemented capability and roadmap ambition.
