# Unhobble

Find instructions your AI agent has outgrown. Unhobble reviews project rules, prompts, skills and agent loops, then asks what would change if you removed a step.

## Install

Install globally with the [skills CLI](https://skills.sh/docs/cli).

```sh
npx skills add artreimus/unhobble --skill unhobble -g
```

Omit `-g` to install in the current project. If you already have a skill named `unhobble`, back it up before replacing it.

## Try it

Ask your agent to use Unhobble on a real task.

> Use unhobble to review the instructions loaded for a bug fix. Show where each repeated check comes from and propose exact edits. Leave files unchanged.

> Use unhobble to review our agent after a model upgrade. Which steps could become optional? Include a test for the failure each step was meant to prevent.

A review uses existing evidence and leaves the files and running harness alone. Ask for cleanup explicitly to apply supported changes. The skill keeps approvals, access and spending limits, required checks, and recovery paths. It treats unverified changes in behavior as proposals.

## Inside the skill

- [Skill instructions](skills/unhobble/SKILL.md)
- [Prompts and skills](skills/unhobble/references/prompt-patterns.md)
- [Harness code](skills/unhobble/references/harness-patterns.md)
- [Measuring a change](skills/unhobble/references/measurement.md)
- [Four evaluation cases](skills/unhobble/evals/evals.json)
