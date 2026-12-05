> **Upstream Attribution:** Vanthex English Edition of [bytedance/deer-flow](https://github.com/bytedance/deer-flow), originally developed by its upstream authors and distributed under the **MIT** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">DeerFlow — Vanthex English Edition</h1>

<p align="center">
  Long-horizon SuperAgent harness combining subagents, persistent memory, isolated sandboxes, and full-stack orchestration.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

DeerFlow is a multi-agent research and execution harness designed for long-running analytical, coding, and content generation workflows. It pairs a coordinator agent with isolated sandboxes, tool integrations, persistent memory, and a web workspace.

## Key Capabilities

- **Subagent Delegation**: Break complex research and engineering tasks across specialized worker subagents.
- **Sandboxed Execution**: Run code, file operations, and tool pipelines inside isolated Docker or local sandboxes.
- **Persistent Memory & Skills**: Retain user context and reusable workflows across sessions.
- **Interactive Setup**: Built-in `make setup` wizard generates `config.yaml` and `.env` in minutes.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/deer-flow.git
cd deer-flow
```

### Installation & Setup

```bash
# Interactive configuration wizard (writes config.yaml and .env)
make setup

# Option A: Run with Docker (recommended)
make docker-init
make docker-start

# Option B: Local development (requires Node.js 22+, pnpm, uv, nginx)
make check
make install
make dev
```

### Basic Usage

After running `make docker-start` or `make dev`, open the local web UI reported in your terminal to launch agent research and build workflows.

## License

Distributed under the **MIT** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
