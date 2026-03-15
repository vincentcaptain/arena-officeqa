# Arena OfficeQA MVP — Solution Proposal

## Agent Choice: Codex

We use the **Codex** harness agent running **Anthropic Claude Sonnet 4.5** (`anthropic/claude-sonnet-4-5-20250929`).

**Why Codex + Claude Sonnet 4.5:**

- Codex provides a sandboxed execution environment with file-system access, letting the agent search and read Treasury Bulletin documents directly.
- Claude Sonnet 4.5 offers strong reasoning capabilities at a practical cost/speed tradeoff — critical for a competition where each task has a 300-second timeout.
- The `reasoning_effort: high` setting ensures the model takes time on multi-step calculations without unnecessary overhead.

## Prompt Engineering Strategy

The prompt template (`prompts/officeqa_prompt.j2`) uses a **structured 5-step reasoning** approach:

1. **Analyze the question** — Extract the metric, time period, and category before searching.
2. **Search for documents** — Locate the relevant Treasury Bulletin file by date and topic.
3. **Locate the data** — Find the correct table, check units headers, and read footnotes.
4. **Extract or calculate** — Handle both direct lookups and multi-step arithmetic (differences, sums, percentage changes).
5. **Format the answer** — Output a bare number matching the source document's scale.

This structured approach prevents common failure modes: skipping footnotes, confusing fiscal vs. calendar years, or outputting formatted text instead of raw numbers.

## Skills Files

Three skills files are loaded into the agent's context at runtime:

- **`skills/answer-format.md`** — Strict formatting rules ensuring output is a bare number with no units, commas, or symbols. Includes an examples table covering edge cases (negatives, percentages, scaled values).
- **`skills/treasury-bulletin-guide.md`** — Navigation guide for Treasury Bulletin document structure: table layouts, nested categories, units headers, fiscal year conventions, and common pitfalls.
- **`skills/financial-terms.md`** — Glossary of 20 key Treasury/fiscal terms (gross federal debt, marketable securities, trust funds, etc.) so the agent correctly interprets domain terminology.

## Planned Improvements

1. **Few-shot examples from sample data** — Add worked examples from `.arena/samples/` to the prompt template showing the full reasoning chain from question to final numeric answer. This should improve accuracy on tricky multi-step questions.

2. **Dynamic prompt selection** — Classify questions as "direct lookup" vs. "calculation" and use specialized prompt variants for each type. Calculation questions could benefit from explicit arithmetic verification steps.

3. **Iterative prompt tuning from run results** — After initial Arena runs, analyze error patterns in `.arena/runs/` output. Common failure modes (wrong scale, wrong fiscal year, wrong subtotal level) can be addressed with targeted prompt additions.

4. **Document pre-indexing skill** — Add a skill file mapping common metrics to their typical table locations in Treasury Bulletins, reducing search time and improving accuracy on time-constrained tasks.

5. **Answer validation step** — Add a self-check instruction where the agent re-reads the source value and confirms the output format before responding, catching transcription and formatting errors.
