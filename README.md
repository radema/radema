<picture>
  <img src="assets/profile-header.svg" alt="Raul de Maio — Data Scientist. Models. Data. Systems." width="100%">
</picture>

I’m a **data scientist** with a background in **mathematical modeling**. I turn complex data and quantitative methods into models, decision tools, and usable data products.

My work connects **data engineering**, **machine learning**, and **practical AI adoption**. The projects below show the implementation, the architectural choices, and what I learned along the way.

[Explore the projects](#selected-work) · [Inside the workflow](#agent-workflows) · [Read the field notes](#writing)

<a name="selected-work"></a>

## 🧭 Selected work

Explore the code, architecture, and lessons behind each project.

<table>
<tr>
<td width="50%" valign="top">
<h3>📈 GBI planner</h3>
<p><a href="https://github.com/radema/finance-os"><img src="assets/planner.svg" alt="Goals → calculation engine → scenarios" width="100%"></a></p>
<p>A local investing prototype connecting portfolio transactions to life goals, deterministic projections, and Monte Carlo scenarios.</p>
<p><strong>Engineering focus:</strong> pure calculations, a local REST API, and SQLite storage; financial records stay on your machine.</p>
<p><code>TypeScript</code> <code>React</code> <code>SQLite</code> · Prototype</p>
<p><a href="https://github.com/radema/finance-os">Code &amp; architecture →</a></p>
</td>
<td width="50%" valign="top">
<h3>🗺️ Healthcare accessibility</h3>
<p><a href="https://openrisk.vercel.app/"><img src="assets/access.svg" alt="Hospital locations → routing → accessibility map" width="100%"></a></p>
<p>An interactive map exploring access to Italian emergency hospitals, built from public health data and routing calculations.</p>
<p><strong>What I learned:</strong> data quality and architecture needed more human judgment than generating the interface.</p>
<p><code>Geospatial</code> <code>Routing</code> · Live demo</p>
<p><a href="https://openrisk.vercel.app/">Explore the map →</a> · <a href="https://errediemme.substack.com/p/vibe-coding-a-data-product">Build retrospective</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>🧮 Matrix balancing</h3>
<p><a href="https://github.com/radema/matrix_balancing"><img src="assets/matrix.svg" alt="Input matrix → RAS balancing → target totals" width="100%"></a></p>
<p>Reconcile matrices with target row and column totals using RAS, GRAS, and MRGRAS, with dense/sparse operations and controlled shocks.</p>
<p><strong>Engineering focus:</strong> numerical algorithms separated from matrix generation and shock utilities.</p>
<p><code>NumPy</code> <code>SciPy</code></p>
<p><a href="https://github.com/radema/matrix_balancing/blob/main/src/ras_balancer/core.py">Algorithms →</a> · <a href="https://github.com/radema/matrix_balancing/tree/main/tests">Tests</a></p>
</td>
<td width="50%" valign="top">
<h3>⚡ Energy-based credit risk</h3>
<p><a href="https://github.com/radema/jem-credit-risk"><img src="assets/energy.svg" alt="Relational tables → latent representation → energy model" width="100%"></a></p>
<p>A credit-risk experiment combining relational feature aggregation, chunked training, and a Joint Energy-Based Model.</p>
<p><strong>Modeling choice:</strong> a tabular autoencoder gives the Langevin sampler a continuous latent space to explore.</p>
<p><code>Polars</code> <code>PyTorch</code> · Experiment</p>
<p><a href="https://github.com/radema/jem-credit-risk">Code →</a> · <a href="https://github.com/radema/jem-credit-risk/blob/master/docs/architecture/ARCHITECTURE.md">Architecture</a> · <a href="https://errediemme.substack.com/p/oltre-gli-llm-perche-ho-costruito">Essay 🇮🇹</a></p>
</td>
</tr>
</table>

## 🔎 How I approach the work

- **Start with the decision and the constraints.** Define the question, data requirements, and assumptions before adding model or infrastructure complexity. The [map retrospective](https://errediemme.substack.com/p/vibe-coding-a-data-product) shows where that matters.
- **Make the result inspectable.** Separate data preparation, modeling, and delivery; expose validation logic and architecture alongside the implementation. See the [credit-risk pipeline](https://github.com/radema/jem-credit-risk/blob/master/docs/architecture/ARCHITECTURE.md).
- **Use AI with active human judgment.** Delegate implementation, review the output, and retire mechanisms that add more overhead than value. The [GEAS-AI postmortem](https://github.com/radema/geas-ai#-project-post-mortem-lessons-learned) records one such decision.

<a name="agent-workflows"></a>

## 🛠️ Agent workflows & reusable tools

> **Behind the workflow · [geas-grimoire](https://github.com/radema/geas-grimoire) 🔒 Private**  
> My reusable agent skills, role definitions, and runtime adapters. Canonical sources stay separate from client installation, with explicit records of what each runtime supports. The [public field notes](https://errediemme.substack.com/p/un-anno-con-i-coding-agents-ora-il) explain how this setup evolved.

| Artifact | What to inspect |
| :--- | :--- |
| 🧰 **[skill-manager](https://github.com/radema/skill-manager)** | A CLI for fetching and syncing skill collections through Git sparse checkout. [Git integration tests](https://github.com/radema/skill-manager/blob/master/tests/test_integration.py). |
| 📄 **[agent_cookbook](https://github.com/radema/agent_cookbook)** | A notebook lab for PDF parsing, retrieval, reranking, and structured responses. [Event-based RAG workflow](https://github.com/radema/agent_cookbook/blob/main/notebook/src/RAGWorkflow.py). |
| 🌱 **[datascience-personal-templates](https://github.com/radema/datascience-personal-templates)** | Cookiecutter starter with staged data folders, Conda setup, pytest, notebook linting, and documentation commands. |
| 🛒 **[kaggle-store-sales-ts](https://github.com/radema/kaggle-store-sales-ts)** | Ridge trend + LightGBM residual forecasting with closure gating; separate experimental graph models. [Temporal validation](https://github.com/radema/kaggle-store-sales-ts/tree/master/src/validation). |

<a name="writing"></a>

## ✍️ Writing & field notes

**[Un anno con i coding agents: ora il collo di bottiglia sono io](https://errediemme.substack.com/p/un-anno-con-i-coding-agents-ora-il)** · 🇮🇹  
A year of changing agent workflows: what I retired, what needed maintenance, and where human decisions remain essential.

**[GEAS-AI: why I archived the experiment](https://github.com/radema/geas-ai#-project-post-mortem-lessons-learned)** · 🇬🇧  
Signed specifications and evidence ledgers—and why I concluded that Git and GPG already covered much of the intended value.

---

<p align="center">
  <strong>Interested in working together?</strong><br><br>
  <a href="https://errediemme.substack.com/"><strong>✉️ Read ErreDiEmme</strong></a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/rauldemaio/"><strong>Let’s connect on LinkedIn ↗</strong></a>
</p>
