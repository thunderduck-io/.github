<div align="center">
  <img src="https://raw.githubusercontent.com/thunderduck-io/.github/main/profile/thunderduck-mark.svg" width="96" height="96" alt="Thunderduck">
  <h1>Thunderduck</h1>
  <p><strong>A modular data warehouse built for agentic data teams.</strong></p>
  <p>One isolated DuckDB engine per agent. Query Postgres, MySQL, BigQuery, Iceberg and object storage in one SQL statement — without copying your data anywhere.</p>

  <p>
    <a href="https://thunderduck.ai">Website</a> ·
    <a href="https://docs.thunderduck.ai">Documentation</a> ·
    <a href="https://console.thunderduck.ai">Console</a> ·
    <a href="https://status.thunderduck.ai">Status</a> ·
    <a href="https://thunderduck.ai/blog/">Blog</a>
  </p>
</div>

---

## What it does

Thunderduck queries the data you already have, where it already is.

Register a **catalog** — PostgreSQL, MySQL, BigQuery, ClickHouse, MongoDB,
Oracle, SQL Server, a bucket of Parquet/CSV/Excel files, or an Apache Iceberg
catalog — and then query across all of them with one SQL dialect, from the
console, a JDBC client, dbt, your BI tool, or an AI assistant over MCP.

Nothing is copied into Thunderduck to make that work. A query is planned, priced
and executed against your sources; only the rows it returns pass through us.
Data and credentials stay in your databases, your bucket and your cloud account.

## Built for agents

- **Agents do the data engineering; you review the pull request.** Agents build
  dbt pipelines on branches, test them, schedule them and watch them — you review
  the change like any other code.
- **One engine per agent.** Each agent gets its own isolated DuckDB engine,
  created and destroyed as fast as the agent works, so one workload cannot slow
  down or see another.
- **MCP-native.** Connect Claude, ChatGPT or any MCP client to
  `https://mcp.thunderduck.ai/mcp` with OAuth. Each person signs in as
  themselves, read-only by default, with their own audit trail — no shared API
  key pasted into a chat window.
- **Guardrails before execution.** Every query is planned and priced before it
  runs, access is scoped per person, and the audit log records what was asked,
  by whom, and what it cost.

## Three ways to run it

| | Where it runs | Why |
| --- | --- | --- |
| **SaaS** | AWS, operated by Thunderduck | Fastest start. Usage-based, no minimums, and new features land here first. |
| **Bring Your Own Cloud** | Your AWS or Google Cloud account (Azure coming soon) | Data and credentials never leave your account. We operate the control plane; the engines run in your cloud. |
| **On-prem** | Your Kubernetes, with any S3-compatible store — MinIO, RustFS, SeaweedFS or Ceph | A small footprint for regulated and air-gapped environments. |

The same engine, catalogs and MCP server work in all three; switching later does
not mean rewriting anything.

## Clients and integrations

| Client | Install | Use it for |
| --- | --- | --- |
| **Python · SQLAlchemy** | `pip install thunderduck-sqlalchemy` | Superset, Airflow, Dagster, pandas, Jupyter, Streamlit |
| **Apache Airflow** | `pip install thunderduck-airflow` | Submit SQL, wait for the stored result, cancel cleanly |
| **Node · TypeScript** | `npm install @thunderduck-io/client` | Submit SQL, page results, browse catalogs, mint download links |
| **.NET** | `dotnet add package Thunderduck.Data` | ADO.NET, Dapper and `DataTable` on .NET 8+ |
| **JDBC** | `io.thunderduck:thunderduck-jdbc` on Maven Central | DataGrip, DBeaver, IntelliJ and any JDBC tool |

Also a REST API, a dbt adapter, and MCP for AI assistants.

## Public repositories

| Repository | What it is |
| --- | --- |
| [`thunderduck-sqlalchemy`](https://github.com/thunderduck-io/thunderduck-sqlalchemy) | SQLAlchemy dialect and PEP 249 DBAPI |
| [`thunderduck-jdbc`](https://github.com/thunderduck-io/thunderduck-jdbc) | JDBC driver with no runtime dependencies |
| [`thunderduck-dotnet`](https://github.com/thunderduck-io/thunderduck-dotnet) | ADO.NET provider and async client (`Thunderduck.Data`) |
| [`thunderduck-node`](https://github.com/thunderduck-io/thunderduck-node) | Official TypeScript client for the REST API |
| [`thunderduck-airflow`](https://github.com/thunderduck-io/thunderduck-airflow) | Apache Airflow provider |

Issues and pull requests are welcome on all of them. Our own product source
lives in a private monorepo; the client libraries above are developed in the
open.

## Start here

- [Quickstart](https://docs.thunderduck.ai/quickstart/) — sign in, connect a
  catalog, run your first query
- [Connecting Claude & ChatGPT](https://docs.thunderduck.ai/ai/) — the MCP
  server, scopes and costs
- [Catalogs](https://docs.thunderduck.ai/catalogs/) — every supported source
- [Security model](https://docs.thunderduck.ai/reference/security/) — where
  credentials go, how engines are isolated
- [Pricing](https://thunderduck.ai/pricing/) — pay per query by the hour, or
  unlimited queries for a flat monthly price

---

<div align="center">
  <sub>Thunderduck Inc. · <a href="mailto:hello@thunderduck.io">hello@thunderduck.io</a> · <a href="https://thunderduck.ai/contact-us/">Contact</a></sub>
</div>
