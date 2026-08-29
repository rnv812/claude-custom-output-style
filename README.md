# claude-custom-output-style

A Claude Code **output style** that makes Opus 5 answer in short, dense, actionable text instead of long decorated walls of markdown.

Install it once and every session in that account behaves this way. No per-launch flags, no copy-paste into prompts.

## What it does

- Kills the verbose tics: "load-bearing", "the real tension", "worth stating plainly", decorative headings, emoji, filler praise.
- Puts the conclusion last, because that is the first thing you read in a terminal.
- Adds **reference points** (`F1`, `D2`, `O3`, `R1`, `Q1`, `A1`) so you can reply "do A2" instead of re-describing the item.
- Adds **aliases** you can type mid-conversation: `scr`, `eli`, `foc`, `ref`.
- Sets hard scope boundaries: do what was asked, do not drift into refactors, cleanup, or docs nobody requested.

The full text lives in [output-styles/custom.md](output-styles/custom.md).

## Install

```bash
git clone https://github.com/rnv812/claude-custom-output-style.git
cp claude-custom-output-style/output-styles/custom.md ~/.claude/output-styles/custom.md
```

Then in Claude Code:

```
/output-style custom
```

That writes `"outputStyle": "custom"` into `~/.claude/settings.json`. To scope it to one project instead, put the same key in that project's `.claude/settings.json`.

Verify: run `/output-style` and check that `custom` is marked active.

## Credit and how this differs from the original

The prompt text is adapted from **[disler/fixing-smartass-opus-5](https://github.com/disler/fixing-smartass-opus-5)** (MIT), specifically `sr_opus_5_system_prompt.md`. The patterns, reference codes, boundaries, aliases, and examples are that project's work.

The difference is delivery:

| | disler/fixing-smartass-opus-5 | this repo |
|---|---|---|
| Mechanism | system prompt file | Claude Code output style |
| Applied via | `--append-system-prompt-file` on every launch | `/output-style custom`, saved in settings |
| Scope | that one session | every session, globally or per project |
| Coding instructions | replaced/appended manually | preserved via `keep-coding-instructions: true` |

Same intent, less friction. An output style is the native Claude Code slot for exactly this kind of instruction, so it survives restarts, applies to `/resume`, and can be toggled off with one command when you want the default behavior back.

## Tuning it

This repo exists so the prompt can drift from upstream. Edit `output-styles/custom.md`, copy it to `~/.claude/output-styles/`, start a new session.

Things worth adjusting:

- The banned-phrase list. Add whatever tics you personally keep seeing.
- The examples in section 5. They teach the style more than the rules do, so replacing them with examples from your own work changes behavior the most.
- `keep-coding-instructions`. Leave it `true` unless you want to drop Claude Code's built-in coding guidance entirely.

## License

MIT. See [LICENSE](LICENSE). Upstream prompt text is MIT from disler/fixing-smartass-opus-5.
