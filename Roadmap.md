# Roadmap

Full design notes and open questions live in `PLAN.md` in the repo root.
This page tracks phase status.

---

## Core Philosophy

Move from a **pipeline with AI steps** to **investigation driven by curiosity**.
The agent should decide what it needs to know and how to find it out — not
execute a predetermined checklist.

---

## Phases

### Phase 1 — Confidence Tracking
Add `confidence` + `confidence_reason` to file and dir cache entries.
Agent sets this when writing cache. Enables later phases to prioritize
re-investigation of uncertain entries.

**Status:** Not started

---

### Phase 2 — Survey Pass
Lightweight pre-investigation pass. Agent looks at file type distribution
and tree structure, then answers: what is this, how should I investigate it,
which tools are relevant?

Replaces hardcoded domain detection with AI-driven characterization.
Survey output injected into dir loop system prompts as context.

**Status:** Not started

---

### Phase 3 — Investigation Planning
After survey, a planning pass allocates investigation depth per directory.
Replaces fixed max_turns-per-dir with a global turn budget the agent manages.
Priority dirs get more turns; trivial dirs get fewer; generated/vendored dirs
get skipped.

**Status:** Not started

---

### Phase 4 — External Knowledge Tools
Resolution strategies for uncertainty beyond local files:
- `web_search` — unfamiliar library, format, API
- `package_lookup` — PyPI / npm / crates.io metadata
- `fetch_url` — follow URLs referenced in local files
- `ask_user` — interactive mode, last resort

All gated behind `--no-external` flag. Budget-limited per session.

**Status:** Not started

---

### Phase 5 — Scale-Tiered Synthesis
Calibrate synthesis input and depth to target size:

| Tier | Size | Approach |
|---|---|---|
| small | <5 dirs / <30 files | Per-file cache entries as synthesis input |
| medium | 5–30 dirs | Dir summaries (current) |
| large | 31–150 dirs | Multi-level synthesis |
| xlarge | >150 dirs | Multi-level + subsystem grouping |

**Status:** Not started

---

### Phase 6 — Multi-Level Synthesis
For large/xlarge: grouping pass identifies logical subsystems from dir
summaries (not directory structure). Final synthesis receives 3–10 subsystem
summaries rather than hundreds of dir summaries.

**Status:** Not started

---

### Phase 7 — Hypothesis-Driven Synthesis
Synthesis reframed from aggregation to conclusion-with-evidence. Agent
forms a hypothesis, looks for confirming/refuting evidence, considers
alternatives, then submits.

Produces analytical output rather than descriptive output.

**Status:** Not started

---

### Phase 8 — Refinement Pass
Post-synthesis targeted re-investigation. Agent receives current synthesis,
identifies gaps and contradictions, goes back to actual files (or external
sources), submits improved report.

Triggered by `--refine` flag. `--refine-depth N` for multiple passes.

**Status:** Not started

---

### Phase 9 — Dynamic Report Structure
Synthesis produces a superset of possible output fields; report formatter
renders only populated ones. Output naturally scales from minimal (small
simple targets) to comprehensive (large complex targets).

**Status:** Not started

---

## Open Design Questions

See `PLAN.md` — Known Unknowns and Concerns sections.

Key unresolved items:
- Which search API to use for web_search
- Whether external tools should be opt-in or opt-out by default
- How to handle confidence calibration (numeric vs categorical)
- Config file format and location for tunable thresholds
- Progressive output / interactive mode UX design
