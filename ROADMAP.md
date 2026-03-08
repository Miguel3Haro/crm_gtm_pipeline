# CRM / GTM Pipeline Project Roadmap

## 1. Project goal
This project simulates a B2B SaaS company that needs to centralize fragmented CRM, marketing, lifecycle, and spreadsheet-based operations data into a reliable analytics platform. It solves the business problem of inconsistent GTM reporting by building a Python-based ingestion layer, a warehouse modeling layer, tested dbt transformations, and orchestrated delivery of trusted funnel, pipeline, and revenue metrics. The project is designed to show a transition from marketing analytics into engineering work by combining strong GTM domain logic with production-style data ingestion, modeling, testing, orchestration, and documentation practices.

## 2. Technical scope
- Python ingestion framework for API pulls and CSV loads
- Mock or sampled source connectors for CRM, paid media, lifecycle, and ops spreadsheet data
- Raw landing layer with immutable ingestion tables and audit metadata
- Warehouse schema design for raw, staging, core, marts, and monitoring layers
- dbt project for staging normalization, entity modeling, marts, and documentation
- Identity and entity mapping across leads, contacts, accounts, opportunities, campaigns, and customers
- GTM marts for funnel, pipeline, campaign influence inputs, and account revenue reporting
- Data quality tests at ingestion, staging, and business-rule layers
- Orchestration with a modern scheduler such as Prefect, Dagster, or Airflow
- Logging, run metadata capture, and basic alerting hooks
- Local environment management, configuration, and secrets handling
- Portfolio-grade documentation for architecture, assumptions, lineage, and business definitions

## 3. Architecture assumptions
- Source systems:
  - CRM source is HubSpot or Salesforce-style data exposed through mock API responses or exported CSVs
  - Paid media source includes Google Ads and LinkedIn Ads style campaign extracts with inconsistent naming and grain
  - Lifecycle source includes product signups, trial events, subscriptions, and support tickets from CSV or mocked endpoints
  - RevOps source includes manually maintained spreadsheets for lead routing, owner mapping, or target account flags
- Warehouse:
  - Warehouse is PostgreSQL for local-first development because it is easy to run, well understood, and sufficient for a portfolio project
  - Schemas are separated into `raw`, `staging`, `core`, `marts`, and `monitoring`
- Transformation layer:
  - dbt Core is used for SQL-based transformations, tests, exposures, and documentation
  - Business logic is implemented in layered dbt models instead of ad hoc SQL scripts
- Orchestration:
  - Prefect is the default assumption for MVP because it is simpler to stand up locally than Airflow and still demonstrates orchestration concepts
  - Pipelines run on a scheduled cadence with support for parameterized backfills
- Local dev environment:
  - Python project managed with `uv` or `poetry`
  - Local services run through Docker Compose for warehouse and optional orchestration services
  - Environment-specific configuration handled through `.env` files and typed settings
- Deployment approach:
  - Local-first development with a documented path to deploy orchestration and warehouse jobs in a cloud environment later
  - CI runs linting, unit tests, and dbt validation on pull requests
- Testing approach:
  - Python unit tests cover extract, transform, and load utility logic
  - dbt tests cover uniqueness, non-null, accepted values, referential integrity, and business rule assertions
  - Smoke checks validate row counts, freshness windows, and ingestion completeness

## 4. Delivery phases

### Phase 1: Foundation / repo setup
- Goal:
  - Establish a production-style project structure, local development workflow, and clear boundaries between ingestion, transformation, orchestration, and docs.
- Features in that phase:
  - Repository scaffolding and directory layout
  - Python environment setup and dependency management
  - Local warehouse and service bootstrapping
  - Configuration and secrets pattern
  - Initial README, architecture notes, and contribution workflow
- Dependencies:
  - None
- Definition of done:
  - A new contributor can clone the repo, install dependencies, start local services, and understand the project structure from the docs

### Phase 2: Ingestion
- Goal:
  - Build reliable source ingestion patterns for CRM, marketing, lifecycle, and spreadsheet-based ops inputs into a raw landing layer.
- Features in that phase:
  - Source data contracts and extraction specs
  - CRM ingestion module
  - Paid media ingestion module
  - Lifecycle and support ingestion module
  - CSV loader for manual extracts
  - Raw table loader with audit columns and load manifests
- Dependencies:
  - Phase 1 foundation and warehouse connectivity
- Definition of done:
  - Each source can be loaded into raw tables with repeatable runs, source metadata, and basic ingestion validation

### Phase 3: Warehouse + staging
- Goal:
  - Normalize raw inputs into analysis-ready staging models with consistent naming, typing, timestamps, and status fields.
- Features in that phase:
  - Raw-to-staging dbt sources and source freshness rules
  - Staging normalization models for each source
  - Standardized status mappings, date parsing, and campaign field cleanup
  - Deduplication and late-arriving record handling rules
- Dependencies:
  - Phase 2 raw data landed and queryable
- Definition of done:
  - Staging models produce clean, tested, documented source-aligned entities that downstream models can depend on

### Phase 4: Core modeling
- Goal:
  - Build durable business entities and cross-system mappings that reflect how a GTM organization actually operates.
- Features in that phase:
  - Core lead, contact, account, opportunity, campaign, customer, and owner entities
  - Identity resolution and entity mapping across systems
  - Snapshot or history handling for stage changes where needed
  - Shared date and owner dimensions
- Dependencies:
  - Phase 3 staging models and business assumptions for entity precedence
- Definition of done:
  - Core models support stable joins across source systems and expose business-ready entities with documented grain

### Phase 5: Metrics layer
- Goal:
  - Deliver trusted GTM analytics outputs that answer funnel, pipeline, and revenue questions.
- Features in that phase:
  - Lead funnel fact model
  - Opportunity pipeline fact model
  - Campaign performance and influence input mart
  - Account journey and revenue mart
  - Source system completeness and data trust mart
- Dependencies:
  - Phase 4 core entities and business metric definitions
- Definition of done:
  - Stakeholder-facing marts answer key business questions with consistent definitions and test coverage

### Phase 6: Testing + observability
- Goal:
  - Add confidence, debuggability, and operational visibility across ingestion and transformation layers.
- Features in that phase:
  - Python unit tests and integration checks
  - dbt generic and singular tests
  - Pipeline run logging and error capture
  - Freshness, row-count, and null-rate monitors
  - Alerting hooks for failed jobs and broken data contracts
- Dependencies:
  - Phases 2 through 5 in place
- Definition of done:
  - Failed loads and broken assumptions surface quickly with enough metadata to diagnose the issue

### Phase 7: Orchestration
- Goal:
  - Operationalize the end-to-end workflow with scheduling, retries, dependencies, and observable runs.
- Features in that phase:
  - Orchestrated extract-load-transform flow
  - Task dependencies and retries
  - Parameterized backfills
  - Run metadata and SLA-style timing metrics
- Dependencies:
  - Stable ingestion commands, dbt project, and monitoring hooks
- Definition of done:
  - A scheduled pipeline can execute end to end locally and produce a run history that demonstrates reliability concerns

### Phase 8: Docs + polish
- Goal:
  - Package the project so hiring managers and interviewers can understand both the business context and the engineering quality.
- Features in that phase:
  - Final README and architecture diagram
  - dbt docs descriptions and lineage
  - Sample business questions and expected outputs
  - Tradeoff notes, assumptions, and future improvements
- Dependencies:
  - MVP pipeline complete and reasonably stable
- Definition of done:
  - The repository is understandable without a live walkthrough and clearly demonstrates engineering depth, not just reporting logic

## 5. Feature roadmap

### Feature 1: Repo scaffolding and local environment
- Why it matters:
  - This creates the baseline engineering discipline expected in analytics engineering work and makes all later work reproducible.
- Inputs / outputs:
  - Inputs: project requirements, selected tools, local machine setup
  - Outputs: directory structure, dependency manager config, local service definitions, environment templates
- Implementation notes:
  - Separate folders for ingestion, dbt project, orchestration, tests, docs, and sample data
  - Define settings strategy early to avoid hard-coded paths and credentials
  - Keep local setup simple enough to run in one command sequence
- Dependencies:
  - None
- Acceptance criteria:
  - A contributor can install dependencies, start the warehouse, and run a basic project health command

### Feature 2: Source data contracts
- Why it matters:
  - Real GTM data is messy because source ownership is fragmented; contracts force clarity on expected fields, grain, and refresh cadence.
- Inputs / outputs:
  - Inputs: sample CRM exports, ad extracts, lifecycle files, spreadsheet examples
  - Outputs: source inventory, table specs, column expectations, refresh assumptions, known data risks
- Implementation notes:
  - Capture source grain, primary keys, update patterns, and business owner for each dataset
  - Note where source truth conflicts are expected, especially for lifecycle stage and owner fields
- Dependencies:
  - Feature 1
- Acceptance criteria:
  - Each source has a documented contract that can guide ingestion and downstream testing

### Feature 3: CRM ingestion module
- Why it matters:
  - CRM data is the backbone of funnel and pipeline reporting and demonstrates API extraction, pagination, retries, and schema handling.
- Inputs / outputs:
  - Inputs: mocked HubSpot or Salesforce endpoint responses or exported CSVs
  - Outputs: raw CRM tables for leads, contacts, accounts, opportunities, owners, and activities
- Implementation notes:
  - Design for incremental extraction using modified timestamps where possible
  - Preserve raw payload fields and ingestion metadata for traceability
  - Treat activities as optional for MVP if they add too much complexity
- Dependencies:
  - Features 1 and 2
- Acceptance criteria:
  - CRM entities land in raw tables with consistent audit fields and repeatable extraction behavior

### Feature 4: Paid media ingestion module
- Why it matters:
  - Marketing source data introduces common GTM problems such as inconsistent campaign names, shifting grains, and attribution ambiguity.
- Inputs / outputs:
  - Inputs: mock LinkedIn Ads and Google Ads extracts
  - Outputs: raw campaign, ad group, spend, click, and conversion tables
- Implementation notes:
  - Start with daily-grain extracts instead of full ad hierarchy if needed for MVP
  - Preserve source campaign identifiers and naming variants to support later mapping
- Dependencies:
  - Features 1 and 2
- Acceptance criteria:
  - Paid media data lands in raw tables with source provenance and can be joined to campaign mapping logic later

### Feature 5: Lifecycle and support ingestion module
- Why it matters:
  - Product signups, subscription changes, and support interactions show whether leads become active customers and help tie GTM to downstream outcomes.
- Inputs / outputs:
  - Inputs: signup events, subscription status extracts, support ticket CSVs
  - Outputs: raw lifecycle and support tables
- Implementation notes:
  - Keep event grain explicit and avoid flattening into account-level snapshots too early
  - For MVP, prioritize signup and subscription status over full event streams
- Dependencies:
  - Features 1 and 2
- Acceptance criteria:
  - Lifecycle tables load with consistent timestamps, entity IDs, and source metadata

### Feature 6: CSV extract loader
- Why it matters:
  - Spreadsheet-driven ops workflows are common in RevOps environments; supporting them makes the project realistic.
- Inputs / outputs:
  - Inputs: CSV files for owner mappings, target account lists, campaign taxonomy, or manual lead dispositions
  - Outputs: raw ops tables with file-level metadata
- Implementation notes:
  - Validate headers and required columns before load
  - Store file name, load time, and checksum for auditability
- Dependencies:
  - Features 1 and 2
- Acceptance criteria:
  - CSV loads are repeatable, validated, and traceable to a specific input file

### Feature 7: Raw table loader and audit framework
- Why it matters:
  - Raw landing discipline is a core engineering signal because it separates extraction fidelity from downstream business logic.
- Inputs / outputs:
  - Inputs: extracted source payloads
  - Outputs: raw tables, load manifests, ingestion logs, failure records
- Implementation notes:
  - Standardize columns such as `ingested_at`, `source_system`, `load_id`, `record_hash`, and extraction window
  - Decide whether raw tables are append-only or overwrite-by-batch per source
- Dependencies:
  - Features 3 through 6
- Acceptance criteria:
  - All sources land through a shared load pattern with consistent metadata and basic failure handling

### Feature 8: Staging normalization models
- Why it matters:
  - Staging is where messy source data becomes standardized and usable for cross-system modeling.
- Inputs / outputs:
  - Inputs: raw source tables
  - Outputs: clean staging models with normalized field names, types, enums, and timestamps
- Implementation notes:
  - Apply source-specific cleanup but keep business logic minimal
  - Standardize common GTM fields such as lead source, lifecycle stage, owner, and campaign name
- Dependencies:
  - Feature 7
- Acceptance criteria:
  - Each raw source has a documented staging model with source tests and clean column conventions

### Feature 9: Identity resolution and entity mapping
- Why it matters:
  - This is the heart of realistic GTM data engineering because source systems disagree on who the customer is and how records should connect.
- Inputs / outputs:
  - Inputs: staged leads, contacts, accounts, opportunities, lifecycle users, and mapping files
  - Outputs: resolved entity keys and mapping tables for person, account, and campaign relationships
- Implementation notes:
  - Define precedence rules for email, CRM IDs, domain matching, and manual overrides
  - Keep mapping logic explicit and documented; do not hide assumptions inside downstream marts
- Dependencies:
  - Feature 8 and source contract decisions
- Acceptance criteria:
  - Leads, contacts, accounts, and customer records can be joined through stable surrogate or resolved business keys

### Feature 10: Core business entity models
- Why it matters:
  - Core entities provide the reusable semantic layer that downstream marts depend on.
- Inputs / outputs:
  - Inputs: staging models and mapping tables
  - Outputs: core dimensions or entities for leads, contacts, accounts, opportunities, campaigns, owners, customers, and dates
- Implementation notes:
  - Declare model grain explicitly for each entity
  - Separate entity state from event history where appropriate
- Dependencies:
  - Features 8 and 9
- Acceptance criteria:
  - Core entities expose stable keys, current attributes, and documented relationships for analytics use

### Feature 11: Lead funnel fact model
- Why it matters:
  - This answers where leads drop off and whether acquisition sources create qualified demand, which is central to GTM reporting.
- Inputs / outputs:
  - Inputs: core lead, contact, account, campaign, and lifecycle stage data
  - Outputs: funnel fact table by lead, stage transition, and reporting date
- Implementation notes:
  - Decide whether the fact is snapshot-based, event-based, or both
  - Track timestamps for MQL, SQL, SAL, and opportunity creation where available
- Dependencies:
  - Feature 10
- Acceptance criteria:
  - The model supports conversion rate analysis by source, campaign, segment, and time

### Feature 12: Opportunity pipeline fact model
- Why it matters:
  - Pipeline metrics are how GTM teams evaluate revenue impact, not just top-of-funnel volume.
- Inputs / outputs:
  - Inputs: core opportunity, account, owner, and lifecycle data
  - Outputs: pipeline fact model for created pipeline, stage progression, win/loss, amount, and velocity
- Implementation notes:
  - Include both current-state and created-date views if feasible
  - Align definitions for pipeline creation and closed revenue carefully
- Dependencies:
  - Feature 10
- Acceptance criteria:
  - The model supports reporting on pipeline creation, conversion, velocity, and revenue by source and account segment

### Feature 13: Campaign performance mart
- Why it matters:
  - This connects marketing effort to downstream outcomes without overselling attribution sophistication.
- Inputs / outputs:
  - Inputs: paid media data, campaign mapping, leads, and opportunities
  - Outputs: campaign mart with spend, responses, influenced leads, qualified pipeline, and revenue inputs
- Implementation notes:
  - Keep attribution logic intentionally modest for MVP, such as first-touch or simple influence flags
  - Document limitations where campaign IDs do not align cleanly across sources
- Dependencies:
  - Features 4, 9, 10, 11, and 12
- Acceptance criteria:
  - The mart supports campaign-level comparison of spend against pipeline and revenue-oriented outcomes

### Feature 14: Account journey and revenue mart
- Why it matters:
  - B2B SaaS reporting often needs an account-level view across acquisition, opportunity creation, conversion, and customer value.
- Inputs / outputs:
  - Inputs: accounts, contacts, opportunities, subscriptions, and support data
  - Outputs: account-level reporting mart
- Implementation notes:
  - Focus on one record per account with rollups for engagement, opportunity, and customer status
  - Include flags for target account membership and source-system completeness
- Dependencies:
  - Features 5, 9, 10, and 12
- Acceptance criteria:
  - The mart explains how accounts move from initial acquisition through customer state

### Feature 15: Data quality test suite
- Why it matters:
  - Testing is the clearest line between analyst-style transformation work and engineering-grade pipeline work.
- Inputs / outputs:
  - Inputs: source contracts, staging models, core models, marts
  - Outputs: automated tests, failure reporting, documented expectations
- Implementation notes:
  - Cover schema tests, relationship tests, freshness checks, and business rule assertions
  - Include tests for known GTM risks such as duplicate leads, orphaned opportunities, and invalid stage sequences
- Dependencies:
  - Features 2, 8, 10, 11, and 12
- Acceptance criteria:
  - Test runs catch both technical defects and obvious business logic regressions before outputs are trusted

### Feature 16: Orchestration jobs
- Why it matters:
  - Orchestration shows that the project is an operational system, not a collection of scripts.
- Inputs / outputs:
  - Inputs: ingestion commands, warehouse load tasks, dbt runs and tests
  - Outputs: scheduled flows, retry logic, run metadata, backfill support
- Implementation notes:
  - Keep the DAG or flow simple for MVP: extract/load, dbt run, dbt test, notify
  - Use task-level observability instead of overbuilding infrastructure
- Dependencies:
  - Features 3 through 15
- Acceptance criteria:
  - One command or schedule can run the pipeline end to end with recorded task outcomes

### Feature 17: Logging and alerting hooks
- Why it matters:
  - Reliability is not credible without evidence that failures are captured and visible.
- Inputs / outputs:
  - Inputs: pipeline task outcomes, test failures, source anomalies
  - Outputs: structured logs, run summaries, optional Slack or email-style alert hooks
- Implementation notes:
  - Start with local logs and summary tables in the warehouse
  - Make alert channels optional in MVP if they require external accounts
- Dependencies:
  - Features 7, 15, and 16
- Acceptance criteria:
  - A failed ingestion or test produces actionable run metadata and a visible failure signal

### Feature 18: Documentation site / README / dbt docs
- Why it matters:
  - Strong docs make the project legible to hiring managers and prove that data definitions are intentional.
- Inputs / outputs:
  - Inputs: architecture decisions, model descriptions, metric definitions, lineage
  - Outputs: final README, dbt docs, architecture summary, sample business questions
- Implementation notes:
  - Explain both the business context and the engineering decisions
  - Include known limitations and what is intentionally simplified
- Dependencies:
  - Features 1 through 17
- Acceptance criteria:
  - A reviewer can understand the system, the model lineage, and the business outputs without a live demo

## 6. Active tasks table

| ID | Phase | Task | Description | Priority | Dependency | Deliverable | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A-01 | Foundation | Define project architecture | Finalize warehouse, orchestration, package manager, schema layout, and local runtime assumptions | High | None | Architecture decisions documented in repo | Ready |
| A-02 | Foundation | Scaffold repo structure | Create folders for ingestion, dbt, orchestration, tests, docs, and sample data | High | A-01 | Working project skeleton | Ready |
| A-03 | Foundation | Set up local environment | Configure dependency management, environment files, Docker services, and developer commands | High | A-02 | Reproducible local setup | Ready |
| A-04 | Foundation | Draft source inventory | Enumerate CRM, ads, lifecycle, and ops datasets with grain, keys, cadence, and owner | High | A-01 | Source contract draft | Ready |
| A-05 | Ingestion | Design raw ingestion standard | Define audit columns, batch strategy, naming conventions, and error handling pattern | High | A-03, A-04 | Raw ingestion spec | Ready |
| A-06 | Ingestion | Build CRM source prototype | Implement first extractor against mock CRM data and land initial raw tables | High | A-05 | Raw CRM tables | Ready |
| A-07 | Ingestion | Build CSV loader prototype | Implement validated file loading for manual ops extracts and mapping files | Medium | A-05 | Raw CSV ingestion path | Ready |
| A-08 | Warehouse + staging | Define warehouse schemas and dbt sources | Set up raw, staging, core, marts, and monitoring schemas plus dbt source definitions | High | A-03, A-06, A-07 | Warehouse schema baseline | Ready |
| A-09 | Warehouse + staging | Create first staging models | Normalize CRM lead/contact/account data into clean staging models | High | A-08 | Initial staging layer | Ready |
| A-10 | Core modeling | Draft entity resolution rules | Document and prototype matching logic for person and account identities across systems | High | A-04, A-09 | Mapping rules and model design | Ready |

## 7. Scoped tasks table

| ID | Area | Task | Description | Why It Matters | Complexity | Dependency | Included Now (Y/N) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S-01 | Foundation | Architecture decision record | Capture tool choices, tradeoffs, and MVP boundaries | Prevents churn and shows engineering intent | Low | None | Y |
| S-02 | Foundation | Project skeleton | Create directories and naming conventions for ingestion, dbt, orchestration, tests, docs, and data | Establishes maintainable structure | Low | S-01 | Y |
| S-03 | Foundation | Local runtime setup | Stand up Postgres, environment management, and bootstrap commands | Makes the project reproducible | Medium | S-02 | Y |
| S-04 | Contracts | Source inventory | Document all input datasets with grain, keys, update patterns, and data owners | Drives ingestion and testing design | Medium | S-01 | Y |
| S-05 | Contracts | Metric definitions | Define MQL, SQL, pipeline created, influenced opportunity, and customer metrics | Prevents business logic drift | Medium | S-04 | Y |
| S-06 | Ingestion | CRM extractor | Pull or simulate CRM objects and load raw tables | Core GTM system ingestion | Medium | S-03, S-04 | Y |
| S-07 | Ingestion | Paid media extractor | Pull or simulate campaign performance data | Enables marketing-to-pipeline analysis | Medium | S-03, S-04 | Y |
| S-08 | Ingestion | Lifecycle extractor | Load signup, subscription, and support data | Connects acquisition to downstream outcomes | Medium | S-03, S-04 | Y |
| S-09 | Ingestion | CSV loader | Load spreadsheet-based mappings and ops data | Reflects real RevOps workflows | Low | S-03, S-04 | Y |
| S-10 | Ingestion | Raw audit framework | Add load IDs, timestamps, source metadata, and record checksums | Supports traceability and debugging | Medium | S-06, S-07, S-08, S-09 | Y |
| S-11 | dbt staging | CRM staging models | Clean and standardize CRM raw tables | Makes source data usable | Medium | S-10 | Y |
| S-12 | dbt staging | Marketing staging models | Standardize campaign and spend data | Prepares attribution and performance marts | Medium | S-10 | Y |
| S-13 | dbt staging | Lifecycle staging models | Clean signup, subscription, and support entities | Supports customer journey analysis | Medium | S-10 | Y |
| S-14 | Core modeling | Identity resolution layer | Resolve person and account entities across systems | Required for realistic GTM joins | High | S-11, S-12, S-13 | Y |
| S-15 | Core modeling | Core entity models | Build reusable lead, contact, account, opportunity, campaign, owner, and customer entities | Creates semantic foundation | High | S-14 | Y |
| S-16 | Marts | Lead funnel fact | Track lead stage movement and conversion | Answers funnel drop-off questions | Medium | S-15, S-05 | Y |
| S-17 | Marts | Opportunity pipeline fact | Track created pipeline, stage progression, and wins | Answers revenue-impact questions | Medium | S-15, S-05 | Y |
| S-18 | Marts | Campaign performance mart | Tie spend and campaign activity to qualified pipeline and revenue inputs | Shows GTM business value | High | S-12, S-16, S-17 | Y |
| S-19 | Marts | Account journey mart | Roll up account acquisition, pipeline, and customer outcomes | Matches B2B reporting workflows | High | S-13, S-15, S-17 | Y |
| S-20 | Quality | dbt schema tests | Add uniqueness, non-null, accepted values, and relationship tests | Baseline data trust | Medium | S-11, S-12, S-13, S-15 | Y |
| S-21 | Quality | Business rule tests | Assert valid funnel sequences, nonnegative revenue, and expected completeness | Distinguishes engineering-grade outputs | Medium | S-16, S-17, S-18 | Y |
| S-22 | Quality | Source freshness checks | Monitor late or missing source loads | Surfaces unreliable upstream systems | Low | S-10 | Y |
| S-23 | Orchestration | End-to-end flow | Schedule extract, load, transform, and test jobs | Operationalizes the platform | Medium | S-06 through S-22 | Y |
| S-24 | Observability | Run logging | Persist run metadata, task status, and failure details | Makes debugging credible | Medium | S-23 | Y |
| S-25 | Observability | Alerting hook | Send notifications for failed loads or tests | Demonstrates reliability patterns | Low | S-24 | N |
| S-26 | Docs | README and architecture diagram | Explain data flow, assumptions, and setup | Improves portfolio readability | Low | S-23 | Y |
| S-27 | Docs | dbt docs coverage | Add model descriptions, tests, and lineage metadata | Shows documentation discipline | Low | S-15, S-16, S-17, S-18, S-19 | Y |
| S-28 | Delivery | CI pipeline | Run lint, unit tests, and dbt validation on commit or PR | Shows software delivery maturity | Medium | S-03, S-20 | Y |
| S-29 | V2 | Historical snapshots | Track opportunity and lifecycle stage history with snapshots | Enables time-accurate conversion analysis | High | S-15 | N |
| S-30 | V2 | Advanced attribution model | Add multi-touch or weighted influence logic | Improves marketing analytics depth | High | S-18 | N |
| S-31 | V2 | Reverse ETL simulation | Push scored or enriched records back to a CRM-like target | Expands into operational analytics | High | S-15, S-23 | N |
| S-32 | V2 | Data contract validation service | Validate source payloads against explicit schemas before load | Strengthens ingestion reliability | Medium | S-10 | N |

## 8. MVP definition
The minimum credible version of this project should include a working local warehouse, a Python ingestion layer for at least one CRM source plus one paid media or lifecycle source, a raw landing pattern with audit metadata, dbt staging and core models, at least two business marts, automated tests, and an orchestrated end-to-end run. The MVP should answer concrete GTM questions such as lead-to-opportunity conversion by source, pipeline created by campaign or channel, and account progression into customer status. It should also include enough documentation that a reviewer can understand the system design, model lineage, key assumptions, and reliability approach without asking for a walkthrough.

## 9. V2 / stretch scope
- Add slowly changing or snapshot-based history for lifecycle stage and opportunity stage movement
- Introduce a stronger campaign attribution model with explicit tradeoffs and limitations
- Add CI and deployment automation for cloud execution instead of local-only runs
- Expand observability with alert routing, anomaly thresholds, and run dashboards
- Add reverse ETL or activation-style outputs for sales or marketing operational use cases
- Introduce stricter schema validation and contract enforcement at ingestion time
- Add more realistic product usage events for customer expansion and retention analysis

## 10. Portfolio positioning notes
For analytics engineer roles, position this as a full-stack analytics engineering project that starts with messy source ingestion and ends with tested dbt models, semantic business entities, and reliable marts. Emphasize layered modeling, data contracts, test coverage, orchestration, and documentation discipline.

For BI engineer roles, frame it as a warehouse-backed GTM analytics foundation that turns inconsistent CRM, campaign, and lifecycle data into trusted funnel and pipeline reporting. Emphasize metric definition, dimensional modeling, and stakeholder-oriented marts rather than dashboarding alone.

For GTM data engineer roles, lead with the cross-system integration problem: CRM, ads, lifecycle, and spreadsheet-based ops data rarely align cleanly. Emphasize identity resolution, campaign mapping, raw ingestion design, data quality handling, and operational reliability.

For RevOps or revenue data engineer roles, describe it as a revenue data platform project built around account, opportunity, and lifecycle truth. Emphasize business process messiness, stage definition logic, owner mapping, source reliability analysis, and the ability to produce trusted pipeline and revenue reporting from imperfect systems.

Across resume, LinkedIn, and interviews, the strongest positioning is that this project uses prior marketing analytics domain knowledge as an advantage, but the value is in showing engineering growth: building extract-load patterns, modeling layered warehouse structures, codifying business logic in dbt, enforcing tests, orchestrating runs, and documenting assumptions like a production system.
