# AGENTS.md

## What this repo is

Warhammer 40,000 10th edition battle calculator: a Nuxt 3 PWA for mathhammer combat odds, army lists, unit datasheets and BattleScribe roster import. Registered in the factory as `battle-calculator`.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues, via the `gh` CLI. Read `docs/agents/issue-tracker.md` before any tracker write.

### Triage labels

Five triage roles, eight stage labels, three priority labels: `docs/agents/triage-labels.md`. Stage labels are the pipeline state machine: exactly one per open ticket, and a transition removes the old label and adds the new one in one call.

### Factory

Registered in `~/.config/factory/projects.ts`. The pipeline lives at https://github.com/shadow81627/factory.

## Build commands

yarn 4.1.0: `yarn dev`, `yarn build`, `yarn lint`, `yarn typecheck`. There is no test script yet.

## Token optimization

Prefer `grep` over reading whole files when hunting one symbol. Read only the line ranges you need.

## Coding standards

`CODING_STANDARDS.md` at the root is binding on all agent output. Read it before writing code or docs. `/code-review` enforces it.
