# Agent Workstation

Remote AI agent control center for DigitalOcean droplets. Orchestrates **Claude Code** and **OpenClaw** agents on cloud VMs with live VNC desktop access and Discord integration.

## What It Does

Agent Workstation provides a complete remote control platform for running autonomous AI agents on cloud infrastructure:

- **Remote Agent Orchestration** — Deploy and manage Claude Code and OpenClaw agents on DigitalOcean VMs
- **Live VNC Desktop** — Real-time visual access to agent workspaces
- **Discord Integration** — Command and monitor agents through Discord channels
- **Multi-Agent Coordination** — Run multiple agents across different VMs simultaneously

## Architecture

```
Discord Commands
  → Agent Workstation Controller
  → DigitalOcean Droplet
    ├── Claude Code Agent
    ├── OpenClaw Agent
    ├── VNC Desktop Server
    └── Shell Automation
```

## Features

- One-command agent deployment on cloud VMs
- Live VNC streaming for visual agent monitoring
- Discord bot for remote command and control
- Shell automation for environment setup and teardown
- Multi-VM management from a single interface

## Tech Stack

`Shell` `Python` `DigitalOcean` `VNC` `Discord.py` `Docker`

## Related Projects

- [Claw Protocol Collective](https://github.com/moltbot47/claw-protocol-collective) — Open-source agent coordination framework
- [Universal SDLC Framework](https://github.com/dbutler-a11y/universal-sdlc-framework) — 13 MCP servers for development automation

## Author

Built by [@moltbot47](https://github.com/moltbot47) — Founder, Eula Labs Ventures
