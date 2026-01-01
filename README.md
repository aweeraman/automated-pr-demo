# Automated PR Demo

A sample repository used to demonstrate the [OpenHands Agent SDK](https://github.com/All-Hands-AI/openhands) for automated pull request workflows.

## Overview

This repo serves as a target repository for the OpenHands automation pipeline:

```
┌─────────────────────┐     ┌──────────────────────────┐     ┌─────────────────────┐
│  pr-agent-client    │────▶│ openhands-agent-server   │────▶│ automated-pr-demo   │
│  (TypeScript/Bun)   │     │ (Python server :8000)    │     │ (this repo)         │
└─────────────────────┘     └──────────────────────────┘     └─────────────────────┘
        Client                    Agent Server                   Target Repo
```

### Related Repositories

- **[openhands-agent-server-starter](https://github.com/aweeraman/openhands-agent-server-starter)** - Python-based server that hosts OpenHands agents for automated repository management. Integrates with GitHub's API for PR operations.

- **[pr-agent-client](https://github.com/aweeraman/pr-agent-client)** - TypeScript/Bun client that connects to the OpenHands server to request automated PR creation tasks.

## Getting Started

To install dependencies:

```bash
bun install
```

To run:

```bash
bun run index.ts
```

## Requirements

- [Bun](https://bun.sh) v1.3.5+
