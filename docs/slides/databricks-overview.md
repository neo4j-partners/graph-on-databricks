---
marp: true
theme: default
paginate: true
---

<style>
section {
  --marp-auto-scaling-code: false;
}

li {
  opacity: 1 !important;
  animation: none !important;
  visibility: visible !important;
}

/* Disable all fragment animations */
.marp-fragment {
  opacity: 1 !important;
  visibility: visible !important;
}

ul > li,
ol > li {
  opacity: 1 !important;
}

/* Section divider slides */
section.divider {
  display: flex;
  flex-direction: column;
  justify-content: center;
  background: #0f172a;
  color: #e2e8f0;
}

section.divider h1 {
  color: #f8fafc;
  font-size: 2.1em;
  border: none;
}

section.divider p {
  color: #cbd5e1;
  font-size: 1.05em;
}

section.divider::after {
  color: #94a3b8;
}
</style>

# Databricks Main Services

The main Databricks products behind each layer of the stack.

<style scoped>
.see-also { position: absolute; bottom: 70px; left: 78px; font-size: 0.6em; color: #64748b; }
</style>

<p class="see-also">For a general overview of the hyperscalers, see <a href="https://neo4j-partners.github.io/aws-starter/hyperscaler-overview.html">Cloud Data and AI Stacks</a>.</p>

<!--
A closer look at one vendor. The deck opens with the four ways Neo4j connects
to Databricks. The middle sections follow the stack from the bottom up: data
first, then context, Genie, agents, and governance. The last section shows
where Neo4j plugs in.

Checked on December 9, 2026. Source material: cloud-integration/hyperscaler.md,
cloud-integration/databricks/current/briefing/genie-briefing-draft.md, and
cloud-integration/databricks/current/knowledge-layer/genie-ontology.md.
-->

---

<!-- _class: divider -->

# Neo4j + Databricks Overview

Four connectors link the Neo4j graph to the Databricks platform.

---

## Neo4j Connects to Databricks Four Ways

<style scoped>
table { font-size: 0.85em; }
</style>

| **Connector** | **What it does** | **Status** |
|---|---|---|
| **Spark Connector** | Moves data between Databricks tables and Neo4j, both ways | Available |
| **MCP Server** | Gives Genie One, Genie Agents, and other agents tools to query the graph | Available |
| **Virtual Graph** | Queries Databricks tables as a graph without copying them | Public Preview |
| **Unity Catalog Connector** | Queries Neo4j live with SQL, governed by Unity Catalog | Built, pending Databricks approval |

<!--
The Unity Catalog Connector works in federated queries today. It can't be a
foreign catalog for Genie Agents or Genie Ontology until Databricks accepts
Neo4j as an official federation source. The timing is open.

The Neo4j MCP Server also runs as a Databricks App, so other Databricks agents
can call the graph as a tool.

Genie Agents can attach MCP servers registered in Unity Gateway. That feature
reached GA on November 20, 2026. Attaching the Neo4j MCP Server to a Genie
Agent is untested.
-->

---

<!-- _class: divider -->

# The Databricks Data Platform

One platform runs on three clouds and keeps transactions and history together.

---

![bg contain](./images/databricks-overview/databricks-stack.svg)

<!--
Databricks has a product on every layer above the cloud.

- Infrastructure: Databricks runs on AWS, Azure, and Google Cloud. It uses
  their chips and builds none of its own.
- Lakehouse: Delta Lake and Apache Iceberg tables sit under Unity Catalog.
  Databricks ships no native graph engine.
- Operational data: Lakebase is serverless Postgres. Zerobus Ingest and
  Lakehouse//RT handle streams.
- Context: Genie Ontology combines Unity Catalog semantics with context Genie
  mines on its own.
- Agents and models: Agent Bricks is the platform for building and governing
  agents. Developers build agents in code with the Agent Bricks CLI. Databricks
  Apps hosts them. Model Serving serves models.
- Apps: Genie One serves business users. Genie Agents serve one team's domain.
  Genie Code serves data teams. Genie App Builder builds governed apps.

Agent governance runs across every layer. At Databricks it is Unity Gateway,
built on Unity Catalog permissions.

Genie Ontology reached GA on November 9, 2026. Managed agent memory, service
policies, and Genie App Builder are in Beta.
-->

---

## Databricks Runs One Platform on Three Clouds

- **Three clouds:** Databricks runs the same platform on AWS, Azure, and Google Cloud.
- **No custom chips:** Databricks uses the chips of the cloud it runs on.
- **No frontier model:** Databricks sells no frontier model. Model Serving serves OpenAI and Anthropic models.
- **One bill:** Databricks usage bought through AWS Marketplace counts against the AWS commit.
- **Partners:** Customers can spend up to 10% of Universal Commits on Marketplace partners.

<!--
Databricks is not a hyperscaler in the strict sense. It builds the same stack
on other vendors' clouds, so a customer keeps one data platform across clouds.

Features reach each cloud at different times. Lakebase is now GA on all three
clouds. It reached GA on Google Cloud on November 2, 2026. Genie App Builder
runs on AWS and Azure only.

The 10% partner spend runs through Databricks Marketplace.
-->

---

## Databricks Manages Delta and Iceberg Tables as Equals

- **Two formats:** Unity Catalog manages Delta Lake and Apache Iceberg tables as equals.
- **Default:** Managed tables are the recommended table type for both formats.
- **Open access:** Any Iceberg REST client reads and writes managed Iceberg tables.
- **Foreign tables:** Foreign Iceberg tables are read-only.
- **Converging:** Delta Lake 5.0 plans to adopt the Iceberg v4 metadata tree as its own.

<!--
Managed Iceberg, Iceberg v3, and Foreign Iceberg reached GA in May 2026.

Transactions across managed Delta and Iceberg tables reached GA on October 14,
2026. External writes to managed Delta tables reached GA on October 13, 2026.

Databricks engineers presented Delta Lake 5.0 at Data + AI Summit 2026. Delta
and Iceberg clients will then read and write one on-disk format with no
translation layer. The merged format has not shipped yet. The latest Delta Lake
release is 4.4.1. Iceberg v4 is still a proposal. The Databricks Iceberg docs
list Iceberg versions 1 to 3.

Unity Catalog also governs models, agents, and MCP tools. The Unity Gateway
slide covers that part.
-->

---

## Lakebase and Zerobus Run the Day-to-Day Business

- **Systems of record:** Lakebase runs the orders, accounts, and inventory the business changes every second.
- **Less to operate:** Lakebase is serverless Postgres, built on Neon.
- **No rewrite:** Standard Postgres lets existing apps, drivers, and tools connect unchanged.
- **One database:** Lakebase Search adds vector and keyword search to the same database.
- **Current everywhere:** Zerobus Ingest streams each event straight into Delta tables.
- **Real-time analytics:** Lakehouse//RT runs real-time analytics on the lakehouse.

**Transactions and history run on one platform.**

<!--
The lakehouse holds history. Lakebase holds the current state of the business.
Zerobus carries each change as it happens, so reports and alerts don't wait
for a nightly batch.

- Lakebase reached GA on AWS on February 3, 2026, on Azure on March 2, 2026,
  and on Google Cloud on November 2, 2026.
- Lakebase Search reached GA on September 18, 2026.
- The Lakebase streaming sink reached GA on November 17, 2026.
- Zerobus Ingest reached GA on AWS and Azure on February 23, 2026. It is part
  of Lakeflow Connect. Its Kafka-compatible APIs reached GA on December 3,
  2026.
- Lakehouse//RT entered Beta on June 16, 2026.

Lakebase also stores managed agent sessions and memory.
-->

---

<!-- _class: divider -->

# The Context Layer

Unity Catalog semantics and Genie Ontology tell Genie what the data means.

---

## Unity Catalog Semantics Defines Each Business Term Once

- **Metric views:** A metric view defines each KPI once as a reusable SQL object.
- **Agent metadata:** Synonyms map a question like "total sales" to the right measure.
- **Domains:** Domains group data assets by business area under governed tags.
- **Pages:** A Page defines a business term with an owner and synonyms.
- **Certification:** Certification marks the assets the organization trusts.
- **Open source:** Metric views are open source in Apache Spark and Unity Catalog OSS.

**One definition of "revenue" serves dashboards, notebooks, Genie, and BI tools.**

<!--
Databricks calls Unity Catalog semantics "the human-modeled layer of the Genie
Ontology."

Metric views reached GA on April 2, 2026. Domains, subdomains, and Pages
reached GA on November 9, 2026. A domain holds subdomains one level deep, so
domains form a two-level hierarchy, not a graph.

Metric view relationships entered Beta on October 30, 2026. A relationship
records a join condition and its cardinality. Publishing metric views to Power
BI reached GA on December 8, 2026.

Databricks describes metric views as compliant with the Open Semantic
Interchange spec, now Apache Ossie. Power BI and Tableau can query them.
-->

---

![bg contain](./images/databricks-overview/semantic-map-spine.svg)

<!--
Unity Catalog semantics stays the governed source. The Neo4j Semantic Map
adds a layer above it.

- Source mapping: The map names the real tables, files, and columns.
- Concepts: Each source maps to a business concept such as Customer or
  Purchase.
- Attributes: Mapping works at the column level, not only the table level.
-->

---

## Genie Ontology Grounds Every Genie Answer

- **Context layer:** Genie Ontology is the automatic context layer behind Genie One and Genie Agents.
- **Two sources:** Teams author context in Unity Catalog semantics. Genie mines the rest.
- **Mined assets:** Genie learns from metric views, dashboards, SQL queries, notebooks, Genie Agents, and Power BI models.
- **OntoRank:** OntoRank ranks each snippet by source authority, certification, expertise, popularity, and recency.
- **Priority:** A Page's definition wins over mined context.
- **Cited answers:** Each answer cites its snippets and follows Unity Catalog permissions.

<!--
Genie Ontology reached GA on November 9, 2026. It had been on by default since
August 6, 2026. Ontology Snippets and Genie Search are also GA.

- Genie Search reaches Google Drive, Jira, Confluence, and Workday. SharePoint
  is in Beta.
- Workday org directories tell Genie who stands behind each piece of
  knowledge.
- Ontology Manager is coming in Beta. It adds an interactive graph of entities
  and relationships. Its review queue promotes learned knowledge into Pages.
- Genie MCP gives outside agents such as ChatGPT, Claude, and Copilot the same
  context.

Examples of mined snippets:
- A metric definition: "An 'active user' is a distinct user, deduplicated
  across all platforms."
- A trusted source: "Revenue questions should be answered using the curated
  Finance Genie Agent."
- A business rule: "A 'qualified lead' only counts once a demo is booked."

Databricks describes OntoRank as similar to PageRank. The GA blog lists five
signals: source authority, certification, the expertise and relevance of the
people behind the knowledge, popularity, and recency.

The launch blog describes a unified context layer. It extracts snippets from
tables, queries, dashboards, pipelines, and connected apps, and organizes them
into a living graph of how the company works.
-->

---

## Genie Ontology Is Open on Top and Closed Underneath

<style scoped>
table { font-size: 0.85em; }
</style>

| | **Authored layer** | **Mined layer** |
|---|---|---|
| **Holds** | Metric views, domains, Pages, certification | Relationships between concepts, metrics, tables, and teams |
| **Built by** | Data teams and domain owners | Genie, from usage |
| **What it records** | What each term means | How the concepts connect |
| **Visibility** | Governed objects in Unity Catalog | Answer citations, with a graph view coming in Beta |
| **Portability** | Metric views are open source | Can't be queried or exported |

**A customer can move the vocabulary. The relationships stay in Databricks.**

<!--
The authored layer is flat. A metric view is a calculation over one source
table. A domain is a tag. A Page lists related assets without saying how they
relate. That layer standardizes what "revenue" means. It doesn't record how
revenue relates to the orders, customers, and contracts behind it.

Metric view relationships entered Beta on October 30, 2026. They record join
paths between sources. They don't record business relationships.

The mined layer does that work, and it is the one part of the stack a
customer can't query or export. Ontology Manager, coming in Beta, adds an
interactive graph to explore it. The docs show no way to query or export that
graph.

Databricks follows Palantir in using "ontology" to mean a business-object
model rather than a formal OWL ontology. The internals of the mined layer are
not public, so parts of it could be more ontology-like than the docs show.
-->

---

<!-- _class: divider -->

# Genie for Every User

Genie One, Genie Agents, and Genie Code bring the same context to each kind of user.

---

## Genie One Gives Business Users One Place to Ask and Act

- **Questions:** Business users ask in plain English and get governed answers with no SQL.
- **Actions:** Genie One schedules tasks, creates documents, and writes to connected tools.
- **Connections:** Built-in connectors cover Gmail, Microsoft 365, Slack, Jira, and GitHub.
- **Reach:** Users reach Genie One on the web, in Slack and Teams, on desktop, and on mobile.
- **Security:** Every answer enforces Unity Catalog row and column security.
- **MCP server:** Claude, Claude Code, ChatGPT, and Cursor call Genie One through its MCP server.

<!--
Chat in Genie One reached GA on June 15, 2026. The Slack and Teams apps
reached GA on November 9, 2026. The macOS app reached GA on November 12, 2026,
and the Windows app on November 26, 2026. The iOS and Android apps are in
Public Preview. MCP writes are in Beta.

The built-in connectors reached GA on September 10, 2026. The product page
cites over 100 connectors. Claude, ChatGPT, and Grok connectors to Genie One
launched on November 11, 2026.

Memory reached GA on September 29, 2026. Web search reached GA on December 7,
2026. Code execution and artifacts are in Beta.

Genie One searches Genie Agents first, then dashboards, queries, and metric
views. The docs warn that many Genie Agents in one workspace can reduce
routing accuracy.

The Genie One MCP server reached GA on September 22, 2026. It runs as
system.ai.genie_one_mcp on Unity Gateway and offers five tools. Databricks set
November 30, 2026, as the deadline to migrate off the old Beta endpoint.

Databricks announced always-on Genie on November 11, 2026. It adds subagents,
a priority inbox, and email alerts. It is coming to preview.

Usage by users is free through January 31, 2027. Usage by service principals
has been billed since September 24, 2026.

Renames: Databricks One became Genie on April 27, 2026, then Genie One on June
9, 2026.
-->

---

## Genie Agents Turn a Domain Expert's Rules into a Shared Agent

- **Setup:** A domain expert picks up to 50 tables, views, or metric views.
- **Tuning:** The expert adds instructions, example queries, and SQL for business terms.
- **Scope:** Each agent answers only from the data attached to it.
- **Agent mode:** Agent mode runs several queries and returns a report with charts and sources.
- **Routing:** Genie One sends questions to a matching Genie Agent first.
- **MCP tools:** Authors attach MCP servers registered in Unity Gateway as tools.

<!--
Genie Agents were called Genie Spaces until July 9, 2026. The bundle resource
key is still genie_spaces.

The table limit rose from 30 to 50 on September 10, 2026. Agents have
answered only from attached data since September 17, 2026. Agent mode reached
GA on July 2, 2026, and its APIs on August 27, 2026.

- MCP tools reached GA on November 20, 2026.
- MCP connectors to Google Drive and Microsoft 365 entered Beta on October 8,
  2026.
- Analyzing files in Unity Catalog volumes reached GA on December 4, 2026.
- A Genie Agent can call other Genie Agents as subagents. That feature entered
  Beta on December 2, 2026.

Each Genie Agent has its own read-only managed MCP server, in Public Preview.

The launch blog markets scheduled tasks for Genie Agents. The docs document
them for Genie One only.

Tables from outside Databricks still need a foreign catalog. A foreign catalog
needs a source that Databricks accepts for federation. That rule decides when
the Neo4j Unity Catalog Connector can feed Genie Agents.
-->

---

## Genie Code Brings the Same Context to Data Teams

- **Where it runs:** Genie Code runs in notebooks, the SQL editor, pipelines, dashboards, MLflow, and a local CLI.
- **Agent mode:** Genie Code plans a task, runs code, and fixes its own errors.
- **Shared context:** Genie Code searches the same Genie Ontology as Genie One.
- **Builds semantics:** Genie Code drafts Pages and converts Tableau and Power BI files into metric views.
- **Extensions:** Teams add skills, instructions, memory, and MCP servers.

<!--
Genie Code was called Databricks Assistant until March 2026. It asks for
approval before it uses tools. It works under each user's own Unity Catalog
permissions.

The /importBI command does the BI file conversion. It can connect to Power BI
and Tableau Cloud through MCP. That option entered Public Preview on November
26, 2026.

Each user gets 150 free DBUs per month. Usage above that gets a 25% discount
through January 31, 2027. The Genie One free period does not cover Genie
Code.

The Genie Code CLI reached GA on November 18, 2026. It runs on a developer's
machine. It still needs a Databricks workspace and Unity Catalog.
-->

---

<!-- _class: divider -->

# Agents and Governance

Agent Bricks builds the agents. Unity Gateway governs every call they make.

---

## Agent Bricks Is the Databricks Platform for Agents

- **One platform:** Agent Bricks covers building, deploying, and governing agents on Databricks.
- **Code first:** Developers build agents in code with the Agent Bricks CLI.
- **Durable runs:** Agent Runtime runs each agent on Databricks Apps with streaming, background runs, and crash recovery.
- **No-code agents:** Business teams build no-code agents as Genie Agents.
- **Memory:** Managed memory in Lakebase keeps each agent's history across sessions.
- **Governance:** Unity Catalog permissions and Unity Gateway cover every agent, model, and tool.

<!--
The product page calls Agent Bricks "the unified control plane for your AI
agents." Agent Bricks is billed at the prices of the underlying products.

Databricks moved the Agent Bricks docs to code first on October 5, 2026.
Knowledge Assistant and Supervisor Agent became legacy on October 12, 2026.
Databricks now recommends the Agent Bricks CLI for agents in code and Genie
Agents for no-code agents.

DurableAgentServer serves agents through the invocation API. It supports sync,
streaming, and background runs. It keeps run state through crashes. The
MLflow AgentServer and LongRunningAgentServer are legacy.

Agents can still use frameworks such as LangGraph, LangChain, or LlamaIndex.

Agent memory pipelines entered Beta on October 12, 2026. Managed memory is
still in Beta.
-->

---

## Two Ways to Build and Run a Custom Agent

<style scoped>
table { font-size: 0.85em; }
</style>

| | **Databricks Apps** | **Model Serving** |
|---|---|---|
| **Approach** | Agent Bricks CLI code served by Agent Runtime | An agent logged with MLflow and deployed as an endpoint |
| **Best for** | New agents and chat apps | Models behind an API |
| **Runs as** | A serverless app | A serverless CPU or GPU endpoint |
| **Governance** | App identity or the signed-in user | Permissions, rate limits, lineage |
| **Guidance** | Recommended for every new agent | Legacy for agents. A migration guide moves them to Apps. |

<!--
Both paths are part of Agent Bricks. Agents deployed to Model Serving became
legacy in October 2026. Model Serving still serves models.

Databricks recommends Databricks Apps for new agents. Each agent template on
Apps includes a chat interface and MLflow tracing. Apps also host custom MCP
servers.

Model Serving endpoints scale to zero when idle. Customers pay per token or
buy provisioned throughput.

Managed agent sessions and managed agent memory are backed by Lakebase.
Managed memory is in Beta. MLflow 3 evaluates agents.

Genie App Builder is in Beta on AWS and Azure. It builds a governed app that
runs on Databricks Apps.
-->

---

## Unity Gateway Governs Models, Agents, and Tool Calls

- **One permission model:** Models, agents, and MCP services register as Unity Catalog securables.
- **Traffic:** Rate limits, traffic splits, fallbacks, and budgets control each route.
- **Guardrails:** Guardrails are Unity Catalog ABAC policies on a catalog, schema, metastore, or single service.
- **Audit:** Inference tables record every interaction for audit and tuning.
- **Outside tools:** An MCP server outside Databricks registers as a governed MCP Service.

**One governance layer covers the data, the models, and the traffic between them.**

<!--
Unity Gateway reached GA on August 4, 2026. The launch blog called it Unity AI
Gateway. Current docs call it Unity Gateway.
Service policies and agent services are in Beta.

Guardrail policies entered Beta on December 4, 2026. Guardrail decisions
appear in unified traces. MCP tool-call jailbreak screening entered Beta on
October 21, 2026.

The Genie One MCP server runs on Unity Gateway. Managed MCP servers are in
Public Preview.
-->

---

## Unity Gateway Controls AI Spend Across Every Provider

- **Any model:** Unity Gateway serves Claude, GPT, Gemini, Grok, Kimi, and GLM models from day zero.
- **Smart Routing:** Smart Routing sends each subagent task to the most efficient model.
- **Spend controls:** Budgets, spend limits, and rate limits apply per user, team, app, or agent.
- **Asset registry:** The registry catalogs MCP servers, agents, models, and tools under one set of grants.
- **Tracing:** A unified trace table records prompts, tool calls, tokens, and cost in the lakehouse.
- **Security monitoring:** Lakewatch analyzes AI activity and policy violations.

**Unity Gateway extends Unity Catalog governance from data to every AI call.**

<!--
The product page leads with cost: "Lower AI costs without losing
productivity." Databricks says Unity Gateway governs more than 1 quadrillion
coding agent and tool tokens per year.

Databricks' own savings estimates:
- About 50% from lower-cost and open models.
- About 30% from Smart Routing.
- About 10% from spend controls.
- About 10% from context optimization, such as compaction, tool pruning, and
  caching.

The Smart Routing blog reports 35% cost savings on an internal coding
benchmark. Since November 5, 2026, Smart Routing routes subagents only. Smart
Routing for Codex is paused.

Recent model additions include DeepSeek and Amazon Ergo. Insights entered
Beta on November 17, 2026.

Source: databricks.com/product/artificial-intelligence/unity-gateway, updated
September 28, 2026.
-->

---

## The Unity Gateway CLI Rolls Out Coding Agents Under One Policy

- **One command:** Developers launch an approved agent with `ug claude`, `ug codex`, or `ug gemini`.
- **Central setup:** Admins set each agent's default model, MCP servers, skills, and Smart Routing in one place.
- **One change:** A new default model reaches every developer the next time they run `ug`.
- **Budget-aware defaults:** New sessions shift to a cheaper model as a user's budget runs down.
- **Shared tools:** Approved MCP servers and skills in Unity Catalog reach every configured agent.
- **Tracing:** Coding agent traces, including local tool calls, land in the lakehouse for Genie to analyze.

<!--
Databricks announced the Unity Gateway CLI on September 24, 2026. It supports
Claude Code, Codex, Gemini CLI, OpenCode, GitHub Copilot, and Pi. Admins manage
the settings under Unity Gateway, Govern, Agent Configuration.

Native managed settings for Claude Code and Codex entered Beta on December 3,
2026. Unity Gateway has supported GitHub Copilot subscriptions since the same
day.

Organizations can push ug through device management, and admins can lock the
settings. Developers check their spend with ug usage.

Databricks used Unity Gateway tracing with Genie One to find seven MCP tool
bugs. It estimates the fix saved $1.2 million per year.

Our inference: a Neo4j MCP Server registered in Unity Catalog could reach every
developer's coding agent through the same configuration.
-->

---

## Genie ZeroOps Fixes Failed Jobs in the Background

- **Scope:** Genie ZeroOps covers jobs, pipelines, tables, and ML workloads.
- **Root cause:** It monitors workloads, detects failures, and finds the root cause.
- **Fix:** It proposes a fix.
- **Human approval:** A person applies the fix.
- **Status:** Genie ZeroOps entered Beta on November 12, 2026.

<!--
Genie ZeroOps is Databricks' counterpart to AWS DevOps Agent. Databricks
announced it on June 16, 2026.

The launch blog says ZeroOps traces failures through Unity Catalog lineage and
tests each fix in a sandbox. The current docs describe neither step.

Both agents need a map of how things connect. DevOps Agent builds an
application topology. The ZeroOps launch blog points to Unity Catalog lineage.
Lineage is a map of how tables, jobs, and pipelines connect, which is what a
graph stores. That point is our inference from the vendor pages.
-->

---

<!-- _class: divider -->

# Where Neo4j Plugs In

The graph adds relationships that every Databricks agent surface can query.

---

![bg contain](./images/databricks-overview/proposal-a-federation-band.svg)

<!--
The diagram shows two ways the platforms connect.

- Solid arrows: The Spark Connector moves lakehouse data into Neo4j to build
  the graph. It then writes graph results back to lakehouse tables.
- Dashed arrows: Databricks users run federated SQL against the graph in
  Neo4j without copying it. Unity Catalog manages credentials and audit.
- Right side: Genie and Agent Bricks agents use the enriched tables and the
  graph. Agent Bricks agents are built in code and run on Databricks Apps.
-->

---

![bg contain](./images/databricks-overview/elt-spark-connector-virtual-graph.svg)

<!--
The medallion architecture organizes lakehouse data in three layers. Bronze
holds raw data, Silver holds cleaned tables, and Gold holds curated business
tables.

- Silver to Neo4j: The Spark Connector loads cleaned Silver tables into Neo4j
  to build the graph.
- Neo4j to Gold: Neo4j writes graph results, such as hidden supplier
  dependencies, back to Gold tables. Genie Agents answer from those tables.
- Virtual Graph: Virtual Graph queries Silver and Gold tables as a graph
  without copying them. It combines them with the graph data in Neo4j.
-->

---

## Graph Results Reach Business Users in Genie One

![bg right:45% contain](./images/databricks-overview/genie-one-ontology.png)

- **Enrich:** Neo4j ran graph similarity over customer payment behavior.
- **Write back:** Neo4j wrote the results to lakehouse tables.
- **Answer:** Genie One flagged 8 customers before the standard invoice rule tripped.
- **Context:** Genie Ontology recorded the business definition and cited it.

<!--
A business user asked Genie One to classify customer risk. This works today.

- A Genie Agent named Supplier Risk and Financial Analysis is built on the
  enriched customer and supplier tables.
- Each of the 8 customers has at least half of its 10 closest payment peers
  already delinquent. The graph catches the resemblance before the
  last-three-invoices rule trips.
- A second finding ranks customers exposed to defaults through ownership
  stakes.
- Domains classified the data into the supplier_risk and customer areas.
  Databricks then auto-created an ontology snippet that names the governed
  table holding exposure totals.

The Neo4j MCP Server was also added to Genie One. It is not shown here.
-->


---

![bg contain](./images/databricks-overview/agentic-services-layer-v2.svg)

<!--
Neo4j complements Genie Ontology. It does not replace it.

- Databricks-native: Genie Ontology mines context automatically. Genie
  Agents chat over an authored, governed slice.
- Neo4j knowledge layer: The Semantic Map and Knowledge Graph hold authored
  concepts, rules, and paths. Agents query them at runtime through MCP.
- Control surface: Unity Catalog domains and metric views govern both sides.
- Agent Memory: Neo4j Agent Memory with Genie One is untested.
-->

---

![bg contain](./images/databricks-overview/high-level-a-supervisor-topology.svg)

<!--
A supervisor agent built in code with the Agent Bricks CLI routes each
question to where the answer lives. The no-code Supervisor Agent became legacy
on October 12, 2026. Our inference: a Genie Agent with subagents and MCP tools
could play the same role.

- Genie Agent: Genie handles measurement questions with governed SQL over
  Delta tables.
- Neo4j Semantic Map: The map holds the domain model and business rules
  across the lakehouse and the graph.
- GraphRAG: GraphRAG runs vector search on document chunks, then a graph
  traversal.
- Loop: Every tool returns to the supervisor. The supervisor can call again
  until the question is covered.
- Agent Memory: The supervisor reads Neo4j Agent Memory before routing and
  writes to it after the answer. The dashed line is the only write path.
-->

---

## Neo4j Reaches Each Databricks Agent Surface

- **Genie One:** Genie One queries the graph live through the Neo4j MCP Server.
- **Genie Agents:** Genie Agents answer multi-hop questions from graph-enriched tables and can attach the Neo4j MCP Server as a tool.
- **Supervisor agents:** A supervisor agent built with the Agent Bricks CLI sends relationship questions to the Neo4j MCP Server.
- **Custom agents:** Custom agents on Databricks Apps use the Neo4j libraries and the MCP Server.
- **Unity Gateway:** Unity Gateway monitors calls to the Neo4j MCP Server like any other tool.
- **Open relationships:** The business owns its relationship model and queries it with Cypher.

<!--
The Genie Agents pattern has resonated well with Databricks.

The last bullet answers the openness gap in Genie Ontology. The mined
relationship layer can't be queried or exported. A Neo4j graph can be queried
with Cypher and moved across platforms.

Once Databricks accepts the Unity Catalog Connector, Neo4j connects to Genie
Ontology and Genie Agents directly as a foreign catalog.

Open items:
- Timing for Databricks to accept Neo4j as an official federation source.
- Attaching the Neo4j MCP Server to a Genie Agent as an MCP tool is untested.
- Neo4j Agent Memory with Genie One is untested. It would connect through the
  Agent Memory MCP server.
-->

---

![bg contain](./images/databricks-overview/enterprise-agentic-reference-architecture-v2.svg)

<!--
This reference architecture shows where Neo4j sits in the Databricks stack.

- Agentic services: The Neo4j knowledge layer sits beside Genie Ontology,
  under Genie One, Genie Agents, and Agent Bricks.
- Neo4j integration: The MCP Server, Spark Connector, and Data Import connect
  the graph to the platform.
- Agentic data: Virtual Graph and Neo4j AuraDB sit beside Lakeflow,
  Lakehouse, and Lakebase.
- Governance: Unity Catalog and Unity Gateway govern both sides.
-->
