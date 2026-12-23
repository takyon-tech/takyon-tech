<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/takyon-tech/takyon-tech/main/assets/takyon-wordmark.svg">
    <img src="https://raw.githubusercontent.com/takyon-tech/takyon-tech/main/assets/takyon-wordmark-light.svg" width="252" alt="Takyon Technologies">
  </picture>
</h1>

We build **ADB**, a database and context engine for analytics and AI agents, and **Quipu OS**, an operating environment for people, applications and agents working together.

[Try a context plan without an account](https://github.com/takyon-tech/adb#try-a-context-plan) · [Download the SDKs](https://github.com/takyon-tech/adb/blob/main/docs/downloads.md)

<h2>
  <a href="https://github.com/takyon-tech/adb">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/takyon-tech/takyon-tech/main/assets/adb-wordmark.svg">
      <img src="https://raw.githubusercontent.com/takyon-tech/takyon-tech/main/assets/adb-wordmark-light.svg" width="137" alt="ADB">
    </picture>
  </a>
</h2>

ADB stores data by column and runs analytical SQL in memory. An application can query the database directly or request a set of facts with the source evidence an agent needs for a task.

| Component | What it does |
|---|---|
| [ADB Core](https://github.com/takyon-tech/adb/blob/main/docs/architecture.md) | Executes SQL, time-series joins, statistical calculations and machine learning over columnar data. |
| [ADB ACE](https://github.com/takyon-tech/adb-developers/blob/main/docs/context.md) | Computes context at request time, applies access and output limits, and records evidence. |
| [ADB Observatory](https://github.com/takyon-tech/adb-developers/blob/main/docs/api.md) | Provides a shared workspace for queries, connections and context workflows over HTTPS. |

[ADB Core Free](https://github.com/takyon-tech/adb/blob/main/docs/editions.md) runs locally with up to **1,000,000 user rows** per engine instance. The [setup guide](https://github.com/takyon-tech/adb/blob/main/docs/start.md) covers the separate runtime, your first SQL query and access to an Observatory workspace.

## Developer resources

| Repository | Start here |
|---|---|
| [adb](https://github.com/takyon-tech/adb) | Understand the architecture, compare editions and reproduce a [one-million-row benchmark](https://github.com/takyon-tech/adb/tree/main/benchmarks). |
| [adb-developers](https://github.com/takyon-tech/adb-developers) | Integrate Python, JavaScript, C/C++, JDBC, REST and MCP. Browse [source connectors](https://github.com/takyon-tech/adb-developers/blob/main/docs/connectors.md). |
| [ava-examples](https://github.com/takyon-tech/ava-examples) | Run seven checked examples, from a time-aware join to random forests and vector search. |

## Quipu OS

Quipu OS explores how an application and an agent can share the state of a task, use system capabilities under explicit permissions and resume work across sessions. The public developer resources here currently focus on ADB.
