# Luminos

Luminos is a file system intelligence tool. Point it at a directory and it
runs a multi-pass agentic investigation via the Claude API: a survey pass,
isolated dir-loop agents per directory, and a synthesis pass that produces
a project-level verdict with severity-ranked flags. A lightweight base scan
runs first to feed the agent its initial picture of the target.

---

## Current State

- **Phase:** Active development — core pipeline stable, scaling and domain intelligence planned
- **Last worked on:** 2026-04-06
- **Last commit:** merge: add -x/--exclude flag for directory exclusion
- **Blocking:** None

---

## Quick Links

| Page | Contents |
|---|---|
| [Architecture](Architecture) | Module breakdown, data flow, AI pipeline |
| [Internals](Internals) | Code-level tour: dir loop, cache, prompts, where to make changes |
| [Development Guide](DevelopmentGuide) | Setup, git workflow, testing, commands |
| [Roadmap](Roadmap) | Phase status — pointer to PLAN.md and open issues |
| [Session Retrospectives](SessionRetrospectives) | Full session history |

---

## At a Glance

```bash
python3 luminos.py <target>                            # full investigation
python3 luminos.py --fresh <target>                    # ignore cached results
python3 luminos.py -x .git -x node_modules <target>    # exclude dirs
python3 luminos.py --json -o report.json <target>      # JSON output
python3 luminos.py --clear-cache                       # wipe /tmp/luminos/
```

---

## Repository

https://forgejo.labbity.unbiasedgeek.com/archeious/luminos
