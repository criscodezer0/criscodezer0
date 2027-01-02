<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="criscodezer0 — AI Security · Agent Systems · Python / Go / TS" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br />

Information Security undergraduate focusing on **AI Security**, **Agent / MCP runtimes**, and **systems software**.
Contributing bug fixes, security hardening, and performance improvements across Python, Go, and TypeScript.

### Focus

- **AI & LLM Security** — red-teaming harnesses, skill/archive scanners, and prompt-injection defense pipelines
- **Agent & MCP Infrastructure** — hook lifecycles, session isolation, and container build hardening
- **Systems & Performance** — zero-allocation logging paths, concurrency safety, and reliable CLI tooling

### Open-Source Contributions

#### Shipped

| Repository | PRs | Summary |
| :--- | :--- | :--- |
| [cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | [#396](https://github.com/cisco-ai-defense/skill-scanner/pull/396) | Duplicate archive entries, `.skill`/`.whl` routing, and truncation findings — landed on `main` via [#428](https://github.com/cisco-ai-defense/skill-scanner/pull/428) ([`1b618a1e`](https://github.com/cisco-ai-defense/skill-scanner/commit/1b618a1e5d668b7d88d77cc14ef2c7f83a0aa6b0)) (Python · AI Security) |
| [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | [#8702](https://github.com/MervinPraison/PraisonAI/pull/8702) | Emit `ON_ERROR` and `AFTER_AGENT` hooks on refused `start(stream=True)` turns (Python · AI Agents) |
| [openqodex/openqodex](https://github.com/openqodex/openqodex) | [#593](https://github.com/openqodex/openqodex/pull/593) · [#615](https://github.com/openqodex/openqodex/pull/615) · [#616](https://github.com/openqodex/openqodex/pull/616) | 3 fixes shipped across `v0.30.0` & `v0.31.1` (secret-scan deadlines, verdict dedup, stale report cleanup) |

#### Active PRs

| Repository | PR | Area | Summary |
| :--- | :--- | :--- | :--- |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | [#2661](https://github.com/NVIDIA/garak/pull/2661) | LLM Security | Greedy decoding for HuggingFace zero-temperature runs (22/22 CI green) |
| [rs/zerolog](https://github.com/rs/zerolog) | [#895](https://github.com/rs/zerolog/pull/895) | Go Performance | Eliminate 16 B/op interface boxing in `appendObject` (`0 allocs/op`) |
| [mark3labs/mcp-go](https://github.com/mark3labs/mcp-go) | [#1682](https://github.com/mark3labs/mcp-go/pull/1682) | MCP / Go | Bind task status notifications to unique session registration tokens (7/7 CI green) |
| [stacklok/toolhive](https://github.com/stacklok/toolhive) | [#7747](https://github.com/stacklok/toolhive/pull/7747) | MCP Security | Keep local `go://` build credentials out of images & symlink-safe `os.Root` |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | [#1384](https://github.com/NVIDIA/SkillSpector/pull/1384) | AI Security | Avoid false positives on adjacent quoted phrases in loose marker fallback |
| [vercel-labs/deepsec](https://github.com/vercel-labs/deepsec) | [#230](https://github.com/vercel-labs/deepsec/pull/230) | AppSec | Raise matcher source-ratio floor for small repositories |

### Stack

![Python](https://img.shields.io/badge/Python-11151E?style=flat-square&logo=python&logoColor=7DD3FC)
![Go](https://img.shields.io/badge/Go-11151E?style=flat-square&logo=go&logoColor=7DD3FC)
![TypeScript](https://img.shields.io/badge/TypeScript-11151E?style=flat-square&logo=typescript&logoColor=7DD3FC)
![Docker](https://img.shields.io/badge/Docker-11151E?style=flat-square&logo=docker&logoColor=94A3B8)
![Linux](https://img.shields.io/badge/Linux-11151E?style=flat-square&logo=linux&logoColor=94A3B8)
![Git](https://img.shields.io/badge/Git-11151E?style=flat-square&logo=git&logoColor=94A3B8)
