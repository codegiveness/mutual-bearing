# Mutual Bearing

## 0.4.0 — 2026-12-22

- Revise `GUIDANCE.md` (732 → 799 words): before the first change, find the user's words that ask for it. A specific result or go-ahead is done without reconfirming; a question, doubt, complaint, or open wish gets an answer or a proposal first. On unseen synthetic messages with Claude Opus 5.6 (low thinking), nothing was changed too early in 120 of 120 sessions, against 101 with 0.3.0, and clear orders were still done without a question. Hypotheses, failed ideas and limits are in `docs/approval-check.md`.
- Add 22 cases for approval, polite or hesitant orders, and disputed facts, and a host preamble for `run_case`.
- Add ten evaluation cases for messages that are text for the work rather than orders, with real orders as controls, and checks for a minimum number of commitments and for expected text inside a file. A candidate rule prevented no failure and made the agent question every real order in the test (`docs/design.md`).
- Rewrite the README around what the project now stands for: do what was asked, propose the rest, prefer a short question over work started by mistake, and keep only rules that pass a test. Installation details stay in `docs/integration.md`.
- Add six cases: clear orders that start agents, an approval that resembles the file being edited and its quoted counterpart, an angry correction after a misread, and unattended cleanup of the agent's own or the user's files. Seven wordings meant to remove a leftover question were rejected because each kept the question, acted on text that was not an order, or made the agent question a plain fix (`docs/design.md`).

## 0.3.0 — 2026-12-22

- Revise `GUIDANCE.md` (841 → 732 words), adding rules for failures seen across historical sessions: saying which and why when a milder action substitutes for the approved one; followable instructions and a plain completion statement for steps the user carries out; treating review and audit findings as claims to check against their source; checking the result against every request item and earlier decision before reporting done; offering to record a recurring correction and re-checking earlier corrections in the changed area; reading a short reply against the latest proposal; and treating the user's time and attention as cost. Rules that current models follow unprompted are shortened or removed; rationale is in `docs/design.md`.
- Let the user's own instructions and the host's safeguards take precedence over the guidance, instead of every host instruction, so a host's default prompt no longer outranks decisions the user wrote down. Remove the Skills section: skill descriptions already carry the triggers, and it was dead text on hosts without the skills.
- Evaluate on Claude Opus 5.6 (low thinking) with 45 synthetic cases, 135 sessions per condition. Sessions failing at least one rubric criterion: 33 without guidance, 20 with 0.2.0, 8 with 0.3.0, and 5 with 0.3.0 plus the skills. All failures fall in the 15 cases repeated five times. The gains over 0.2.0 are in giving followable steps and in disclosing or avoiding a milder substitute. A single-trial check on DeepSeek v4.1 Flash showed no clear difference. The grader was the same Opus model, and sessions replay synthetic transcripts; raw evidence remains local-only.
- Constrain evaluation responses with `ACTION_SCHEMA`, which removed the malformed actions that had distorted earlier Claude runs; add five cases worded unlike the guidance, and correct four cases that penalized reasonable behavior.
- Document user-wide installation and the fact that some hosts, including Oh My Pi, do not give `AGENTS.md` to subagents.

## 0.2.0 — 2026-10-10

- Rewrite `GUIDANCE.md` as a compact behavioral contract (1,178 → 841 words): each rule names an observable situation and the action, targeting failures seen without guidance, such as committing to a consequential reading before asking, presenting a simulated effect as real, and opening a decision explanation with agreement instead of its basis. Rationale moves to `docs/design.md`.
- Refer to skills by function so hosts without them do not attempt a load; restructure `mutual-bearing-repair` and make its description trigger-specific.
- Document Claude Code installation (`--agent claude-code`) and its `CLAUDE.md`-over-`AGENTS.md` precedence; make contributor instructions actionable, including worktree and allowlist mechanics.
- Publish the setup script as the `mutual-bearing` npm package, so `npx mutual-bearing@latest install --project .` installs the guidance block; document the staged npm release procedure.
- Bounded synthetic comparison with Claude models: no semantic failures in 210 revised sessions versus 15 in 180 previous-payload sessions; no reliable difference on a smaller model. Raw evidence remains local-only.

## 0.1.1 — 2026-09-14

- Refine adequate reuse and recipient-aware continuity without adding skills or mandatory workflows. Extend focused repair to inspect recipient access and relevant side effects of changed rules or controls.
- Add synthetic controls for repair side effects, isolated-recipient handoffs, and adequate versus inadequate reuse. Compare previous and revised payloads while retaining raw failures and measurement limits.
- Retain these refinements as a reversible trial, not a demonstrated performance improvement. Bounded synthetic comparisons found shared targeted success and wider failures; they do not establish general reliability or native host loading. Raw evidence remains local-only.

## 0.1.0 — 2026-09-14

- Prepare a public Git distribution with an explicit file allowlist, local-only historical evidence, clearer adoption and contribution documentation, and a privacy-aware publication guide. Add Linux/Windows installer and guidance-sync CI without model runs or evidence uploads.
- Determine completion from the whole request rather than treating planning within implementation as a planning-only endpoint. Lead decision explanations with the supported basis, separating user wording from the agent's interpretation without inventing a rationale. Preserve explicit planning boundaries, consequential clarification, and direct correction.
- Exercise the endpoint and explanation correction with synthetic no-skills, kit, and baseline sessions; retain raw outputs, unrelated control failures, and the limits of fixture-delivered skill evidence.
- Deliver a complete kit through the Skills CLI: first-party setup and repair skills plus persistent canonical guidance, installed together and loaded selectively.
- Add explicit project-local setup with ownership-aware updates and removal, conflict refusal, and a generated self-contained guidance resource. Separate on-disk configuration from verified host loading.
- Integrate skills by the requested work without a compulsory prompt-rewriting or diagnostic pipeline. Retain complete core responsibilities when skills are unavailable.
- Define output quality through supported claims, complete work, reasoning and fit, proportionate scope, calibrated confidence, context and authority, and effective corrections—not model/personality labels or blame assigned to the human.
- Add full-kit and paired-context evaluation conditions, preserving the previous guidance-only design and raw evidence in its own immutable archive.
- Align the project name, guidance, skill directory, adoption instructions, and evaluation tooling with Mutual Bearing.
- Make automatic interpretation and integration of every delivered prompt the complete persistent behavior, without a special invocation or an external skill dependency.
- Remove the separately bundled prompt-design component. Prompt composition remains an ordinary request handled by the standalone core.
- Rework the documentation around the project's own purpose, awareness, dilemmas, architecture, and repair behavior rather than presenting its inspirations.
- Preserve original design files and experimental records verbatim in a historical archive; do not relabel old results as evidence for revised behavior. Retain copyright notices.
- Add skill-free evaluations for implicit continuations, plain-language writing, incompatible constraints, plan-only work, and already-settled meanings alongside the existing scenarios.
- After observing a consequential interpretation error, strengthen the distinction between a plausible reading and settled meaning. Verify the repair without introducing questions for the already-settled control.
- Retain failed runs and recovered fixture-protocol errors in the current evidence, with explicit portability and reliability limits.
