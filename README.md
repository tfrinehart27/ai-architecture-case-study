# Case Study: AI-Powered Document Analysis Platform

**Solo architect and builder | 2026 | In development**

> Architecture overview of a platform I'm designing and building independently. This demonstrates my approach to AI system design, full-stack architecture, and complex domain modeling. Implementation details, domain logic, and business rules are proprietary.

---

## The Problem

A business owner in a specialized trade industry analyzes complex multi-hundred-page technical document sets to produce detailed project estimates. The existing workflow involves five separate AI chat sessions with manual file transfer between them, model switching, inconsistent outputs, and no persistent storage. There is no connection between the AI analysis and the downstream estimation workflow, no evidence trail linking conclusions to source documents, and no way to correct AI errors and have those corrections flow into downstream outputs.

The manual process works, but it doesn't scale, it's fragile, and it leaves significant value on the table around traceability and revision tracking.

---

## What I'm Building

A full-stack web application that replaces the fragmented manual pipeline with an automated, evidence-backed document analysis system. The platform ingests technical PDFs, extracts and structures their content, runs AI-powered analysis with citation tracking, validates and normalizes the output against domain rules, allows human corrections with full audit trail, and generates client-ready deliverables. All connected to a downstream estimation workflow.

---

## Architecture Principles

Nine principles govern every design decision. They emerged from working closely with the end user and iterating through six review passes across two independent AI models.

### 1. AI output is not the system of record
The AI returns candidate facts. Those candidates pass through validation, then get normalized into canonical relational tables. All downstream modules read only from canonical tables. Raw AI payloads are stored as artifacts for debugging and audit. They are never consumed directly by the application.

### 2. Every extracted fact has evidence
Every determination and quantity links back to the source document, page, and exact text snippet that produced it. When source material is vague or ambiguous, the system shows exactly where supporting details appear across the full document set. This is the core differentiator.

### 3. Long-running work is job-based
The analysis pipeline involves PDF extraction, OCR, pattern detection, AI calls, validation, and output generation. None of this runs in a request-response cycle. Every stage is a discrete job with status tracking, retry logic, idempotency guarantees, and explicit error states. The user sees real-time progress, not a spinner.

### 4. AI does reasoning, app does everything else
Text extraction, OCR, pattern detection, page classification, schema validation, domain validation, output generation, and all calculations run as deterministic code. The AI handles only what requires judgment: document interpretation, cross-reference synthesis, inference from multiple sources, and revision comparison reasoning. Over time, more work migrates from AI to deterministic code as patterns become well-defined.

### 5. Data flows forward
Analysis feeds calculations. Calculations feed estimates. Estimates feed deliverables. The user never manually re-enters data that the system already captured.

### 6. Append-only history
Analyses are never overwritten. New analyses create new records linked to specific document versions. This preserves complete history for downstream change tracking and negotiation support.

### 7. Single user now, multi-user ready
Every entity carries a tenant identifier. Row-level security policies exist from day one. Adding users means adding a login screen, not restructuring the database.

### 8. Human corrections are first-class
The AI will get things wrong. The user can override any AI determination, and that correction becomes the operational truth flowing into all downstream outputs. Corrections are stored as an explicit layer: the original AI value is preserved, the corrected value is recorded with rationale, and all downstream consumers read the corrected value when it exists, otherwise the canonical value. Stale outputs are detected automatically and the user is prompted to regenerate.

### 9. Extraction and orchestration stay separate
The extraction layer and the AI orchestration layer are cleanly separated so the orchestration approach can evolve independently, including adapting to future API capabilities, without touching the rest of the system.

---

## System Architecture

```
Browser
  → Next.js app (UI + API routes)
      → Supabase Postgres (metadata + canonical records)
      → Supabase Storage (PDFs, text artifacts, generated outputs, AI payloads)
      → Job table (queue trigger)
  → Python worker (Docker container, polls job table)
      → Leases jobs with worker_id + lease expiry
      → Runs extraction / OCR / analysis / validation / output generation
      → Writes canonical results + artifacts + job status back to Postgres + Storage
      → Exponential backoff with jitter on retries
```

### Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | Next.js, TypeScript, Tailwind, shadcn/ui | App Router for modern React patterns, component library for rapid UI |
| Backend | Next.js API routes + Supabase | Thin API layer for CRUD. Supabase provides auth, storage, DB, and RLS in one platform |
| Worker | Python 3.12 in Docker | Required for PDF/OCR/document processing ecosystem. Existing tested extraction code in Python |
| Database | Supabase Postgres | Canonical relational tables with JSONB only for raw artifacts |
| AI | Anthropic API (Claude) | Selected after evaluating multiple providers for evidence-tracked reasoning at scale |

The application is document-heavy and workflow-heavy, not traffic-heavy. One deployable web app plus one Python worker covers everything.

---

## Processing Pipeline

### Nine-Job Architecture

```
Job 1 (File Intake) → Job 2 (Text Extraction) → Job 3 (Structural Indexing) → Job 4 (Pattern Sweep)
  [Jobs 1-4: sequential per document, parallelizable across documents]
  [A failed supplementary document does NOT block primary documents]

Job 4 (all primary documents complete) → Job 5 (AI Analysis)
  [Fan-in protection: unique index prevents duplicate AI job creation]

Job 5 → Job 6 (Validation & Normalization)

Job 6 → Job 7 (Targeted Follow-up) [conditional, runs only when specific criteria are met]

Job 6 or 7 → Job 8 (Output Generation) + Job 9 (Report Materialization)
  [Jobs 8 and 9 run in parallel]
```

### Orchestration Approach

Jobs use lease-based execution with automatic reclamation on worker failure. Retry logic follows exponential backoff with jitter, max 3 attempts. Per-document independence means one failed document doesn't block others. Fan-in protection at the database level prevents duplicate job creation when multiple documents complete simultaneously. All handlers are idempotent, ensuring retries after partial failures produce clean state.

### Document Processing Strategy

The system uses a multi-tier extraction approach that prioritizes cost-free deterministic methods and falls back to AI-driven extraction only when necessary. Every page carries an extraction quality flag. Downstream validation automatically flags data sourced from lower-quality extractions for human review, regardless of AI confidence.

---

## AI Integration Design

I spent significant time researching the AI provider's feature set, specifically how different capabilities (extended reasoning, citation tracking, structured output enforcement, and prompt caching) interact, where they're compatible, and where they're mutually exclusive. Several of these constraints aren't obvious from surface-level documentation and only emerge during implementation planning.

These findings directly shaped the pipeline architecture, particularly the decision to split the AI analysis across multiple jobs with different feature configurations rather than attempting a single monolithic call.

### Evidence Architecture

The system uses API-native citation tracking to link every AI determination back to specific source pages and exact text. This replaced an earlier, more fragile approach that relied on prompt-engineered markers. The API-native approach is more reliable, requires no marker assembly or resolution, and has favorable token economics. Evidence gaps are detected automatically and flagged with zero confidence for human review.

### Cost-Conscious Design

The system minimizes tokens sent to the AI by performing all deterministic work (text extraction, pattern matching, page classification) before any AI call. Caching strategies reduce repeated costs. The AI only receives the context it needs, assembled by relevance priority. The result is an analysis cost low enough that the unit economics work at both single-user and product scale.

---

## Validation & Corrections Architecture

### Three-Layer Validation

**Layer 1: Syntax.** Schema validation on AI output structure, field types, and required fields.

**Layer 2: Domain rules.** Business logic validation including cross-field consistency, source precedence rules, scope boundary enforcement, and coverage verification.

**Layer 3: Evidence resolution.** Citation data mapped to canonical page records. Evidence without valid source mapping flagged automatically.

Per-item error states, not whole-run failure. A single invalid item doesn't invalidate the entire analysis.

### Human Correction System

```
┌─────────────────────────────────┐
│       AI Canonical Value        │ ← Original AI output preserved
├─────────────────────────────────┤
│    Correction Layer (overlay)   │ ← Human override with rationale
├─────────────────────────────────┤
│     Operational Truth           │ ← COALESCE(correction, canonical)
│     ↓ flows to all outputs      │
└─────────────────────────────────┘
```

- Original AI values never modified
- Corrections stored separately with required rationale
- Correction taxonomy distinguishes AI errors, resolved uncertainties, and human judgment calls
- One correction per field per entity per run, enforced at the database level
- Stale output detection triggers regeneration prompts automatically
- Prior corrections are surfaced for review when new analyses run on the same document version

### Confidence & Trust System

Three-tier confidence visualization (HIGH ≥0.8, MEDIUM 0.5-0.79, LOW <0.5) drives the review interface. A pre-export validation gate requires explicit acknowledgment of low-confidence items and data from degraded sources before output generation. Categories with outsized commercial impact are tagged distinctly and prioritized for review.

---

## Revision Comparison (Delta Analysis)

The end user regularly revises project pricing when source documents are updated. Stakeholders always ask why prices changed. Revision comparison is a first-class feature, not a late-phase addition.

The system combines deterministic code-based comparison (catching specific data changes between document versions) with AI-powered reasoning (interpreting the implications of those changes). This aligns with Principle 4: the app handles what's deterministic, the AI handles what requires judgment.

---

## Data Architecture

- **Canonical relational tables for everything queryable.** JSONB only for raw AI artifacts and job payloads.
- **Constrained vocabularies.** Domain codes are database enums, not free-text strings.
- **Evidence is first-class.** Dedicated evidence tables linking determinations to source pages and cited text.
- **Token tracking at job level.** Full cost accounting per AI call.
- **Transaction boundaries.** Every job handler executes all writes within a single transaction. Failure rolls back entirely.
- **Row-level security from day one.** Every table scoped to tenant.
- **Append-only analysis history.** New analyses create new records, never overwrite.

Schema spans 20+ tables across tenancy, projects, documents, pipeline, canonical data, corrections, calculations, revision tracking, and audit. Typed enums for all domain codes and status values. Performance-tuned indexes for job queue polling and common query patterns.

---

## Key Technical Decisions

| Decision | Rationale |
|----------|-----------|
| Database-backed job queue over Redis/Celery | Simpler, observable, and sufficient at this scale. One table with lease-based polling avoids external dependencies. |
| Python worker + Next.js app over monolithic Node | PDF/OCR/table extraction ecosystem lives in Python. Don't rewrite tested code. |
| API-native evidence tracking over custom markers | More reliable, structurally guaranteed, better token economics. |
| Split AI jobs with different feature configurations | Different pipeline stages have different requirements. One-size-fits-all doesn't optimize for any of them. |
| Correction overlay over mutable records | Preserves AI output for audit and benchmarking. Enables correction analytics and AI performance tracking over time. |
| Deterministic diff before AI-powered delta | Code catches specific data-level changes reliably. AI handles interpretation and implications. Each does what it's best at. |
| Conditional follow-up job with strict criteria | Re-running AI without meaningful new input is waste, not validation. The follow-up must add value or not run. |

---

*This is an active project. Domain-specific logic, prompts, and business rules are proprietary.*
