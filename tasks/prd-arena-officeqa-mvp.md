# PRD: Arena OfficeQA MVP Solution

## Introduction

Build a minimal viable AI agent solution for the Arena OfficeQA competition hosted by Sentient. The agent must answer financial questions grounded in U.S. Treasury Bulletin documents (1939-2025), producing precise numerical answers. The goal is to get a working submission that correctly answers a subset of the 246-question benchmark, using Claude Code (or Codex as fallback) with an Anthropic API key.

**Constraint:** The `arena auth` service has DNS issues (`auth.arena.dev`), so the initial focus is on building and locally testing the solution. Submission will happen once auth is resolved or an alternative path is found.

## Goals

- Get a working agent configuration (`arena.yaml`) that can process OfficeQA questions
- Create an effective prompt template (`prompts/officeqa_prompt.j2`) for financial document reasoning
- Build skills/reference files that give the agent domain context about Treasury Bulletins
- Validate correctness on 3-5 sample questions before scaling
- Produce a solution proposal document for the Discord showcase (deliverable by EOD March 15, 2026)

## User Stories

### US-001: Environment Setup
**Description:** As a competitor, I want to install the Arena CLI and set up my project structure so that I have the scaffolding to build my solution.

**Acceptance Criteria:**
- [ ] Arena CLI installed via `install.sh` (requires `uv`)
- [ ] `arena` command available on PATH
- [ ] Project directory created with expected structure: `arena.yaml`, `prompts/`, `skills/`
- [ ] If `arena init` fails due to DNS, manually create the template structure based on documentation

### US-002: Arena YAML Configuration
**Description:** As a competitor, I want to configure `arena.yaml` to use Codex agent with an Anthropic model so that I have a working agent harness.

**Acceptance Criteria:**
- [ ] `arena.yaml` specifies Codex as the agent (fallback from Claude Code since Arena supports Codex)
- [ ] Model set to `anthropic/claude-sonnet-4-5-20250929` (cost-effective for iteration)
- [ ] Prompt template path points to `prompts/officeqa_prompt.j2`
- [ ] Skills directory points to `skills/`
- [ ] Configuration is valid YAML and parseable by the Arena CLI

### US-003: Prompt Template for OfficeQA
**Description:** As a competitor, I want a Jinja2 prompt template that guides the agent to find, read, and extract numerical answers from Treasury Bulletin documents.

**Acceptance Criteria:**
- [ ] Template at `prompts/officeqa_prompt.j2` accepts the question as input
- [ ] Prompt instructs the agent to: (1) identify which document(s) are relevant, (2) locate the specific table/section, (3) extract the exact numerical value, (4) output ONLY the number as the final answer
- [ ] Prompt includes guidance on handling common Treasury Bulletin formats (tables, footnotes, units like "millions of dollars")
- [ ] Prompt instructs the agent to be precise about units, rounding, and scale (critical for 1% tolerance scoring)
- [ ] Prompt handles both "easy" and "hard" question types

### US-004: Skills / Reference Files
**Description:** As a competitor, I want reference files in `skills/` that help the agent understand Treasury Bulletin document structure and common financial terminology.

**Acceptance Criteria:**
- [ ] `skills/treasury-bulletin-guide.md` — overview of document structure, common table formats, section organization
- [ ] `skills/financial-terms.md` — glossary of key financial terms appearing in Treasury Bulletins (e.g., "public debt", "gross federal debt", "trust funds")
- [ ] `skills/answer-format.md` — explicit instructions on how to format numerical answers (no commas, no dollar signs, correct units/scale)
- [ ] Reference files are concise enough to fit in agent context without overwhelming it

### US-005: Local Validation on Sample Questions
**Description:** As a competitor, I want to test my agent on 3-5 sample OfficeQA questions to verify it produces correct answers before scaling.

**Acceptance Criteria:**
- [ ] Download or reference 3-5 sample questions from the OfficeQA dataset
- [ ] Run the agent on each question and capture the output
- [ ] Compare outputs against ground truth with 1% tolerance
- [ ] At least 1 out of 3 easy questions answered correctly (baseline threshold)
- [ ] Document which questions pass/fail and why

### US-006: Solution Proposal Document
**Description:** As a competitor, I want a written solution proposal to share in the Discord showcase as the competition deliverable.

**Acceptance Criteria:**
- [ ] Document describes the approach: agent choice, model selection, prompt strategy, skills used
- [ ] Includes results from sample question testing (US-005)
- [ ] Describes planned improvements for subsequent iterations
- [ ] Formatted for Discord sharing (concise, readable)
- [ ] Saved to `tasks/solution-proposal.md`

## Functional Requirements

- FR-1: The `arena.yaml` must configure a supported agent (Codex) with Anthropic model credentials
- FR-2: The prompt template must accept a `question` variable and produce a single numerical answer
- FR-3: The prompt must instruct the agent to search the document environment for relevant Treasury Bulletin files
- FR-4: Skills files must be loadable by the agent as additional context
- FR-5: The agent output must be a bare numerical value (no units, no formatting) to match the scoring system
- FR-6: The solution must work within the Arena platform's execution environment (agent runs in a sandbox with access to Treasury Bulletin documents)

## Non-Goals

- Running against the full 246-question dataset (too expensive for MVP)
- Building custom MCP servers (optimization for later iterations)
- Fine-tuning or training models
- Achieving top leaderboard position (goal is a working baseline)
- Solving the `arena auth` DNS issue (out of our control)
- Building a custom agent from scratch (we use pre-built agents)

## Technical Considerations

- **Agent runtime:** The Arena platform runs your chosen agent in a sandbox. The agent gets access to an environment with Treasury Bulletin documents and must produce answers autonomously.
- **Model cost:** Using `claude-sonnet-4-5-20250929` for iteration is cheaper than Opus. Consider switching to a free OpenRouter model for initial prompt development.
- **Document format:** Treasury Bulletins are likely PDFs or converted text files. The prompt must handle both tabular and prose formats.
- **Scoring:** Fuzzy numeric matching with 1% tolerance. An answer of 100 would match ground truth of 99-101. This means precision matters but minor rounding differences are forgiven.
- **DNS blocker:** `auth.arena.dev` has DNS issues. Workaround options: (1) wait for fix, (2) use alternative DNS, (3) manually construct the project template.
- **OfficeQA repo:** https://github.com/databricks/officeqa contains the benchmark dataset and documentation.

## Success Metrics

- Agent successfully processes at least 1 OfficeQA question end-to-end
- At least 1/3 easy sample questions answered correctly (within 1% tolerance)
- Solution proposal document completed and ready for Discord showcase
- Total API spend under $5 for MVP iteration

## Open Questions

- What is the exact file format of Treasury Bulletins in the Arena sandbox (PDF, TXT, CSV)?
- Can Claude Code be used directly as an Arena agent, or must we use one of the four supported agents (Codex, OpenHands, Goose, OpenCode)?
- Is there a way to bypass the `arena auth` DNS issue or get the template structure from another source?
- What specific fields does `arena.yaml` support? (Need docs or an example from someone who ran `arena init`)
- Are there sample questions available without running the full benchmark?
