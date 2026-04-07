# Architecture

## Overview

Luminos is a zero-dependency Python CLI at its base. The `--ai` flag layers an
agentic investigation on top using the Claude API. The two layers are strictly
separated — the base scan never requires pip packages.

**Entry point:** `luminos.py` — argument parsing, scan orchestration, output routing.

---

## Module Map

| Module | Purpose | External commands |
|---|---|---|
| `luminos.py` | Entry point — arg parsing, scan(), main() | None |
| `luminos_lib/tree.py` | Recursive directory tree with file sizes | None (os) |
| `luminos_lib/filetypes.py` | Classifies files into 7 categories | `file --brief` |
| `luminos_lib/code.py` | Language detection, LOC counting, large file flagging | `wc -l` |
| `luminos_lib/recency.py` | Finds N most recently modified files | `find -printf` |
| `luminos_lib/disk.py` | Per-directory disk usage | `du -b` |
| `luminos_lib/report.py` | Formats report dict as terminal output | None |
| `luminos_lib/watch.py` | Continuous monitoring loop with snapshot diffing | None |
| `luminos_lib/capabilities.py` | Optional dependency detection, cache cleanup | None |
| `luminos_lib/cache.py` | AI investigation cache — read/write/clear/flush | None |
| `luminos_lib/ast_parser.py` | tree-sitter code structure parsing | tree-sitter |
| `luminos_lib/prompts.py` | System prompt templates for AI loops | None |
| `luminos_lib/ai.py` | Multi-pass agentic analysis via Claude API | anthropic, python-magic |

---

## Base Scan Data Flow

```
scan(target)
    build_tree()           → report["tree"], report["tree_rendered"]
    classify_files()       → report["file_categories"], report["classified_files"]
    detect_languages()     → report["languages"], report["lines_of_code"]
    find_large_files()     → report["large_files"]
    find_recent_files()    → report["recent_files"]
    get_disk_usage()       → report["disk_usage"], report["top_directories"]
    └── returns report dict
```

---

## AI Pipeline (--ai flag)

```
analyze_directory(report, target)
    │
    ├── _discover_directories()     find all dirs, sort leaves-first
    │
    ├── per-directory loop (each dir, up to max_turns=14)
    │       _build_dir_context()    list files + sizes
    │       _get_child_summaries()  read cached child summaries
    │       _run_dir_loop()         agent loop: read files, parse structure,
    │                               write cache entries, submit_report
    │                               Tools: read_file, list_directory,
    │                               run_command, parse_structure,
    │                               write_cache, think, checkpoint,
    │                               flag, submit_report
    │
    ├── _run_synthesis()            one-shot aggregation of dir summaries
    │       reads all "dir" cache entries
    │       produces brief (2-4 sentences) + detailed (free-form)
    │       Tools: read_cache, list_cache, flag, submit_report
    │
    └── returns (brief, detailed, flags)
```

---

## Cache

Location: `/tmp/luminos/<investigation_id>/`

Two entry types, both stored as JSONL:

**File entries** (`files.jsonl`):
```
{path, relative_path, size_bytes, category, summary, notable,
 notable_reason, cached_at}
```

**Dir entries** (`dirs.jsonl`):
```
{path, relative_path, child_count, summary, dominant_category,
 notable_files, cached_at}
```

**Flags** (`flags.jsonl`):
```
{path, finding, severity}   severity: info | concern | critical
```

Cache is reused across runs for the same target. `--fresh` ignores it.
`--clear-cache` deletes it.

---

## Key Constraints

- **Base tool: no pip dependencies.** tree, filetypes, code, disk, recency,
  report, watch use only stdlib and GNU coreutils.
- **AI deps are lazy.** `anthropic`, `tree-sitter`, `python-magic` imported
  only when `--ai` is used. Missing packages produce a clear install error.
- **Subprocess for OS tools.** LOC counting, file detection, disk usage, and
  recency shell out to GNU coreutils. Do not reimplement in pure Python.
- **Graceful degradation everywhere.** Permission denied, subprocess timeouts,
  missing API key — all handled without crashing.

---

## AI Model

`claude-sonnet-4-20250514`

**Context budget.** 70% of 200,000 tokens (140,000) — Sonnet 4's real
context window with a 30% safety margin. The budget is checked against
the *latest* per-call `input_tokens` reading (the actual size of the
context window in use), not the cumulative sum across turns. Early
exit flushes partial cache on budget breach. See #44.

**Per-loop turn cap.** Each dir loop runs for at most `max_turns = 14`
turns. This is a sanity bound separate from the context budget — even
on small targets the agent should produce a `submit_report` long
before exhausting 14 turns. The cap exists to prevent runaway loops
when the agent gets stuck (e.g. repeatedly retrying a failing tool
call). If we observe legitimate investigations consistently hitting
14, raise the cap; do not raise it speculatively.

**Per-loop message history growth.** Tool results are appended to the
message history and never evicted, so per-turn `input_tokens` grows
roughly linearly across a loop (~1.5–2k per turn observed on
codebase targets). At the current `max_turns=14` cap this stays well
under 200k. Raising `max_turns` significantly (e.g. via Phase 3
dynamic turn allocation) would expose this — see #51.

Pricing tracked and reported at end of each run.
