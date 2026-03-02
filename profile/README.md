<p align="center">
  <img src="https://raw.githubusercontent.com/stoneforge-ai/stoneforge/master/brand/logo.svg" alt="Stoneforge" width="140" height="140">
</p>

<h1 align="center">Stoneforge</h1>

<p align="center">
  <strong>Multi-agent orchestration for AI coding teams</strong>
</p>

<p align="center">
  <a href="https://stoneforge.ai">Website</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://docs.stoneforge.ai">Docs</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://discord.gg/NBCaUUv8Vm">Discord</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://github.com/stoneforge-ai/stoneforge">GitHub</a>
</p>

<p align="center">
  <a href="https://github.com/stoneforge-ai/stoneforge"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License: Apache 2.0"></a>&nbsp;
  <a href="https://github.com/stoneforge-ai/stoneforge"><img src="https://img.shields.io/badge/TypeScript-5.0+-3178C6?logo=typescript&logoColor=white" alt="TypeScript"></a>&nbsp;
  <a href="https://discord.gg/NBCaUUv8Vm"><img src="https://img.shields.io/badge/Discord-Join%20us-5865F2?logo=discord&logoColor=white" alt="Discord"></a>&nbsp;
  <a href="https://x.com/notadamking"><img src="https://img.shields.io/badge/Follow-%40notadamking-000000?logo=x&logoColor=white&color=white&style=flat" alt="Follow on X"></a>
</p>

---

<p align="center">
  <em>Run a coordinated team of AI coding agents from a single web dashboard.<br>Stoneforge handles task dispatch, branch isolation, merge automation, and cross-agent communication — so you focus on direction, not coordination.</em>
</p>

---

### What we build

**[Stoneforge](https://github.com/stoneforge-ai/stoneforge)** is an open-source orchestration platform for running multiple AI coding agents in parallel. It replaces the manual overhead of managing concurrent agents with an automated pipeline:

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Orchestration</h4>
      <ul>
        <li><strong>Director → Workers → Stewards</strong> — structured agent roles with automatic task dispatch</li>
        <li><strong>Git worktree isolation</strong> — every worker gets its own branch, no merge conflicts</li>
        <li><strong>Merge automation</strong> — stewards run tests, squash-merge on pass, hand off on fail</li>
        <li><strong>Multi-provider</strong> — Claude Code, OpenCode, or OpenAI Codex</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Project management</h4>
      <ul>
        <li><strong>Task tracking</strong> — priorities, dependencies, kanban views, plan grouping</li>
        <li><strong>Messaging</strong> — channels, threads, and inbox triage between agents</li>
        <li><strong>Documents</strong> — versioned knowledge base with full-text and semantic search</li>
        <li><strong>Workflows</strong> — resumable task sequences with durable state</li>
      </ul>
    </td>
  </tr>
</table>

### Quick start

```bash
npm install -g @stoneforge/smithy
cd your-project && sf init
sf serve
# Open http://localhost:3457
```

### Packages

| Package | Description |
| --- | --- |
| [`@stoneforge/smithy`](https://github.com/stoneforge-ai/stoneforge/tree/master/packages/smithy) | Agent orchestration — spawning, dispatch, sessions, merge review |
| [`@stoneforge/quarry`](https://github.com/stoneforge-ai/stoneforge/tree/master/packages/quarry) | Event-sourced data platform — tasks, docs, messages, sync |
| [`@stoneforge/core`](https://github.com/stoneforge-ai/stoneforge/tree/master/packages/core) | Shared types, errors, ID generation |
| [`@stoneforge/ui`](https://github.com/stoneforge-ai/stoneforge/tree/master/packages/ui) | React 19 component library |

### Get involved

<p>
  <a href="https://stoneforge.ai">Website</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://docs.stoneforge.ai">Docs</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://github.com/stoneforge-ai/stoneforge">Repository</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://github.com/stoneforge-ai/stoneforge/blob/master/CONTRIBUTING.md">Contributing</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://discord.gg/NBCaUUv8Vm">Discord</a>&nbsp;&nbsp;&middot;&nbsp;&nbsp;
  <a href="https://x.com/notadamking">Follow on X</a>
</p>
