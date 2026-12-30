# Practical 01 — Finalization Report

**Date:** 2026-12-30
**Practical:** `practical/01-network-interface-investigation.md`
**Audit:** `reports/practical-01-technical-audit.md` (score 81/100 at audit time)

---

## 1. Summary

All audit findings have been resolved. The practical has been corrected, expanded, fully redacted, and validated (K1–K10 pass). Original screenshots were preserved in `screenshots/01-network-interfaces-original/`; published copies live in `screenshots/01-network-interfaces/`.

## 2. Resolution of Audit Findings

| Phase | Findings | Status |
|-------|----------|--------|
| A | A1–A4 (state/mode, §4.3 table, §3.6) | **FIXED** |
| B | B1–B8 (abridged labels, TAP evidence, §12.10/§12.13/§12.4/§12.8, MAC wording) | **FIXED** |
| C | C1–C14 (MTU, §3.7 Address Scope, fe80 sentence, STP↔state forwarding, §12.7 ASCII, trims) | **FIXED** |
| D1–D3 | Heading hierarchy, TOC, blank runs | **FIXED** |
| D4 | Evidence embeds (Section 11 rewrite) | **FIXED** — 10 subsections + inventory table, all 18 screenshots embedded |
| D5-doc | Screenshot renames in doc | **FIXED** — content-accurate RENAME map applied |
| D6 | Diagrams | **FIXED** — `multipass-network-architecture.png` + `virtual-networking-overview.png` created and embedded; 4 empty placeholders deleted |
| E1–E4 | Redaction pipeline | **COMPLETE** — E4 PASS, 18 files |
| F | SOC relevance | **COMPLETE** — Sections 7 and 12.14 |
| H | Exercises + answer key | **COMPLETE** — 10 exercises, full key |
| I | Knowledge assessment + answers | **COMPLETE** — 20 questions, full key |
| J | SOC interview prep | **COMPLETE** |
| K | Validation K1–K10 | **10/10 PASS** |

### Audit errors (not applicable)
- Screenshot attribution claims for §12.8 / §12.9 / C2: audit misread embed sources; actual embeds resolve correctly (verified by K6).

## 3. Privacy / Redaction

- Markdown: `10.134.142.*` → `10.x.x.*`; MAC OUI + full address → `xx:xx:xx:xx:xx:xx`; no username/hostname leaks (K5 pass).
- Screenshots: prompt rows blacked; Wi-Fi IPv4/broadcast blacked; MACs/fe80/UUIDs blacked; Docker IDs kept at 12 chars; opaque rectangles only.
- Originals: preserved, unmodified, in `screenshots/01-network-interfaces-original/` (safe to delete after user confirms redacted set is final).

## 4. Deliverables Inventory

| File | Purpose |
|------|---------|
| `practical/01-network-interface-investigation.md` | Main practical (12 sections, diagrams, 18 embeds) |
| `practical/independent-exercises.md` | 10 exercises (★–★★★) |
| `reports/practical-01-exercise-answer-key.md` | Exercise solutions |
| `reports/practical-01-knowledge-assessment.md` | 20-question assessment |
| `reports/practical-01-knowledge-assessment-answers.md` | Assessment answers + scoring |
| `reports/practical-01-soc-interview-preparation.md` | Interview guide |
| `reports/practical-01-technical-audit.md` | Original audit (318 lines) |
| `reports/practical-01-finalization-report.md` | This report |
| `reports/topic-01-learning-summary.md` | Topic summary |
| `diagrams/multipass-network-architecture.png` | VM↔TAP↔bridge diagram |
| `diagrams/virtual-networking-overview.png` | 4-layer technology overview |
| `screenshots/01-network-interfaces/*.png` | 18 redacted screenshots |

## 5. Validation (K1–K10)

| Check | Result |
|-------|--------|
| K1 Single H1 | PASS |
| K2 No heading skips | PASS |
| K3 TOC exists | PASS |
| K4 No placeholders | PASS |
| K5 No privacy leaks | PASS |
| K6 Images resolve | PASS |
| K7 Section 11 embeds ≥5 | PASS (10) |
| K8 Deliverables exist | PASS |
| K9 No empty diagrams | PASS |
| K10 18 redacted screenshots | PASS |

**Overall: 10/10 PASS.**

## 6. Git Status

Branch `main`, zero commits; all work is untracked working-tree changes. No commits, staging, or history operations were performed (per instruction).

## 7. Notes for Future Work

- If originals are no longer needed, `screenshots/01-network-interfaces-original/` can be deleted — only after confirming the redacted set is final.
- `notes/redaction-progress.md` contains session scratch notes (E2/E4 portions now historical); delete or archive at will.
