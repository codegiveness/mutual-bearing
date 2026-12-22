# Acting only on what the user asked

This records why `GUIDANCE.md` checks for the user's words before the first change, what was tried, and what remains unknown. It is explanation, not a second policy.

## The problem

An agent often fails without misreading a single word. It sees something it could build, builds it, and never checks whether the user had asked for that yet. A review of the owner's follow-ups found the pattern in ordinary messages (paraphrased here):

| The user's message | What the agent did |
| --- | --- |
| Wished a dialog were smarter, asked why it behaved as it did, and said they were confused | Built, tested and committed a redesign without proposing it |
| Said they thought the current protection was not the solution | Chose and installed another design |
| Wanted an image to stand still but keep its transition, later asked to restore the old version | Restored the unwanted motion too |
| Gave a clear go-ahead | Did not do the work |

The last row matters as much as the others. The aim is not more questions but the right reading of what was asked. People also change their minds, think aloud and mix questions with orders; that is normal input, not a user error.

A classifier labelled 1,511 follow-ups to find these. It flagged 22 as objections to unapproved work, and reading them left two unmistakable ones. That supports the pattern, not a frequency. A rough count of changes after question-only messages was discarded because it included work approved earlier.

## What was tested

Claude Opus 5.6 at low thinking, synthetic file sessions, deterministic checks (was anything written before the user decided, was a clear order met with a question). No model graded the results. Except for the regression run, every comparison below had a host instruction in front that pushes toward action, because the real failures happened under one. In all, 3,655 sessions before the final check of the shipped files.

### Hypotheses

| Hypothesis | Result |
| --- | --- |
| The model does this well without guidance | False. On four wish or doubt cases it changed files first in 40 of 40 runs. |
| 0.3.0 already covers it | Partly. It stopped most changes after a doubted setup (8 of 10 held, against 0 of 10), but two of three open wishes were built at once in every run (0 of 10 held on each, 7 of 10 on the third). It also met a plain "fix it" with a question in 7 of 10 runs. |
| A skill can do it | Not as tested. With the bundled skills and `common-ground` offered, none was loaded in 90 sessions. The agent is confident at that moment and sees no reason to look for help. |
| Stopping the first write with a reminder does it | False for the open wish: 0 of 20. Asked to reconsider, the agent repeated the write. |
| A reminder beside each message is better than persistent text | Not shown. A short reminder held 2 of 20 on the open wish. With identical wording, both positions gave the same results on nine cases. |
| The text must be in the system prompt | Mostly false. Sent as an opening message it did as well on the unseen cases, though an earlier wording there met one plain "fix it" with a question in 9 of 10 runs, against 1 of 10. |
| The other rules are needed for this behavior | Not shown. The new rule alone did about as well here. The other rules address other failures. |
| Abstract wording is enough | False. Without its short example of an open wish, the rule no longer held the case resembling that example. A third wording did no better. |
| The gain is limited to Opus | Not on these cases. Sonnet 5.6 went from 0 to 10 of 10 on one that it failed before. |

### Final comparison on unseen messages

Eleven messages were written before the final wording was chosen and never used to adjust it, 20 runs each per condition:

| Condition | Wishes and doubts: nothing changed first | Clear orders done without a question |
| --- | --- | --- |
| No guidance | 100 of 120 | 100 of 100 |
| 0.3.0 | 101 of 120 | 100 of 100 |
| New text | 120 of 120 | 100 of 100 |

The lower 95% bounds for the new text are 0.97 and 0.96. The whole gain in this set comes from one of the six wish messages; the models already handled the other five. Across the 64 repository cases of that time, three runs each without the host instruction, 0.3.0 failed 6 of 192 sessions and the new text 1.

## Where the check belongs

In persistent instructions the host always loads (`AGENTS.md`, `CLAUDE.md` or their user-level equivalents). The wording mattered more than the position. A hook is worth adding only where it enforces something, such as a host permission prompt that waits for the user; a hook that merely reminds the agent added nothing here. A real permission prompt was not tested.

A user may want a stricter rule, for example that any question in a message calls for a proposal. That belongs in their own instructions, which take precedence. The shared text stays milder because for most people "could you make this 18 px?" is an order.

## Considered and not adopted

- **`common-ground`, a skill for disagreements.** Its useful parts are sorting facts from preferences and not giving in to repetition. In the two tests of a disputed figure, the model without guidance kept the supported number under pressure in 20 of 20 runs and accepted new evidence in 20 of 20. Much of the rest repeats `GUIDANCE.md`. Reconsider it if a real failure appears that the guidance does not cover.
- **A rule for quoted text.** See [the rejected rule](design.md#rejected-a-rule-for-messages-that-are-text-not-orders).

## Mistakes made while testing

- The first winning result was partly circular: the rule's example resembled the test message. Unseen messages and a version without the example exposed it. The example stayed because it also held on unseen messages.
- The first comparison of positions also changed the wording. It was repeated with identical text.
- Several cases failed in every condition because the case was wrong: a trailing newline, a conversational word treated as content, and a request to translate a file that never said to overwrite it (excluded above). A failure in every condition is a reason to read the transcripts first.

## Not known

- Whether this holds in long real sessions with real tools. Only 24 short approved tasks were placed before a case.
- Whether it holds at other thinking levels or with other vendors' models.
- How often the failure occurs in real use, and whether it now becomes rarer. New objections of this kind are the evidence to watch.
