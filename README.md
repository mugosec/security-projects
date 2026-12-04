# security-projects

Zero-dependency open-source security tooling across **AppSec**, **AI/MCP Security**, and **Smart Contracts** by [**mugosec**](https://github.com/mugosec).

## Standalone Repositories

| Tool | Domain | Highlights |
|------|--------|------------|
| [**mcp-audit**](https://github.com/mugosec/mcp-audit) | AI / MCP Security | Audits MCP server configs, `SKILL.md` / `AGENTS.md` / `.cursorrules`, Trojan Source BiDi injection & SHA-256 rug-pull drift (`SARIF v2.1.0`, GitHub Action) |
| [**permit-lint**](https://github.com/mugosec/permit-lint) | Web3 / Solidity | Zero-`solc` Solidity linter for EIP-2612 `permit` front-running, signature replay, arbitrary `from`, `ecrecover(0)` & fee-on-transfer bugs (`SARIF v2.1.0`, GitHub Action) |
| [**secret-scan**](https://github.com/mugosec/secret-scan) | AppSec / DevSecOps | Secrets scanner for codebases, staged git diffs, and commit history — 55+ rules (AI/LLM, Cloud, Web3), Shannon entropy, native `SARIF v2.1.0`, GitHub Action & pre-commit hook |

## Engineering Principles

Every repository under [mugosec](https://github.com/mugosec) ships with:
- **Zero runtime dependencies** — instant CLI & CI adoption
- **Native SARIF v2.1.0 + GitHub Actions** — first-class Code Scanning integration
- **Automated `pytest` + dogfood CI** — tested across Python `3.11`, `3.12`, and `3.13`

---

*Built by [mugosec](https://github.com/mugosec)*
