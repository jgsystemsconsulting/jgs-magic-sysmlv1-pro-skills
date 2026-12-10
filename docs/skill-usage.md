<!--
Copyright (c) 2026 JG Systems Consulting Ltd. All Rights Reserved.
See LICENSE for terms.
-->

# Skill Usage Guide — JGS SysML v1 PRO Skills

## Entry points

The PRO skill is invoked directly:

```
/jgs-v1-import-requirements  <describe the document and target package>
```

There is no PRO dispatcher — the free pack's `/jgs-v1` dispatcher routes free-tier requests and will
point you to the PRO skills when a request needs them.

The migration skills (jgs-v1-migrate-read, jgs-v1-migrate-write, jgs-v1-cross-model) have moved to the standalone jgs-magic-migration-pro-skills repository.

## Tier requirements

`jgs-v1-import-requirements` requires the **jgs-magic-sysmlv1-mcp PRO licence**.

- `jgs-v1-import-requirements` is **write-tier** — it creates Requirement blocks in the model, so it
  needs PRO write access and `enable_writes`.

If the bridge reports a FREE tier, the skill will tell you PRO access is required.

## Typical workflow

1. Import (`jgs-v1-import-requirements`) — legacy requirements into v1

## Troubleshooting

**"Bridge is not reachable"** — ensure CATIA Magic is open with a SysML v1 project loaded and the
jgs-magic-sysmlv1-mcp plugin is active.

**"PRO licence required" / write blocked** — confirm the bridge is licensed at the PRO tier; the
free tier cannot run write-tier tools.

**Results seem truncated** — some bridge tools cap at 50 results or 2000 elements. Use qualified
names for exact lookups, or scope the skill to a specific package. See the skill's **Common
Mistakes** table for tool-specific gotchas.
