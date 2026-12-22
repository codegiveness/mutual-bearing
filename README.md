# Mutual Bearing

[![Checks](https://github.com/codegiveness/mutual-bearing/actions/workflows/checks.yml/badge.svg)](https://github.com/codegiveness/mutual-bearing/actions/workflows/checks.yml)

A short set of instructions that helps an AI agent do what you actually asked: no less, and nothing you did not ask for.

It is one block of text, about 800 words, that your agent reads with every message, plus two small skills for setup and repair. It works in hosts that load project instructions such as `AGENTS.md` or `CLAUDE.md`. It is not an agent, a model, or a runtime.

## The idea

People think aloud, change their minds, mix questions with orders, and get angry when something goes wrong. That is normal input, not a mistake to correct. "Mutual bearing" means that you and the agent can both see where the work is heading, notice when you have drifted apart, and get back on course.

You keep the goals and the decisions. The agent carries the rest:

- **An order gets done.** "Make it 18 px" needs no second confirmation.
- **A wish, doubt, or question gets an answer or a proposal.** Nothing is built until you say so.
- **A choice that changes the result gets one question,** asked before the work that depends on it.
- **A correction changes the work,** not just the next reply.
- **"Done" means checked.** What was not tested or not finished is said plainly.

When the agent cannot tell an order from something else, a short question costs you seconds. Work started by mistake costs far more.

## Quickstart

With Node.js 22 or later, run this **in the project where you want it**:

```sh
npx skills@latest add codegiveness/mutual-bearing --skill '*' --agent universal
npx mutual-bearing@latest install --project .
```

The first command installs the two skills, the second adds the guidance to `AGENTS.md` and leaves your other text alone. Then reload your agent and check that it loads both.

For Claude Code, other instruction files, offline use, all your projects at once, updates, or removal, see [installation](docs/integration.md).

After that, work normally. There is no special syntax, and your own instructions always take precedence.

## Why it stays short

Every line is read with every message, so a rule has to earn its place: it answers a failure that was seen, and it is tested for what it breaks elsewhere. Rules that sound right often fail that test. In one round, seven wordings meant to remove an unneeded question were tried and all were rejected; two of them made the agent start work nobody had ordered. [Rejected ideas](docs/design.md#rejected-a-rule-for-messages-that-are-text-not-orders) are written down so they are not tried again blindly.

## What to expect

In [tests with messages not used to write the rule](docs/approval-check.md), Claude Opus 5.6 changed nothing too early in 120 of 120 sessions, against 100 of 120 without the guidance, and still did every clear order without asking.

There are limits:

- These are short simulated sessions, mostly on one model. They do not prove the same result in long real work or on other models.
- The guidance has a cost: the agent sometimes asks when your order closely resembles the text it is editing.
- It cannot prevent every misunderstanding. Models still make mistakes, and that is not your fault for prompting badly.
- Text cannot enforce anything. For actions that are hard to undo, such as deleting, paying, publishing, or giving access to a machine, use your host's permission prompts.

## Learn more

- [GUIDANCE.md](GUIDANCE.md): the whole policy.
- [Design](docs/design.md) and [approval check](docs/approval-check.md): the reasons, what was tested, and what was rejected.
- [Diagnosis](docs/diagnosis.md): finding the cause when working together keeps going wrong.
- [Evaluation](evaluation/README.md): how to run the tests yourself. Raw results are not published.
- [Contributing](CONTRIBUTING.md) and [publishing](docs/publishing.md).

[MIT license](LICENSE). Required copyright notices are retained.
