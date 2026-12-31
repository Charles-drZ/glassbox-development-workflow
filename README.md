[← Apple developer profile](https://github.com/Charles-drZ)

# How I build GlassBox with Claude and Codex

The engineering workflow behind [GlassBox](https://github.com/Charles-drZ/glassbox-showcase). It is a working practice, not a product or a benchmark.

## Roles

- **Me:** product decisions, acceptance and irreversible steps.
- **Claude:** coordination, development, review and integration.
- **Codex:** development and independent review.

## Flow

```text
accepted scope (Linear)
  → one branch, one writer
  → small commits
  → independent review of the full diff
  → Xcode Cloud build and tests
  → device check where it matters
  → merge
  → release decision
```

## Rules that hold

- No agent accepts its own work, and a report is not evidence.
- Rewards, persistence, sync, health data and purchases are only changed on an explicit request.
- A green build does not prove that an interaction works on a real iPhone.

## Earlier notes

The pages under [docs/](docs/) describe an earlier, Codex-only version of this workflow and are kept as history.

---

The application source, private prompts, internal tracker data, credentials and automation configurations are not published here.
