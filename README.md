<img src="banner.png" width="100%" alt="Mateo Valenzuela, offensive security engineer, ex-DFIR, working on AI agents for security. ShadowSync 1.0.0, out now.">

I'm Mateo, an offensive security engineer from Argentina. I came from detection engineering and DFIR, and before that game-server hack detection, so I've worked both sides. I write Go and Python, and lately I build agentic AI tooling for security work, starting with ShadowSync.

## ShadowSync

**Shared context for offensive security teams and their AI agents.**

Built for engagements with more than one operator: pentests, red team operations, adversary emulation.

On a shared pentest, teammates talk through a messaging app and see only what someone pastes. So you re-scan what a teammate already scanned, or wait for their output while they're at lunch. And every Claude Code or Codex session starts knowing nothing about the team. My own team has this problem; ShadowSync is my experiment to fix it.

- **One vault per engagement.** Obsidian notes, synced in seconds through a server you run.
- **Who is doing what.** `ss team` shows each operator's work and targets, and flags when two people run the same tool on the same target.
- **Agents start with the team's context.** `ss claude` and `ss codex` start with a briefing on what each teammate did in the last day.
- **Findings travel.** A broadcast finding reaches every teammate's agent at its next step, or wakes it if idle.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="architecture-dark.png">
  <img src="architecture-light.png" alt="ShadowSync architecture. Two operators, alice and bob, each run Obsidian with the ShadowSync plugin, the ss CLI and Claude Code or Codex on the same engagement vault, which ss syncs with the ShadowSync server over mutual TLS. The server keeps metadata in Postgres and files encrypted at rest in S3 (SeaweedFS). When alice's agent confirms a finding and broadcasts it, the server sends it to everyone on the engagement, and bob's agent gets it at its next step, or wakes if idle.">
</picture>

Written in Go: a certificate per device (mutual TLS), files encrypted at rest with a key per engagement, build provenance attestations on every release. The [known limits](https://mateov101.github.io/shadowsync-docs/reference/security/#known-limits) are written down, such as agents running as your OS user, and what an agent reads [goes to its model provider](https://mateov101.github.io/shadowsync-docs/reference/data/).

| Repository | What it is |
|---|---|
| [shadowsync-cli](https://github.com/MateoV101/shadowsync-cli) | `ss`, the command each operator runs. **Start here.** |
| [shadowsync-server](https://github.com/MateoV101/shadowsync-server) | The server and web console, run with Docker. |
| [shadowsync-obsidian-plugin](https://github.com/MateoV101/shadowsync-obsidian-plugin) | Sync status, agent launchers and broadcasts in Obsidian. |
| [shadowsync-docs](https://github.com/MateoV101/shadowsync-docs) | Source of the [documentation site](https://mateov101.github.io/shadowsync-docs/). |

Issues are welcome. A personal project with no support commitment, source-available under FSL-1.1-ALv2, not open source.

## What I work on

Offensive security · detection engineering and DFIR · agentic AI for security · Go and Python · self-hosted services

Bug bounty on [HackerOne](https://hackerone.com/mateov?type=user), with resolved reports for programs such as Yelp and PlayStation.

## Get in touch

Bugs and ideas: open an issue on the repository it concerns. Anything else: [LinkedIn](https://www.linkedin.com/in/mateo-valenzuela/).
