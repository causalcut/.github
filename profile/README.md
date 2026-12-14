<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/incredlabs/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/incredlabs/.github/main/profile/assets/wordmark-light.png" alt="incredlabs" width="440">
  </picture>
</p>

<p align="center"><b>The data layer for agentic work.</b><br>
Rust engines for search, memory, storage and streams, built on object storage.<br>
They run in production behind unlob, Unzoi, CapexSignal and CartIQ.</p>

<p align="center">
  <a href="https://www.incredlabs.com">incredlabs.com</a> ·
  <a href="https://docs.incredlabs.com">Docs</a> ·
  <a href="https://github.com/orgs/incredlabs/discussions">Discussions</a> ·
  <a href="mailto:contact@incredlabs.com">contact@incredlabs.com</a>
</p>

---

Agents don't use data the way people do. They issue many narrow queries instead of a few broad ones, and they need each answer to carry its sources. The same story syndicated fifty times has to count once, and they cannot tell a gap in the data from a "no". The cost of keeping all that data hot usually breaks the business case before the model does.

**incredlabs** builds that layer once, in Rust, and every product we run sits on it. Object storage is the source of truth, compute scales to zero, and every record keeps its provenance.

### In production

| product | what it does for agents | runs on |
|---|---|---|
| **[unlob](https://www.unlob.com)** | Web search that returns the independent sources behind an answer, with copies counted once | lake · search · ANN · dedup · docstore |
| **[Unzoi](https://www.unzoi.com)** | Real-time global news, searchable by keyword or meaning, each story once with who reported it | lake · search · ANN · embed · dedup |
| **[CapexSignal](https://www.capexsignal.net)** | Industrial project intelligence where every held fact keeps its quote and coverage bounds | lake · search · ANN · docstore · dedup |
| **[CartIQ](https://www.cartiq.net)** | Product catalog and market intelligence across 10 regions, served to agents over REST and MCP | lake · search · ANN · docstore · cache |

### The engines

| engine | what it is | status |
|---|---|---|
| **lake** | Document, full-text and vector search over object storage, with dedup, tenancy and provenance built in | In production in the four products above; being consolidated into one shared library |
| **sqlmoto** | Embedded SQL engine that also speaks the Postgres wire protocol: row-level security, multi-tenancy, WAL on object storage | In development |
| **regraph** | Graph and search engine: Elasticsearch-compatible HTTP and Cypher over Bolt | In development |
| **oxqueue** | Kafka-compatible streams on object storage, so you keep your clients and drop the brokers | In development |
| **s3-inbox** | Leased work queue that speaks the Amazon SQS protocol, against your own bucket | In development |

### Open source

| project | what it does |
|---|---|
| **[ORMDB](https://github.com/incredlabs/ormdb)** | The database that speaks ORM natively: fetch whole object graphs in one round-trip, with no N+1 queries. [Site](https://ormdb.incredlabs.com) |
| **[Liath](https://github.com/incredlabs/liath)** · **[liath-rs](https://github.com/incredlabs/liath-rs)** | Programmable memory for agents: key-value, vector search and embeddings, queried with sandboxed Lua. [Site](https://liath.incredlabs.com) |

Questions, ideas and design discussion: **[github.com/orgs/incredlabs/discussions](https://github.com/orgs/incredlabs/discussions)**.

<sub>incredlabs · <a href="mailto:contact@incredlabs.com">contact@incredlabs.com</a></sub>
