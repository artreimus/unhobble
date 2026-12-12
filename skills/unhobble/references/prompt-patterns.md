# Prompts and skills

Follow the text a task actually receives. Check inherited and nested instructions, skill descriptions, tool schemas, examples and injected reminders. A file on disk alone proves little about what loads.

Use the active host’s catalog or loader to establish scope. Look for `AGENTS.md` in Codex, `CLAUDE.md` in Claude Code, `GEMINI.md` in Gemini projects and rules under `.cursor/rules` in Cursor. For custom agents, follow prompt assembly through templates, hooks and tool registration. Count aliases once, but check whether the runtime injects the same text twice.

## Cut or relocate

- Replace compulsory planning, narrated reasoning and repeated reviews with acceptance criteria. Keep a plan someone uses and a check that catches a specific failure.
- Remove inventories the agent can cheaply rediscover. Retain surprising paths, prerequisites, exceptions and the reason a rule exists. Resolve conflicting facts against their owner. Flag unresolved policy choices.
- Keep shared decisions at the root and local exceptions where they apply. Move occasional detail behind a link at the decision point. A rule repeated in two files may be the only copy a standalone caller receives.
- Keep skill names, required inputs, output contracts and recovery paths. Test a likely trigger, a similar request that should go elsewhere, and any moved link. Check a standalone skill without project instructions.

## Replace repeated reminders

Verify that enforcement runs on every relevant path and catches the original mistake. A release job that checks a tag can replace a repeated checklist. The agent still needs to know which version file to edit. Keep permission boundaries explicit even when enforced.
