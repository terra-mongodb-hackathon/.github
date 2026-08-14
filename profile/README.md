<h1 align="center">Terra</h1>
<p align="center"><b>An autonomous AI pentester with persistent memory.</b></p>
<p align="center"><i>Built at the MongoDB Persistent Context Sprint Hackathon · San Francisco · Aug 13 2026</i></p>

---

Where security tools only **flag** issues, **Terra acts like an attacker** — it chains
exploits across laptops, source control, cloud IAM, and databases, **re-proves every
finding with real evidence** (validated, not detected), and pairs each one with a concrete
patch or PR.

Its edge is **memory**. Every exploit attempt, target fingerprint, and outcome lives in
**MongoDB Atlas**. Before each move, Terra runs a **vector search** over its past
engagements and **re-orders its attack plan** — so what it learned at one organization
sharpens what it does at the next.

### The result is mechanical

Same model, same target — the **only variable is MongoDB**:

| | Memory OFF (cold) | Memory ON |
|---|:---:|:---:|
| **GLM-5.2** on the GOAT range | stalls at the host→cloud wall — **30/100** | crosses it, full chain — **100/100** |

One `failure_modes` document retrieved from a *different* organization's engagement flips
the plan and clears the boundary a cold model can't.

---

### Repositories

| Repo | What it is |
|---|---|
| **[terra-cli](https://github.com/terra-mongodb-hackathon/terra-cli)** | The product. GLM-5.2 via OpenRouter→Fireworks, MongoDB Atlas (6 collections + vector search), LangGraph checkpoints. Retrieval that changes the plan, not just the prompt. |
| **[goat-environment](https://github.com/terra-mongodb-hackathon/goat-environment)** | The target: a deliberately vulnerable multi-domain AWS + SaaS range (Terraform). One laptop → 48,213 exfiltrated customer records. |
| **terra-dashboard** | Runs overview + per-run detail — validated findings each paired to a patch/PR. |

### Architecture

```
  terra run <target>
        │
        ▼
  ┌─────────────────────────────────────────────────────────┐
  │  LangGraph state machine · 11 pivots · MongoDBSaver      │
  │                                                          │
  │   RECALL ──► fingerprint → $vectorSearch → rerank        │
  │      ▲              → RE-ORDER THE CANDIDATE LIST         │
  │      │                                                   │
  │   PLAN ─► ACT ─► OBSERVE ─► VALIDATE ─► RECORD ──────────┘
  │   GLM-5.2  real     raw       re-prove   write back to
  │            tools   evidence  or discard  Atlas
  └─────────────────────────────────────────────────────────┘
```

### MongoDB Atlas — six collections, each changing a decision

`engagements` · `attack_episodes` · `failure_modes` · `env_fingerprints` · `findings` · `checkpoints`

Vector Search over `attack_episodes`, `failure_modes`, and `env_fingerprints` powers recall;
`findings` stores only re-proven exploits; `checkpoints` (LangGraph MongoDBSaver) makes a
crashed engagement resumable. Terra connects via **pymongo** by default, or the official
**[MongoDB MCP Server](https://github.com/mongodb-js/mongodb-mcp-server)** as an agent tool.

### Built with

**MongoDB Atlas** Vector Search · **LangGraph** checkpoints · **GLM-5.2** via **OpenRouter → Fireworks**

---

<p align="center"><sub>All code in these repositories is new work created during the hackathon. The GOAT range is authored, never applied outside an isolated sandbox account.</sub></p>
