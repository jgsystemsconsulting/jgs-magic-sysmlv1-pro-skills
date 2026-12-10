<!--
Copyright (c) 2026 JG Systems Consulting Ltd. All Rights Reserved.
See LICENSE for terms.
-->

# JGS SysML v1 PRO Skills

**Version:** 0.3.0  
**Vendor:** JG Systems Consulting Ltd.  
**Licence:** PRO — requires a valid jgs-magic-sysmlv1-mcp PRO licence. Paid companion to jgs-magic-sysmlv1-read-skills.

---

## What This Is

The paid companion to the free SysML v1 skills pack: a bundle of Claude Code skills for the
write-capable use cases that the free (read-only) pack does not cover. These skills target
engineers moving SysML v1 models forward — importing legacy requirements into the model.

These skills call the jgs-magic-sysmlv1-mcp bridge and require its **PRO tier**.

---

## Install with your AI agent

Copy everything in the block below and paste it into your coding agent
(Claude Code, Cursor, etc.). It will read this repo and install the pack for you.

```text
You are installing jgs-magic-sysmlv1-pro-skills, a PRO Claude Code skills pack
(JG Systems Consulting Ltd.) — the paid companion to the free SysML v1 skills, covering
legacy-requirements import (version 0.3.0, repository jgs-magic-sysmlv1-pro-skills).
Do this in order:

1. Read README.md, docs/skill-usage.md, and CHANGELOG.md in this repository so you
   understand what you are installing and its prerequisites.
2. Confirm the prerequisite is in place: the jgs-sysmlv1 MCP bridge must be installed,
   reachable, and licensed at the PRO tier, with a SysML v1 project open in CATIA Magic.
3. Run `python install.py --dry-run` and show me the skill list and target
   (~/.claude/skills/). If it looks right, run `python install.py`.
4. Verify: list the installed jgs-v1* directories and confirm the count matches SKILLS.md.
5. Tell me to restart Claude Code.
6. This is licensed PRO software; see LICENSE for terms. Do not edit anything outside the
   install target.
```

---

## Skills in This Pack

| Skill | What it does |
|-------|-------------|
| `jgs-v1-import-requirements` | Import requirements from legacy Word / PDF / Excel documents into CATIA Magic as Requirement blocks (write-tier) |

The migration skills (jgs-v1-migrate-read, jgs-v1-migrate-write, jgs-v1-cross-model) have moved to the standalone jgs-magic-migration-pro-skills repository.

---

## Prerequisites

- **jgs-magic-sysmlv1-mcp** bridge installed and running with a valid **PRO licence**
- **Claude Code** with MCP configured for `jgs-magic-sysmlv1-mcp`
- A SysML v1.x project open in CATIA Magic

---

## Installation

```bash
# Python (cross-platform)
python install.py

# Bash / macOS / Linux
bash install.sh

# Windows PowerShell
.\install.ps1
```

Options:
- `--dry-run` — preview what would be installed without writing anything
- `--force` — overwrite existing same-named skills
- `--uninstall` — remove previously installed jgs-v1* skills

Skills are installed as top-level siblings under `~/.claude/skills/`. Restart Claude Code after installation.

---

## Quick Start

```
/jgs-v1-import-requirements  Import the requirements from this Word spec into the model
```

---

## Support & Security

- **Support / questions:** JG Systems Consulting Ltd.
- **Report a security issue:** contact JG Systems Consulting Ltd. privately;
  please do not open public issues for vulnerabilities.

**Found a bug? (agents and humans)** If a tool returns malformed or incorrect output, open an issue with the [Bug Report form](https://github.com/jgsystemsconsulting/jgs-magic-sysmlv1-pro-skills/issues/new/choose). Include the server version, the tool name, and the exact tool call and its output. This is a *release* repo - the fix is applied upstream by the maintainer, so please file an issue rather than a pull request.

---

## Related repositories

The JGS SysML toolchain spans two MCP bridges and several skills packs. This repository is one part; the others:

| Repository | What it is | Access |
|---|---|---|
| [jgs-magic-sysmlv1-mcp](https://github.com/jgsystemsconsulting/jgs-magic-sysmlv1-mcp) | MCP bridge for live SysML v1 models in CATIA Magic (MSOSA). FREE tier is read-only; a PRO licence adds write tools, and ENTERPRISE adds administrative tools. | Free; PRO and ENTERPRISE by licence |
| jgs-magic-sysmlv2-mcp | MCP bridge for live SysML v2 models in CATIA Magic. FREE tier is read-only; a PRO licence adds write tools, and ENTERPRISE adds administrative tools. | Free; PRO and ENTERPRISE by licence. Request access via https://labs.jgsystemsconsulting.com/licensing.html |
| [jgs-magic-sysmlv1-read-skills](https://github.com/jgsystemsconsulting/jgs-magic-sysmlv1-read-skills) | Free read-only analysis skills for SysML v1. | Free |
| jgs-magic-migration-pro-skills | Standalone migration skills pack: v1→v2 inventory, write, and cross-model gap analysis. | Proprietary; request access via https://labs.jgsystemsconsulting.com/licensing.html |
| jgs-magic-sysmlv1-pro-skills (this repository) | Write-capable skills for SysML v1; the paid companion to the read skills. | Proprietary; request access via https://labs.jgsystemsconsulting.com/licensing.html |
