# clot — command lines for people and AI agents on `std.cli`: `--json` answers, `--llms`, env, `.env` and config fallbacks, rules, help extras, man and markdown.

## The first check

Run the tests that reach the change (native tests need Clang 16+; on a host without it, run `blood` in a Clang container):

```sh
blood test src/parse_tests.blood    # or the *_tests.blood beside the file you changed
blood check && blood lint       # finish gate: zero refusals, zero lint findings (lexicon on)
```

## Landing and traps

- **`std.cli` stays the parser.** clot never matches argv itself. Help, usage, errors and the `--completions` scripts are `std.cli`'s own output (`complete.blood` answers `COMPLETE=` from the same rebuilt spec); clot only rebuilds the spec, adds words to argv, and decorates pages. Two tests guard this: help is byte-identical to `cli.help` without extras, and a rebuilt builder-made spec documents, completes and matches like the original. Keep both passing.
- **Private reads are a borrowed gap.** clot reads `std.cli`'s private `Arg`, `Cmd` and `CmdId`/`ArgId` fields in several files. The compiler means to refuse these reads (`sealed_field_read`), and 0.0.19 doesn't enforce it yet. Only read them, never write, and don't add new kinds of read without noting them in PLAN.md.
- **Fallbacks are argv words.** Env, `.env`, config and `DefaultIf` values become `--name=value` words placed after the last subcommand word, and the raw variables are hidden from `std.cli` by clot's own `Hidden` layer: a fetched package may not wire `std.sys.Env.Overlay`, so never reach for it. Never feed values through `std.cli`'s own `env:` sampling: it ignores counts, reads a list as one value, and refuses `yes`.
- **Argv is bytes.** The line `std.cli` matches is rebuilt from `std.sys.Env.arg_bytes`; text (`Scan.words`) is for scanning only. A rewritten word must have been text already.
- **Errors go through `cli.render_error`.** Build a `cli.ParseError`. Only use `Custom` when `std.cli` would word it wrong (`InvalidValue` is worded after the option's spelling, never the env var). Every error path in `parse_traced` ends in `hide`, which redacts secret texts.
- **One answer shape.** Under `--json`, standard output is exactly one line: `{"ok":true,..}` or `{"ok":false,"error":{..}}`, usage errors included (`reply.blood`). Nothing else may write to standard output in that mode. `Failure`'s JSON fields and the `usage` and `confirmation_required` codes are a contract: add fields, never rename them.
- **Failures are values.** A Blood closure can't name the failure it raises, so the body of `clot.run` returns a `clot.Reply` that may hold a `clot.Failure`; don't try to catch a failure from the body.
- **`--json` and `--llms` are `run`'s.** `rebuild` adds them (unless `agent: false` or the type has its own), `run` answers them before parsing, and `is_added` keeps them and `--config` out of fallbacks and origins. `--json` reads the command line and `<PREFIX>_JSON` only, never a file, so the mode is known before a config file is read.
- **The example is a test.** CI builds `examples/deploy` against the commit and runs it; keep it and the README's "Built for agents" transcript in step.
- **Config mistakes fail early.** A field name, example command or env name that `problem` can check is refused before parsing; add new name-taking config to it.
- **Effects at the edges:** `clot.parse*` needs only `std.sys.Env`, `std.sys.Fs` and `std.sys.Stdio`; `clot.run` adds `Process` and `Tty`. Tests provide `std.sys.Env.Fixed`, `std.sys.MemFs` and `std.sys.SystemStdio`; host layers are provided only in a `test` or `main`.
- **Upgrading Blood:** first diff `std/cli/spec.blood` (`Arg`, `Cmd`, `ArgForm`) and `cli.Attrs` against the new tag. `rebuild` copies them field by field and Blood accepts a pattern that leaves a field out, so only the round-trip test notices a dropped one.

## Pointers

Sources and their tests live in `src/`.

- `config.blood`: `Config` and its types (`Rule`, `Example`, `Source`, `Origin`, `Verbosity`).
- `spec.blood`: rebuilding the spec, config checks, field references (`push.force`) and env names.
- `scan.blood`: the light argv walk (subcommand path, fields given and their texts, `help <COMMAND>`, prefix inference, stray words).
- `fallback.blood`: loading `.env` and TOML, resolving each field, and turning values into argv words.
- `parse.blood`: `parse*` and the rebuilt command line. `rules.blood`: rules. `errors.blood`: redaction and error rewording.
- `run.blood`: `run`, the agent flags and external subcommands. `reply.blood`: `Reply`, `Failure`, `confirm` and how each prints. `llms.blood`: `--llms`, its JSON form and the skill file.
- `help.blood`: color, examples and wrap width. `docs.blood`: man pages and markdown. `io.blood`: input and output operands.
- Releasing: once `Test & Lint` passes on `main`, run the **Release** workflow. `macOS tests` runs separately and doesn't gate a release, because macOS runners can sit in GitHub's queue until the job is cancelled; check it before releasing anything platform-specific. It tags that commit and publishes notes from `cliff.toml`, so commits must be Conventional Commits. While clot is 0.x, release a breaking change with `bump_type: minor`: the shared `cliff.toml` bumps the major version for any breaking change, so `auto` would tag 1.0.0. Keep the versions in `package.blood` and the deploy example aligned with the intended release tag before releasing; the toolchain stays pinned to the tested Blood version.
- `PLAN.md`: what's next and why.
