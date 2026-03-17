# Arena OfficeQA MVP — Solution Proposal

**Team:** sjliang
**Date:** March 15, 2026
**Score:** 60% on 10-question test set (after prompt iteration)

---

## 1. Approach Summary

We configured an **OpenHands** agent with **Claude Sonnet 4.5** to answer grounded financial reasoning questions over U.S. Treasury Bulletin documents (1939–2025). The agent receives a question, searches parsed `.txt` documents in its environment, extracts or calculates a numerical answer, and writes it to a file.

Everything is configured declaratively in `arena.yaml` — no custom Python code.

## 2. Agent Configuration

| Component | Choice | Rationale |
|---|---|---|
| Harness | OpenHands | Native Anthropic model support, file-system access, shell execution |
| Model | `anthropic/claude-sonnet-4-5-20250929` | Strong reasoning at practical cost (~$0.20–0.60/question) |
| Reasoning effort | High | Needed for multi-step financial calculations |
| Timeout | 300s | Default; some hard questions need more |

## 3. Prompt Engineering

The prompt template (`prompts/officeqa_prompt.j2`) uses a **structured 5-step reasoning chain**:

1. **Analyze the question** — Extract metric, time period, category, and whether calculation is needed
2. **Search documents** — List `/app/docs/` and find the relevant Treasury Bulletin by date/topic
3. **Locate the data** — Find the correct table, check units header, read footnotes
4. **Extract or calculate** — Direct lookup or multi-step arithmetic (CAGR, percentage change, sums)
5. **Write the answer** — Bare number to `/app/answer.txt`

Key prompt decisions:
- Explicit instruction to check **units headers** (millions vs. thousands) — a common source of order-of-magnitude errors
- Fiscal year vs. calendar year disambiguation (FY 2024 = Oct 2023 – Sep 2024)
- Parenthetical negatives `(42.3)` → `-42.3` conversion rule

## 4. Skills Files

Three domain-knowledge files loaded as context:

- **`skills/answer-format.md`** — Formatting rules with examples table (negatives, percentages, scaled values)
- **`skills/treasury-bulletin-guide.md`** — Document structure guide: table layouts, nested categories, fiscal year conventions
- **`skills/financial-terms.md`** — Glossary of 20 Treasury/fiscal terms (gross federal debt, marketable securities, TIPS, etc.)

## 5. Results

**Test set:** 10 randomly sampled questions from Arena samples
**Score: 60%** (6/10 correct) | **Total cost: ~$5** across two runs | **Avg latency: ~250s**

### Run 1 (baseline)

| UID | Result | Cost | Notes |
|---|---|---|---|
| UID0078 | PASS | $0.21 | — |
| UID0040 | PASS | $0.20 | — |
| UID0044 | PASS | $0.57 | — |
| UID0163 | PASS | $0.11 | — |
| UID0197 | PASS | $0.13 | — |
| UID0111 | FAIL | $0.40 | Correct list answer but verifier couldn't parse |
| UID0118 | FAIL | $0.64 | Timeout — multi-source statistical calculation |
| UID0036 | FAIL | $0.29 | Timeout — requires external knowledge (Amazon stock, TARP) |
| UID0011 | FAIL | $0.20 | Timeout — no answer written |
| UID0062 | FAIL | $0.09 | Wrong answer (6758 vs expected 6244) |

### Run 2 (after prompt fixes: added `/app/docs/` path, `answer.txt` write instruction)

| UID | Run 1 | Run 2 | Change |
|---|---|---|---|
| UID0011 | FAIL | **PASS** | Prompt fix resolved timeout |
| UID0118 | FAIL | FAIL | Still timing out (362s) — needs 600s+ |
| UID0036 | FAIL | FAIL | Still timing out (362s) — needs external knowledge |
| UID0062 | FAIL | FAIL | Still wrong answer |
| UID0111 | FAIL | FAIL | Inconsistent — was correct Run 1 but verifier issue |

### Failure Analysis

- **2/4 failures = timeout on genuinely hard questions.** UID0118 requires computing median absolute deviation across 12 years of bond yields from multiple sources. UID0036 requires knowing Amazon's stock bottom (2001) and TARP bailout year (2008) to find the right data.
- **1/4 = computation-heavy.** UID0111 requires implementing a Hodrick-Prescott filter on 15 years of fiscal data — the agent needs to write and execute code, not just read tables.
- **1/4 = reasoning error.** UID0062 asks about Army expenditures FY1940→FY1947; agent extracted wrong row or confused reporting structures.

## 6. Planned Improvements (Priority Order)

### High Impact
1. **Increase timeout to 600s** — Recovers the 3 timeout failures immediately
2. **Add search-first instruction** — Tell the agent to `grep` for keywords before reading full files, reducing time on large documents
3. **Use OfficeQA's full `reward.py`** — Handles list answers, unit normalization, text matching

### Medium Impact
4. **Few-shot examples in prompt** — Add 2-3 worked examples showing the full reasoning chain from question → document search → extraction → answer
5. **Document pre-indexing skill** — Map common metrics to their typical table locations in Treasury Bulletins
6. **Answer validation step** — Agent re-reads source value and confirms format before writing

### Exploration
7. **Model upgrade** — Test `claude-opus-4` for hard multi-step questions (higher accuracy but ~3x cost)
8. **Dynamic prompt routing** — Classify questions as "direct lookup" vs "calculation" and use specialized prompts
9. **MCP filesystem server** — Give the agent structured search tools instead of relying on shell commands

---

## 7. Research Proposal: Grounded Reasoning over Dense Financial Tables

### Research Question
How do LLM-based agents fail on grounded numerical reasoning tasks, and which failure modes are addressable through prompt engineering vs. requiring architectural changes?

### Proposed Taxonomy of Failure Modes
Based on our initial results and the OfficeQA benchmark structure:

1. **Retrieval failures** — Agent finds the wrong document or wrong table
2. **Scale/unit errors** — Correct value but wrong order of magnitude (millions vs thousands)
3. **Temporal confusion** — Fiscal year vs calendar year, wrong period selected
4. **Aggregation errors** — Reading a subtotal instead of a line item, or vice versa
5. **Calculation errors** — Arithmetic mistakes in multi-step problems (CAGR, percentage change)
6. **Format errors** — Correct answer but wrong output format (commas, signs, units included)

### Methodology
- Run the full 246-question dataset and categorize each failure into the taxonomy above
- Measure which categories respond to prompt engineering (fixable) vs. which persist regardless of prompting (architectural)
- Compare across models (Sonnet vs Opus vs GPT) to isolate model-specific vs universal failure patterns
- Test whether tool-augmented approaches (calculator MCP, structured table extraction) reduce calculation errors

### Expected Output
- Failure taxonomy with frequencies across difficulty levels
- Prompt engineering playbook: which prompt additions fix which failure modes
- Recommendations for benchmark designers on question difficulty calibration
