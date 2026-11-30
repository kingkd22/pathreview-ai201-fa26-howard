# JOURNAL

## Unit 7 — Issue selection

**Issue link:** https://github.com/codepath/pathreview-ai201-fa26-howard/issues/56

**Issue title:** Structural chunker silently drops documents that contain no headings

**Tier:** [x] Tier 1  [ ] Tier 2  [ ] Tier 3

**Problem summary:**
The ingestion pipeline's structural chunker (`ingestion/chunking/structural_chunker.py`) splits markdown into chunks at heading boundaries before they are embedded into the RAG index. In `_extract_sections()`, content lines are only collected after a heading has been seen. A document with no `#` headings, like a plain-text resume or a bare README, produces no sections, and `chunk()` returns an empty list. Nothing is logged and no error is raised, so the whole document silently goes missing from retrieval, and reviews can't draw on it. A successful fix makes heading-less documents produce at least one chunk, either as a single block or by falling back to the semantic chunker when they're too large. The fix should also remove the `xfail` marker on `test_document_with_no_headings` in `tests/unit/test_structural_chunker.py` so it runs as a normal passing test.

**Branch name:** `fix/56-chunker-no-headings`

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [x] Issue added to cohort ledger

### Selection notes ("Is this right for me?")

- **Scope fits:** The bug is in one method of one file, and one existing test confirms the fix. I don't need to change the API, database, or frontend.
- **Reproducible:** Running `StructuralChunker().chunk("This is a plain document with no headings at all. " * 20, {})` locally returns `0` chunks. The covering test is marked `xfail(strict=True)` for issue #56.
- **Tier match:** This is my first contribution to a large codebase, so I started with Tier 1. It's small, but I still have to understand how sections and the semantic sub-chunking fallback fit together, and I'll practice the whole workflow: branch, conventional commits, green CI, and a PR.
- **Not taken:** I first chose #60, but it was already claimed in the cohort ledger. No one had commented on #56 or added it to the ledger when I switched.
- **Something to watch:** Text that comes *before* the first heading in a document is dropped by the same logic. I'll check whether my fix should cover that case too, or whether it's out of scope for this issue.

## Unit 8 — Reproduction & solution planning

**Reproduction commit link:** https://github.com/kingkd22/pathreview-ai201-fa26-howard/commit/b45151b8a4c47e8f4fa1c3e4a44cf8dde6bb18ce

**Reproduction summary:**
I passed a plain README with no `#` headings through `StrategySelector` with `source_type: "readme"`, which is the real ingestion path. It returned 0 chunks. The same text with `source_type: "resume"` returned 1 chunk, and a heading-less README of about 2,400 tokens also returned 0. I committed two new `xfail(strict=True)` tests covering these cases next to the existing one. With `--runxfail`, all three fail with `assert 0 >= 1` / `assert 0 > 1`.

**PLAN.md link:** https://github.com/kingkd22/pathreview-ai201-fa26-howard/blob/fix/56-chunker-no-headings/PLAN.md

**Walkthrough video (recommended):** [link to your Loom video, ≤2 min — recommended, not graded]

**Blockers or open questions:**
- **Correction to Unit 7:** only READMEs go through the structural chunker (resumes use the semantic chunker), so the bug affects heading-less READMEs, not resumes.
- **Intro text before the first heading:** this is also silently dropped (for example, `"Intro...\n\n# Usage\nRun the tool."` keeps only `"Run the tool."`). It comes from the same lines of code, so I plan to fix it too, but I'll confirm with a mentor that this isn't scope creep.
- **Black version mismatch:** the pre-commit hook pins black 24.1.0, but CI installs the latest black, and the two disagree on an existing test in this file. For my commits I'm using the project venv's black, which matches CI.

### Reproduction steps

```bash
.venv/bin/python -c "
from ingestion.chunking.strategy_selector import StrategySelector
text = 'This project is a CLI tool for tracking habits. It is written in Python. ' * 3
print(len(StrategySelector().chunk(text, {'source_type': 'readme'})))  # 0 (expected >= 1)
print(len(StrategySelector().chunk(text, {'source_type': 'resume'})))  # 1
"
.venv/bin/python -m pytest tests/unit/test_structural_chunker.py --runxfail -q  # 3 failed, 14 passed
```

## Unit 9 — Solution building & PR submission

### Check-in 1 (mid-week)

**Current progress:**
All five sub-tasks from PLAN.md are done. `_extract_sections()` now collects every non-heading line, saves text before the first heading (or a whole heading-less document) as a level-0 section with an empty `heading_path`, and skips sections that are empty after stripping. The unused `current_level` variable now sets the section level, so its `# noqa: F841` is gone. Heading-less documents over 800 tokens are sub-chunked by `SemanticChunker`, the same as large headed sections. I removed the three `#56` `xfail(strict=True)` markers and added three tests: intro text before the first heading, level-0 metadata on heading-less chunks, and no empty chunk from leading blank lines. `make check` and `make test-unit` both pass (381 passed, 52 xfailed for other issues). The repro snippet from Unit 8 now returns 1 chunk for a heading-less README instead of 0.

Commits:
- `fix(ingestion): keep heading-less text in structural chunker` (fix + xfail marker removal)
- `test(ingestion): cover intro text and level-0 metadata in structural chunker`

**Next steps:**
Open a draft PR, request peer review in Slack, address feedback, confirm all five CI jobs are green, and then mark the PR ready for review.

**Blockers:**
- Still waiting to hear whether the text-before-the-first-heading fix is in scope for #56. It comes from the same lines of code, so I included it and will call it out in the PR's reviewer notes.
- The pre-commit hook's black (24.1.0) reformats an existing test that CI's black accepts. I committed with `SKIP=black` and checked formatting with `make format` (CI's black) instead.

---

### Check-in 2 (end of week)

**PR link:** [Upstream PR #86](https://github.com/codepath/pathreview-ai201-fa26-howard/pull/86) (open as a draft)

**Branch:** `fix/56-chunker-no-headings`

**What you built:**
The structural chunker now keeps README text when the document has no headings or starts with an introduction. It stores that text as a level-0 section with an empty heading path and uses the existing semantic chunker for sections over 800 tokens.

**Tests added or updated:**
In `tests/unit/test_structural_chunker.py`, I enabled three regression tests for heading-less input, including a long document and a README routed through `StrategySelector`. I added coverage for level-0 metadata, retaining the introduction, and skipping empty chunks before the first heading.

**Self-review confirmation:** [x] make check passes  [x] make test-unit passes (381 passed, 52 xfailed)

**GitHub checks:** Lint, type checking, unit tests, integration tests, frontend, and eval all passed on commit `0d8eed9`.

**Draft PR feedback received from:** Hamid Kabia.

## Unit 10 — Iteration & reflection

### Reviewer feedback

**Feedback received:** [ ] Yes  [x] No — still awaiting review on the upstream PR

**Summary of feedback:**
PR #86 is open for review. As of November 30, there are no reviewer or maintainer comments on GitHub. My Unit 9 entry records draft feedback from Hamid Kabia.

**How you responded:**

---

### Reflection

**What was harder than you expected?**

Finding where the text disappeared took more work than changing the chunker. My first issue summary mentioned resumes, but tracing the call through `StrategySelector` showed that resumes use the semantic chunker and READMEs use the structural chunker. Running the same heading-less text through both routes made the difference visible. That also helped me catch the related case where an introduction disappeared even though the rest of the README was indexed.

**What did you learn about working in a large codebase?**

I learned to check what callers already depend on before changing a small function. Keeping the existing semantic fallback for sections over 800 tokens let the fix handle long READMEs without introducing a second splitting rule. I also had to think about the metadata that travels with each chunk and verify that leading blank lines still produce no empty chunks. Those details were part of the behavior I needed to preserve.

**How did AI tools help — and where did they fall short?**

AI helped me turn the reproduction into a test matrix and cross-check the PR checklist against local test output and GitHub Actions. The initial local test run failed when the tokenizer data could not be downloaded. I needed to read the error and rerun with network access before I could say the suite passed. AI also could not read the course screenshot from macOS's temporary capture folder. I had to save a copy before we could check the actual assignment instructions.

**What would you do differently if you started over?**

I would reproduce the issue through `StrategySelector` before writing the first journal entry so I could name the affected document type correctly from the start. I would also bring the intro-text example to a reviewer earlier. Showing the exact change in output would make it easier to discuss whether it belongs in the same PR while the patch is still small.

**What are you most proud of from this module?**

I am proud that I turned a silent ingestion failure into a regression test that exercises the normal README path. The same input went from zero chunks to one, and the long-document test showed that the fallback still splits oversized sections. Those tests give a future contributor a concrete way to tell whether README text is being lost again.
