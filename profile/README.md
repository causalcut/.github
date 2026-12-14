<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/incredlabs/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/incredlabs/.github/main/profile/assets/wordmark-light.png" alt="incredlabs" width="440">
  </picture>
</p>

<p align="center"><b>The data layer for agentic work.</b><br>
Rust data infrastructure, built on object storage.<br>
In production behind unlob, Unzoi, CapexSignal and CartIQ.</p>

<p align="center">
  <a href="https://www.incredlabs.com">incredlabs.com</a> ·
  <a href="https://docs.incredlabs.com">Docs</a> ·
  <a href="https://github.com/orgs/incredlabs/discussions">Discussions</a> ·
  <a href="mailto:contact@incredlabs.com">contact@incredlabs.com</a>
</p>

---

Agents query constantly, need every answer to carry its sources, and need to know when the data runs out. **incredlabs** builds the data layer for that: object storage as the source of truth, compute that scales to zero, and provenance on every record.

### Open source

| project | what it does |
|---|---|
| **[ORMDB](https://github.com/incredlabs/ormdb)** | The database that speaks ORM natively: fetch whole object graphs in one round-trip, with no N+1 queries. [Site](https://ormdb.incredlabs.com) |
| **[Liath](https://github.com/incredlabs/liath)** · **[liath-rs](https://github.com/incredlabs/liath-rs)** | Programmable memory for agents: key-value, vector search and embeddings, queried with sandboxed Lua. [Site](https://liath.incredlabs.com) |

Questions, ideas and design discussion: **[github.com/orgs/incredlabs/discussions](https://github.com/orgs/incredlabs/discussions)**.

<sub>incredlabs · <a href="mailto:contact@incredlabs.com">contact@incredlabs.com</a></sub>
