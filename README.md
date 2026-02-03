# hype 🔥

> Plan → Document → Implement → Test → Repeat

Document-driven development skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

## Install

```bash
# marketplace
/plugin marketplace add rxxuzi/hype
/plugin install hype@hype

# or just clone it
git clone https://github.com/rxxuzi/hype.git
cp -r hype/skills/hype ~/.claude/skills/hype
```

## How It Works

hype keeps your project on track with 4 files in `.hype/`:

| File | Who writes | What it's for |
|------|-----------|---------------|
| `IDEA.md` | You (+ Claude) | Your scratchpad. Dump ideas here whenever. Tell Claude to jot things down too. |
| `TODO.md` | Claude + You | The game plan. Phased, prioritized, verifiable. |
| `PROGRESS.md` | Claude | What's done. Append-only log. |
| `KNOWLEDGE.md` | Claude | Project brain. Survives session restarts. |

```
IDEA → TODO → PROGRESS → KNOWLEDGE
think    plan    execute     learn
```

## Usage

```
/hype Build a JSON parser in C lang
```

or just talk to Claude:

```
"Let's build a chat server in Scala. Use hype!"
```

Then Claude will:
1. Set up `.hype/` with all tracking files
2. Plan tasks **with you** — won't start without your OK
3. Document → Implement → Test → Update for each task
4. Never advance without passing tests

Works with **any language** — Rust, Java, C, Python, Scala, Go, asm, whatever.
Even works for **non-code** projects like writing or research.

## Example

After a few cycles, your `.hype/` looks like this:

**.hype/TODO.md**
```markdown
## Phase 1 — Foundation
- [x] P0: Set up project with Cargo.toml
- [x] P0: Define Token enum

## Phase 2 — Core
- [~] P1: Implement lexer
- [ ] P1: Implement parser
```

**.hype/KNOWLEDGE.md**
```markdown
## Architecture
- Hand-written recursive descent parser, no external deps

## Gotchas
- Unicode escape sequences in strings not yet supported
```

## License

MIT License - see [LICENSE](LICENSE) file for details