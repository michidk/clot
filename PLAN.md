# clot: plan

clot builds command lines that people and AI agents can both use, on Blood's `std.cli`. Target: [anomalyco/blood](https://github.com/anomalyco/blood) `v0.0.19`.
`std.cli` stays the parser; clot adds what it lacks, modelled on Rust's clap and its companion crates and on agent-first CLI libraries such as incur.

## Where it stands (2026-12-23)

Roadmap A, B, C.3, E and most of D are done. 36 native tests pass, and `blood check` and `blood lint` (lexicon on) are clean. A demo
binary built with `clot.run` was exercised end to end, including a real `deploy-hello` plugin on `PATH`.

- **Names:** `clot.Config` and `clot.Spec`; unset settings are `Option`, not `""`/`0`.
- **Fallbacks:** env (prefix, `yes/no/on/off`, counts, comma lists), `.env`, TOML via `--config <FILE>` >
  `<PREFIX>_CONFIG` > `Config.config_file`, then `Rule.DefaultIf`, then the default.
- **Checks:** field names in `secrets`/`no_env`/`rules`, example commands and env-name collisions are refused at start.
- **Safety:** secret texts are redacted in every error; the matched line keeps each word's original bytes.
- **Programs:** external subcommands (`<name>-<word>` from `PATH`), `read_input`/`write_output` for `-` or a file.
- **Help and docs:** `help` subcommand, color, examples, width, help when empty, prefixes, man pages, markdown, `clot.Verbosity`.

## What the code-level analysis changed

1. **clot works through a hole the compiler means to close.** `compiler/check/cap_sandbox_tests.blood`
   asserts that an app reading a std type's `priv` field is refused (`sealed_field_read`). 0.0.19
   doesn't enforce it against the precompiled std-store, which is the only reason clot can
   read `cli.Arg`/`cli.Cmd`. When that's enforced, clot stops compiling. This is the top risk, not a footnote.
2. **The next release changes the shape clot copies.** Blood's `main` adds `count` to the private
   `ArgForm.Flag`. `rebuild` would drop it and turn every `-vvv` count into a bool flag.
3. **A clot deriver can't read `@cli.Command`.** A deriver sees only the attributes for its own trait,
   so `@derive(clot.Extras)` would need the user to repeat names, spellings and help.

So the parts that matter long term are an **upstream public read API** for `cli.Spec`, and a mode that
needs only `std.cli`'s public surface.

## How Blood packages are built, and where clot differs

From `pkg/*`, `docs/blood-style.md`, `docs/lexicon.md`, the root `AGENTS.md` and the package-local
guides (`pkg/terminal`, `pkg/ui`):

| Convention | Blood packages | clot before | Status |
|---|---|---|---|
| Manifest | `/// \`name\`: one line` doc above `Package`; `src: "."`; explicit `caps`, `test_caps` | no doc, no `caps` | done (no `test_caps`: tests need none beyond `caps`; `src:` left at its `src` default) |
| Layout | flat, one concept per file, ~15 files; facade `foo.blood` beside `foo/`; `internal/` only for generated-code helpers | flat, 7 files | `src/` (the manifest default), 9 sources, tests beside them |
| Tests | `*_tests.blood` beside each source; titles are sentences | one `clot_tests.blood` | done: `*_tests.blood` per source, `fixture_tests.blood` shared |
| Names | Lexicon: `Options` is a per-call `Copy` record, `Config` is long-lived settings; no stutter; `Owner.Companion` | `clot.App`, `clot.Built` | done |
| No sentinels | `Option<T>`, never `""`/`0` | `name`, `env_prefix`, `dotenv`, `config`, `width`, `RequiredIf.equals` use `""`/`0` | done (`Example.cmd`/`about` stay text: `""` is the root path / no text) |
| CLI paths | keep `std.os.args_bytes()`; test a non-UTF-8 name beside one containing U+FFFD | rewritten argv is text | done; test with a non-UTF-8 operand beside one containing U+FFFD |
| Workarounds | file a GitHub `pain` issue first; temporary glue carries `compat: expires: YYYY-MM-DD (#N)` | `shortcut:` comments | waiting on C.1 |
| README | title, one paragraph, topic sections, `Files`, `Tests` | usage-first | done |
| Agent guide | package-local `AGENTS.md`: title line, *The first check*, *Landing and traps*, *Pointers*; ≤ 8 KiB, no `file:line` | added | updated |
| Lint | `blood lint` clean; naming lint via `blood-lint.json {"lexicon": true}` | clean, lexicon off | on, clean |

## Roadmap

**A. Correctness: done.** Each has a test:
1. A count that survives `rebuild`: Blood accepts a pattern that leaves a field out, so the guard is
   the round-trip test (C.3); on the next release it fails if `Flag { count }` is dropped.
2. Unknown names in `rules`, `secrets`, `no_env` and `examples` are refused.
3. Raw argv bytes survive injection.
4. Two fields mapping to one env name are refused (only when clot made one of the names).
5. Secrets are redacted in every error message, and in `InvalidValue`'s structured payload.
6. Tests for a program's own `help` subcommand, `--`, a default subcommand (the scan now enters it, so
   its options get fallbacks too), false negatable/toggle flags, and `clot.run`.

**B. Blood's package conventions: done** (table above).

**C. Survive the private-field seal**

1. File upstream `pain` issues (not filed yet). Then switch the `shortcut:` markers to
   `compat: expires: … (#N)`.
   - public read accessors on `cli.Spec`/`cli.Arg`/`cli.Cmd`/`cli.ArgId` (help, form, kind, default, env, value name, ids);
   - env for counts, lists and `yes/on` flags, plus a prefix option, in `std.cli` itself;
   - `render_error` ignoring `flag` text for options;
   - `ColorMode.is_enabled` needing `std.os.Libc`.
2. A public-surface mode: **not built.** The seal is a compile-time refusal, so a runtime mode in the
   same package can't avoid it: once reads are sealed, every read must be gone, not just switched off.
   Reads now span `spec`, `scan`, `parse`, `fallback` and `docs` (`Arg`, `Cmd`, `ArgId.id`, `CmdId.id`).
   The port, if the seal lands before (1): spellings and help from `cli.complete(spec, Fish)` plus
   `find_option`/`find_arg`/`field`, env names injected without a rebuild, and command ids from the
   builders' return values. It's a rewrite of `spec.blood` and the readers, so wait for the issue's answer.
   (Checking with `BLOOD_STD_STORE=0` doesn't work: that drops std entirely.)
3. Pin each release: **done**, "a rebuilt spec parses and documents like the original" covers every
   builder knob (help at three levels, usage, bash/zsh/fish, and matches on seven lines).

**D. Remaining features**

Done: `--config`, `Rule.DefaultIf`, external subcommands (via `std.sys.run_raw_inherit`, so no FFI;
the word must be letters, digits, `-` or `_`), `clot.read_input`/`clot.write_output`.
Dynamic completion: `clot.complete_env<T>` answers `COMPLETE=<shell>` for bash, zsh, fish, elvish, PowerShell
and Nushell (registration scripts call the program back), so no static scripts for the last three.

**E. Publish: done.** [michidk/clot](https://github.com/michidk/clot), tag `v0.1.0`, install line in the README, CI on Blood 0.0.19, releases through the shared `common/release` workflow (no registry exists: a Git tag is the release).

**F. Agent-ready programs: done (v0.3.0).**

What agent-first CLI libraries and guides agree on, and what clot took from them:

| Idea | Status |
|---|---|
| `--json` with one answer shape for success, failure and usage errors | done: `clot.Reply`, `clot.Failure`, `reply.blood` |
| Failures with a fixed code, hint, next commands, retry flag and exit code | done; `Config.failures` documents them in help and `--llms` |
| A description of the whole program for an agent | done: `--llms` (markdown), `--llms --json` (JSON Schema per command), `clot.skill` |
| Never wait on a prompt nobody can answer | done: `clot.confirm` fails with `confirmation_required` |
| A compiled example to copy | done: `examples/deploy`, built and run by CI |

Open, if a program needs them:

- a JSON Schema for a command's output (`--llms --json` describes inputs only; Blood has no schema derive);
- streaming answers as JSON lines;
- picking fields out of an answer (`--fields`) and cutting long answers into pages.

## Not doing

An MCP server mode: the command line is the interface, and `--llms` plus the skill file cover discovery.
JSON whenever output is piped: it would surprise `| grep`; `--json` or `<PREFIX>_JSON=1` is explicit.
TOON or other compact formats: every agent reads JSON.


A second parser or builder API, validators (refined types do it), did-you-mean, bash/zsh/fish scripts,
interactive prompts, whole-argv env variables (`PROG_OPTS`).

## Risks

- The private-field seal (C) can break clot on any release; C.1 is the way out, and C.2 says what a port takes.
- Blood is pre-alpha with no back-compat. Pin `toolchain` in the consuming workspace, not in clot.
- Argv injection relies on parent options being accepted after a subcommand (checked on 0.0.19).
