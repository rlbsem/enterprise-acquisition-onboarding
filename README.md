# Enterprise Acquisition Onboarding

**An imported acquisition is not a report-ready business.**

A parent platform needs to attach acquired companies to shared infrastructure while preserving local customer IDs, operating definitions and legal entities. This executable control layer admits a company only after reviewed mappings, exact source coverage and source-to-projection reconciliation succeed. An authorized reviewer can resolve identity exceptions and resnapshot mappings; a durable outbox delivers an admitted handoff only after checking its current authority. Source-linked financial reports then reconcile invoices, ERP postings, allocated cash and supported intercompany eliminations against an independent Python oracle.

Three fictional companies use different local CRM, operations and finance contracts. All data is synthetic. HubSpot, Salesforce, LMN, Aspire, QuickBooks and NetSuite names identify limited representative contracts in the local three-company workflow; **that workflow uses no native vendor API, client system or cloud resource**. A separate native HubSpot read-only acceptance is recorded below.

## Native HubSpot read-only acceptance

A [GET-only HubSpot Service Key adapter](docs/hubspot-native-readonly.md) is now implemented for the isolated **Groundbreakers — Integration Engineering Lab** portal's explicitly authorized synthetic **Cedar Services** company and contact. It requests the two known records via HubSpot's dated **2026-09 CRM API**, checks exact fields and **both directions of the company–contact association**, and fails closed on unexpected identity, missing permissions, stale/missing evidence, paging or rate limits. Offline HTTP contract tests cover this path without credentials or vendor writes.

**Executed November 7, 2026 (November 8 UTC):** the repository command passed against the real HubSpot API, followed by two independent HTTPS reads confirming both records, exact expected properties and the bidirectional relationship. [Source-bound results, preserved failures and checks](docs/evidence/hubspot-native/2026-11-08/README.md). A failed run exposed an extra company association and a parser assumption about primary/unlabeled relationship types. A separately approved owner-browser repair removed only the extra link; the corrected parser still rejects unexpected identities and repeated identical links.

The native API runner performs **GETs only** with two read scopes; the separate fixture repair is explicitly recorded as a relationship write. This acceptance does not replace the local three-company integration, prove HubSpot CDC, authorize acquisition admission or validate native retry-safe writes. Portal identity was checked in the Service Key UI, not independently authenticated by these object GETs. Historical Pass 1–5 evidence stays unchanged; CI verifies the recorded native evidence offline without a Service Key.

[Native Databricks acceptance](docs/lakehouse-native-execution.md) adds a governed analytical lane without replacing PostgreSQL controls. The three-company **Spark 4.2.0/Delta pilot passed** independent nine-metric reconciliation, late corrections, replay, incremental Silver/full-snapshot parity, time travel and receipt-based recovery after task failure. A separately executed service principal verified its company’s published financial rows; raw reads, publication writes and schema creation were rejected. Native lineage, a failed Delta transaction and CDF checkpoint restart were also executed. [Actual runs, source hashes, failures and cleanup](docs/evidence/lakehouse-native/2026-11-14/README.md). Inputs use the preserved synthetic contract and expected admission state. Native HubSpot reads are a separate evidence set. Larger native workloads remain gated on measured consumption; the existing SQL warehouse stays stopped.

**Two deliberately separate scenarios:** the default selected-month correctness fixture preserves its USD $550,000 bookings and verified exceptions. The optional [annual operating scenario](docs/annual-scenario.md) generates twelve months for the same three companies, with assumed gross billing profiles of $8.4M, $12.6M and $6.3M. Neither scenario claims recognized annual revenue. Acquisition-effective exclusions and held companies prevent unsupported portfolio reporting.

## Quick start with Docker

With Docker Engine 28+ and Compose V2, run from this repository:

```text
docker compose up --build
```

Wait for `ready`, then open **http://127.0.0.1:8592/console**. Retrieve your fresh private sponsor login in a separate terminal:

```text
docker compose exec demo python -m onboarding.portable credentials --user sponsor
```

Startup runs real PostgreSQL, independent HTTP contracts and validated original/restated dbt publications. The console is host-loopback only; databases and internal APIs are not published. Use `docker compose down --volumes --remove-orphans` to remove this disposable demo. Each subsequent startup creates fresh data and credentials. [Guided walkthrough](docs/portable-demo.md) · [Executed packaging evidence and screenshots](docs/evidence/portable/README.md).

## Inspect the operations console

The authenticated local console lets sponsors inspect the portfolio, company leaders see only their company, and a scoped reviewer make actual identity/mapping decisions. Financial drilldowns read validated publications, never working dbt tables. Current admission and historical financial inclusion remain visibly separate.

The screenshot below shows the modernized operations console; the optional annual scenario calculates **USD $22.42M bookings, $20.06M consolidated net invoicing and $15.61M allocated cash** from synthetic source records after reporting exclusions. The default Docker command above opens the selected-period correctness fixture. [Annual console presentation & preserved evidence](docs/evidence/annual-presentation.md) · [Annual launch and exact figures](docs/annual-scenario.md) · [Preserved historical annual evidence](docs/evidence/annual/README.md).

![Modernized Multi-Company Acquisition Onboarding Console — M&A Entity Governance](docs/evidence/console-redesign/after-portfolio-1440.png)

*Fresh presentation capture of the modernized operations console on the selected-period correctness fixture ([before/after gallery & provenance](docs/evidence/console-redesign/README.md)). Historical annual-scenario acceptance capture preserved byte-for-byte: [run01 annual-scenario desktop screenshot](docs/evidence/annual/run01/annual-desktop.png).*

[Run and inspect the console](docs/operations-console.md) · [Browser evidence and screenshots](docs/evidence/pass4/README.md)

## Follow the admission decision

| Synthetic company | Source structures | Demonstrated result |
|---|---|---|
| Cedar Services, LE-CA-01 | HubSpot-style camel-case CRM, LMN-style operations, QuickBooks-style account control | Clean source intake and reviewed crosswalks can pass admission |
| Meridian Facilities, LE-US-02 | Salesforce-style CRM, Aspire-style operations, NetSuite-style account control | Different local states normalize without changing their original records |
| Summit Operator, LE-CA-03 | Legacy CRM, operations and finance snapshots | Held identity is explicitly reviewed; a wrong-entity event stays invalid; corrected source facts and mapping resnapshot permit admission |

All companies deliberately reuse local ID `100` and the same customer trade name. Scoped, explicitly reviewed crosswalks keep their customer accounts distinct. Name similarity never creates a link or merges finance accounts.

The admission projection includes only currently admitted companies and retains each held company's exceptions, local definitions and source lineage. Its metric is a **count of scoped customer accounts**, not deduplicated global parties, financial consolidation, revenue or cash. CRM Won maps to a qualified commercial state and proves none of those financial outcomes. Pass 3 supplies separate source-linked financial reports under an explicit reporting policy.

## Measured multi-company failure isolation

A separate deterministic workload exercises **3, 10, 25 and 50 synthetic companies**, preserving both original three-company scenarios. Real PostgreSQL, independently persisted HTTP source feeds, the handoff receiver and dbt run through company-scoped identity, overlapping local IDs, source outages, conflicting events, exhausted retries and late financial corrections.

The 50-company workload includes **149 scoped customer accounts**. Healthy companies continue onboarding while another company's source is down or company lock is held. A missing reviewed financial fact still blocks consolidated publication; held and pending businesses do not become unsupported zeroes or contaminate parent totals. These finite observations do not establish production capacity, physical company isolation or native vendor integration.

[Multi-company console presentation & preserved evidence](docs/evidence/multi-company-presentation.md) · [Preserved 50-company acceptance record](docs/evidence/multi-company/README.md) · [Reproduction and architectural limits](docs/multi-company-acceptance.md).

## Architecture

```mermaid
%%{init: {"theme":"base","themeVariables":{"background":"#10101D","primaryColor":"#2A2A3D","primaryTextColor":"#F0F0FF","primaryBorderColor":"#7C7CAF","lineColor":"#B8B8FF","textColor":"#F0F0FF","secondaryColor":"#181825","tertiaryColor":"#2E2E45","fontFamily":"IBM Plex Sans, Arial, sans-serif","fontSize":"15px","edgeLabelBackground":"#10101D"}}}%%
flowchart LR
  S[Local source contract] --> A[Authenticated intake API]
  A --> M[(Immutable messages and delivery journal)]
  M --> V[Reviewed mapping and legal-entity validation]
  V --> C[(Scoped canonical crosswalks)]
  C --> N[Owned fields and normalized lifecycle]
  V --> Q[(Quarantine and original evidence)]
  R[Scoped reviewer identity] --> V
  R --> Q
  N --> G[Admission gate]
  B[(Reviewed source inventories)] --> G
  Q --> G
  G --> P[Source-linked portfolio projection]
  G --> O[(Durable handoff intent)]
  O --> D[Bounded dispatcher]
  D --> H[Independent HTTP receiver]
  H --> E[(Separate receiver database)]
  E --> F[Receipt and business-record readback]
  F --> D
```

PostgreSQL owns registry, mapping versions, crosswalks, raw messages, normalized fields, exceptions and admission observations. Company-scoped transaction locks serialize intake and admission. Duplicate delivery preserves the original event and creates no additional business record. A repeated event ID with different content is retained as a conflict and blocks readiness.

The gate compares exact expected source IDs, revisions and raw content hashes, validates active mapping versions, and checks normalized fields and provenance against source records. Equal row counts and a persisted ready flag are insufficient. New source facts invalidate prior readiness until coverage is reviewed again. Missing source coverage remains unknown rather than becoming zero.

[Admission contract](docs/admission-contract.md) · [Review and execution controls](docs/governed-execution.md) · [Financial reporting](docs/financial-reporting.md) · [Pass ledger](docs/progress.md)

## Run the complete local slice

Use Python 3.12 and PostgreSQL 17 binaries, including `initdb` and `pg_ctl`. No vendor credentials are required.

```text
python -m venv .venv
# Activate .venv using your operating system's command.
python -m pip install -r requirements.lock
python -m pip install --no-deps --no-build-isolation -e .
# Set PG_BIN to the PostgreSQL bin directory, or put the binaries on PATH.
python -m onboarding.demo --workspace .local/demo-01 --output .local/demo-01.json
python -m onboarding.pass2_demo --workspace .local/pass2-01 --output .local/pass2-01.json
python -m onboarding.financial_demo --workspace .local/finance-01 --output .local/finance-01.json
```

Each command starts isolated PostgreSQL databases and real loopback HTTP processes, sends actual requests, writes a source-linked JSON summary and stops its resources. The second demonstrates explicit review, mapping version 2, separate business facts, a receiver commit followed by a lost response, independent readback and duplicate prevention. It requires a fresh workspace and output path. Local credentials are generated privately, never printed or committed. Never use a client or production database.

```text
python scripts/verify.py --workspace .local/verify-01 --output .local/evidence-01
python scripts/check_repository.py
```

On Windows, set `PG_BIN` with `$env:PG_BIN='C:/path/to/PostgreSQL/bin'`. On macOS/Linux, use `export PG_BIN=/path/to/postgresql/bin`. Run as an ordinary local user; PostgreSQL `initdb` rejects root. CI instead supplies a disposable PostgreSQL service and creates fresh random databases and restricted roles.

## Executed evidence and boundaries

The original [Pass 1 acceptance](docs/evidence/pass1/README.md) preserves its **23 passing tests** and standalone PostgreSQL/HTTP demonstration byte for byte. [Pass 2 acceptance](docs/evidence/pass2/README.md) records **39 passing tests**, governed review, resnapshot and independently receipted execution. Each record pins its actual implementation revision and source hashes. GitHub CI checks the archived artifacts and reruns local acceptance without vendor credentials.

Pass 1 includes identity ambiguity, legal-entity rejection, source ownership, lifecycle normalization, replay, concurrent duplicate delivery, source coverage, mapping versions, immutable evidence and reconciliation-based admission. The source identity can ingest only its own company/system; the sponsor identity is read-only; a separate controller identity may request the computed admission check. The ingestion database role cannot change registry identity, mappings, baselines or crosswalks.

Pass 2 uses separate source, controller and reviewer API identities, plus a separate PostgreSQL receiver database and login. Rejected review decisions, original quarantine and source versions remain immutable. Revised mappings require exact reviewed coverage and rebuild normalized fields; stale decisions fail closed. A wrong legal entity requires legitimate corrected source intake, not identity approval.

The outbox freezes content and idempotency identity, persists at most three dispatch attempts, and verifies both the receiver receipt and its separately queried business record. A genuine worker termination is also tested. Unknown readback is not evidence of absence. Recovering a historical commit does not authorize a new write. These finite controls do not establish universal exactly-once execution or production reliability.

**Opportunity won, work-order completion and finance-account verification are distinct facts. None establishes revenue, invoice settlement or cash.** The receiver creates an internal synthetic onboarding handoff, not a vendor job or financial transaction. Pass 3 adds actual financial source contracts and reconciliation; the handoff itself supplies none of those financial facts.

Initial fixture mappings are installed by the trusted local harness. Subsequent decisions use a separately authenticated synthetic reviewer, not a claimed independent human approval. The controller cannot override failed checks. Tokens, role separation and loopback HTTP are demonstration controls, not production SSO/TLS, per-brand database RLS or protection against a compromised host administrator. Native acquisition ingestion, CDC continuity, statutory consolidation and production SSO/RLS remain outside this delivery; the separate HubSpot lane verifies bounded object reads only.

## Financial reporting and restatement

[Pass 3](docs/financial-reporting.md) runs nine real PostgreSQL dbt models and an independently calculated Python oracle. The synthetic selected-month scenario produces **USD 368,000 consolidated net invoicing, USD 363,000 ERP postings and USD 230,000 allocated cash**. A USD 5,000 posting discrepancy and an unsupported USD 8,000 intercompany candidate stay open. USD 20,000 is eliminated only with exact bilateral document evidence.

A late January source correction yields a new reporting version with **USD 388,000 consolidated net invoicing and USD 383,000 postings**; cash remains unchanged. The original report and source revisions survive. A deliberately unbalanced candidate fails real dbt data tests and cannot publish. Reports use source-observation cutoffs plus captured admission state; no recognized revenue or commercial outcome is claimed.

**Preserved Pass 3 acceptance: 50 passing tests, both validated dbt builds and all three standalone demos.** [Pass 3 execution, oracle comparisons and rejected evidence](docs/evidence/pass3/run02/README.md). The same financial publications now back the role-scoped browser console. Browsing, changing reporting versions and reviewing admission do not dispatch business-system writes.

## Open the local application

After the pinned setup above:

```text
python -m onboarding.console_demo --workspace .local/console-01 --serve
```

The command prepares real source/financial records and prints a loopback URL plus the generated private credentials-file path. Sign in with the corresponding sponsor, company-leader or reviewer credentials; stop with Ctrl+C to clean up. No shared password or credential is embedded in the UI. Chromium is required only for automated browser acceptance; follow the [workspace-path installation instructions](docs/operations-console.md).

**Pass 5 acceptance: 62 regression tests, 53 real-browser checks, seven route-verified screenshots and seven accessibility scans with no violations or unresolved checks.** The [independent adversarial acceptance record](docs/evidence/pass5/README.md) documents the tested boundaries, direct HTTP/database negatives, separate financial recalculation and one corrected browser-evidence synchronization defect. Earlier evidence remains byte-for-byte unchanged; the [Pass 4 record](docs/evidence/pass4/README.md) remains historical.

**Decision: ready for the stated local synthetic scope.** No material authorization, financial correctness or replay-safety failure was demonstrated. Production SSO/TLS/RLS, native connectors, statutory accounting and universal exactly-once execution remain outside the demonstrated scope. This is an independent AI-led assessment, not independent human security certification. The original implementation is merged; the portable extension is submitted separately for review. No deployment is authorized.
