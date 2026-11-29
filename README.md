### Raul de Maio

I build tools for mathematical modeling, data analysis, and agent-assisted engineering, with explicit assumptions, testable boundaries, and documented trade-offs.

### Data Products & Decision Tools

- **[finance-os · GBI planner](https://github.com/radema/finance-os)** — Local investing prototype: goals, transactions, and market assumptions feed deterministic and Monte Carlo projections. A pure calculation engine sits behind a local REST API and React UI; SQLite keeps records on your machine. (`TypeScript`)
- **[Healthcare Accessibility Heatmap](https://openrisk.vercel.app/)** — Interactive map of access to Italian emergency hospitals. The [build retrospective](https://errediemme.substack.com/p/vibe-coding-a-data-product) explains the routing pipeline, data-quality interventions, and why the initial API architecture was excessive.
- **[datascience-personal-templates](https://github.com/radema/datascience-personal-templates)** — Cookiecutter starter separating raw data, features, model inputs, and reports, with Conda setup, pytest, notebook linting, and documentation commands. A lightweight starting point for personal experiments. (`Python`)

### Numerical Methods & Machine Learning

- **[matrix_balancing](https://github.com/radema/matrix_balancing)** — Reconcile matrices with target row and column totals using RAS, GRAS, and MRGRAS implementations, with dense/sparse operations and controlled shocks. [Algorithms](https://github.com/radema/matrix_balancing/blob/main/src/ras_balancer/core.py) · [Tests](https://github.com/radema/matrix_balancing/tree/main/tests). (`NumPy`, `SciPy`)
- **[jem-credit-risk](https://github.com/radema/jem-credit-risk)** — Credit-risk experiment combining relational feature aggregation, chunked training, and a latent-space Joint Energy-Based Model. A tabular autoencoder gives the Langevin sampler a continuous space to explore. [Architecture](https://github.com/radema/jem-credit-risk/blob/master/docs/architecture/ARCHITECTURE.md) · [Companion essay](https://errediemme.substack.com/p/oltre-gli-llm-perche-ho-costruito). (`Polars`, `PyTorch`)
- **[kaggle-store-sales-ts](https://github.com/radema/kaggle-store-sales-ts)** — Retail forecasting experiment: Ridge models the trend, LightGBM learns residuals, and closure rules gate predictions. Includes a separate experimental graph-model track and a [temporal validation harness](https://github.com/radema/kaggle-store-sales-ts/tree/master/src/validation). (`scikit-learn`, `LightGBM`)

### Agent Tooling & Document Intelligence

- **[skill-manager](https://github.com/radema/skill-manager)** — CLI for fetching, syncing, and removing local skill collections from GitHub; sparse checkout retrieves the `skills/` directory by default. [Integration tests](https://github.com/radema/skill-manager/blob/master/tests/test_integration.py) exercise Git operations against local fixtures. (`Python`)
- **[agent_cookbook](https://github.com/radema/agent_cookbook)** — Document-intelligence lab, built as notebooks rather than a packaged library: Docling parses PDFs, LlamaIndex retrieves and reranks chunks, and Pydantic structures responses. [Event-based RAG workflow](https://github.com/radema/agent_cookbook/blob/main/notebook/src/RAGWorkflow.py). (`Python`)

### Writing & Technical Notes

- **[Un anno con i coding agents: ora il collo di bottiglia sono io](https://errediemme.substack.com/p/un-anno-con-i-coding-agents-ora-il)** — A year of changing agent workflows: what I retired, what needed maintenance, and where human decisions remain essential. *Italian.*
- **[GEAS-AI postmortem](https://github.com/radema/geas-ai#-project-post-mortem-lessons-learned)** — An archived governance experiment using signed specifications and evidence ledgers; why I concluded that Git and GPG already covered much of the intended value.
- **[Preserving trade history while introducing explicit cash](https://github.com/radema/finance-os/blob/main/.scratch/gbi-v1/adr/0001-bucket-cash-ledger.md)** — A short architecture decision on keeping historical trades intact while making cash movements explicit and replayable.

---

[Substack · ErreDiEmme](https://errediemme.substack.com/) · [LinkedIn](https://www.linkedin.com/in/rauldemaio/)
