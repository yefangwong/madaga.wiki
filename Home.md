# Welcome to the Madaga / Cornelius Service Platform (CSP) Wiki

**Madaga** is the open-source reference repository for the **Cornelius Service Platform (CSP)** and its flagship enterprise demo portal **HR@IS (Human Resource AI Information System)** — an enterprise-grade, clean-room Java platform combining deterministic BI reporting, Zero-ERD-Leakage Text-to-SQL, and telecom-grade AI compute resource management.

---

## Architecture Evolution & Historical Roadmap (Since June 2012)

Originally envisioned in **June 2012** as the **Cornelius Service Platform (CSP)** architecture roadmap, Madaga has evolved across more than a decade into a modern Clean-Room Java + AI-Native enterprise platform:

![Cornelius Architecture (June 2012)](https://user-images.githubusercontent.com/9351189/187391339-75a2c098-6ca7-4c43-ae61-bd5c4cd1fa5c.png)

> *Platform roadmap originally designed in June 2012 by Mark Wong (yefangwong), later extended with the 2023 Text-to-SQL Synthesizer research (Tamkang University Master's Thesis, DOI: `10.6846/tku202300657`) and the 2026 Zero-ERD + Determinism-First Utility AI Compute architecture.*

---

## Core Architecture Pillars

1. **Cornelius Clean-Room Business Layer (Zero-Spring Pollution)**
   - Outer Spring Facade (`Controller` ➔ Stateless `Facade`) handles HTTP, Security, and `@Transactional`.
   - Core business logic units (`BaseBL`) are **100% pure Java POJOs** following a 5-stage lifecycle with zero `@Autowired` or Spring container imports.
   - Standard open-source domain primitives: `DataPipeline`, `UnitOfWork`, `TxSubmitter`, `ISqlExecutor`, `AppError` / `AppErrors`.
   - Millisecond-level pure **JUnit 5** unit tests (no `@SpringBootTest` in BL tests) and Alibaba P3C static quality gating.

2. **Determinism & Security First · Utility-Grade AI Compute (`ARCH-004`)**
   - AI compute is treated like tap water — natural, metered, guarded, and ready on demand — while **determinism and security always come first**.
   - Runs 100% deterministically on developer laptops (e.g., MacBook Pro) with **standby-by-default compute** (`AI Master Switch = OFF`, primary route = `NONE`) — zero idle local model loading and zero unintended external LLM API calls.
   - Built on **eTOM RM&O** principles under **System Management ➔ Compute Management** (`/manage/compute/*`):
     - **Resource Inventory** (`inventory`) — Multi-node catalog (On-Prem Ollama / Cloud OpenAI-Compatible / Edge vLLM) with encrypted API keys and on-demand health probes.
     - **QoS Monitor** (`qos`) — 24h TTFT, Tokens/s, SLA success rate, and per-module latency breakdown.
     - **Faults & Manual Routing** (`faults`) — Trouble tickets and Community manual primary/fallback switching (supporting `NONE`).
     - **Usage & Quota** (`usage`) — Single-project token rollup, monthly budget meter, and CSV export.
   - Extensible Open-Core SPIs: `IComputeResourceAdapter` & `IComputeRoutingPolicy`.

3. **Zero-ERD-Leakage Semantic Engine & Report Management (`ARCH-001` ~ `ARCH-003`)**
   - **Dual-Layer MDL**: Physical database schema stays strictly on-premise; only sanitized Logical MDL is used for AI reasoning.
   - **Deterministic Report Management** (`/manage/report/builder`): Zero-SQL visual report builder with shuttle column selection, structured filters, Excel preview approval dialog, and `NLP2SQLCompiler` + `LLM-SQL-Guard`.
   - **System Settings** (`/manage/semantic/workbench` & `/manage/semantic/ontology`): Unified tabbed workspace for **Data Source & Field Definitions** and **Domain Semantic Dictionary (Ontology & 2D Word Embedding)**.

4. **CorneliusUI Design System (`ADR-001`)**
   - Framework-agnostic Web Components + semantic CSS (`cui-*` / `--cui-*`) inspired by Apple HIG micro-interactions.

---

## Quick Start

```bash
# Start HR@IS Portal in dev profile (JDK 17+ required)
./run_portal.sh
```

- **Portal Login**: `http://localhost:8080/auth/signUp`
- **Dev-only Admin Swagger UI**: `http://localhost:8080/swagger-ui.html` (requires authenticated Admin role; disabled outside `dev` profile)

---

## Architecture & Documentation Map

- **Design System**: [ADR-001-CorneliusUI-Design-System.md](https://github.com/yefangwong/madaga/blob/develop/docs/ADR-001-CorneliusUI-Design-System.md)
- **NL2SQL Compiler Philosophy**: [ARCH-001-NL2SQL-Compiler-Philosophy.md](https://github.com/yefangwong/madaga/blob/develop/docs/ARCH-001-NL2SQL-Compiler-Philosophy.md)
- **NL2SQL RSI Tree**: [ARCH-002-NL2SQL-RSI-Tree.md](https://github.com/yefangwong/madaga/blob/develop/docs/ARCH-002-NL2SQL-RSI-Tree.md)
- **Zero-ERD Semantic Workbench**: [ARCH-003-Text2SQL-Zero-ERD-Semantic-Workbench.md](https://github.com/yefangwong/madaga/blob/develop/docs/ARCH-003-Text2SQL-Zero-ERD-Semantic-Workbench.md)
- **AI Compute Resource Management Portal**: [ARCH-004-AI-Compute-Resource-Management-Portal.md](https://github.com/yefangwong/madaga/blob/develop/docs/ARCH-004-AI-Compute-Resource-Management-Portal.md)
- **Testing Guide**: [TESTING_GUIDE.md](https://github.com/yefangwong/madaga/blob/develop/docs/TESTING_GUIDE.md)

---

## Community Roadmap

- [x] Cornelius Clean-Room `BaseBL` + `UnitOfWork` / `TxSubmitter` / `DataPipeline` foundation
- [x] Secure Dev-only Admin OpenAPI 3 / Swagger & Persistent Remember-Me authentication
- [x] HR@IS Deterministic Report Management & Settings (Schema Definitions + Ontology Dictionary)
- [x] AI Compute Resource Management Portal (Community MVP + Determinism-First Utility Compute)
- [ ] RBAC Management backend RESTful CRUD (`/api/v1/users`, `/api/v1/roles`, `/api/v1/permissions`)
- [ ] Multi-datasource JDBC metadata discovery & AST-level `LLM-SQL-Guard`
- [ ] Streaming Excel (`SXSSFWorkbook`) & RPA Webhook dispatch

> *Historical Research Archive (2023)*: Lung Tumor Detection experiment.
