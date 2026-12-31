<div align="center">

<img src="docs/assets/clot.svg" alt="clot" width="320">

**Command lines for people and AI agents, on Blood's `std.cli`.**

[Agents](#built-for-agents) · [Install](#install) · [Use](#use) · [Fallbacks](#fallbacks) · [Help and docs](#help-and-docs) · [Development](#development)

[![CI](https://github.com/michidk/clot/actions/workflows/ci.yml/badge.svg)](https://github.com/michidk/clot/actions/workflows/ci.yml)
[![Tag](https://img.shields.io/github/v/tag/michidk/clot?label=version&color=dc1f3a)](https://github.com/michidk/clot/tags)
[![Blood](https://img.shields.io/badge/Blood-0.0.19-dc1f3a)](https://github.com/anomalyco/blood/releases/tag/v0.0.19)
[![License](https://img.shields.io/github/license/michidk/clot?color=dc1f3a)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/michidk/clot.svg)](https://bloodpkg.org/pkg/michidk/clot/)

</div>

<br>

<p align="center"><img src="docs/assets/terminal.webp" alt="A clot program in a terminal: its help page lists the --json and --llms options and the exit codes; with --json, a successful push and a failed one each print one JSON object, the failure with a code, a hint and the next command" width="800"></p>

clot turns a [Blood](https://github.com/anomalyco/blood) `@derive(cli.Command)` type into a program that people and AI agents can both use. One `clot.run` call gives every command a `--json` answer, errors with a fixed code and a hint, and `--llms`, which describes the whole program to an agent. A person at a terminal still gets plain text, colored help and shell completions.

It also adds what Blood's parser, `std.cli`, leaves out: values from env variables, `.env` and config files, rules `std.cli` can't express, examples in help, external subcommands, man pages and markdown docs. `std.cli` still does the parsing, so help, usage and errors read the same with or without clot. It targets Blood 0.0.19; Blood is pre-alpha and changes between releases.

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## Built for agents

An agent needs to find out what a program does, get data back it can parse, and know what to do when a command fails. A program written with `clot.run` does all three with no extra code per command. This is [`examples/deploy`](examples/deploy/src/main.blood):

```console
$ deploy push web-42
pushed web-42 to eu
Next:
  deploy remove web-42

$ deploy push web-42 --json
{"ok":true,"data":{"build":"web-42","zone":"eu","url":"https://eu.example.com/web-42"},"next":["deploy remove web-42"]}

$ deploy push api-1 --json; echo $?
{"ok":false,"error":{"code":"unknown_build","message":"no build named 'api-1'","hint":"builds are named web-<number>","next":["deploy push web-42"],"retryable":false,"exit":3}}
3

$ deploy push --json
{"ok":false,"error":{"code":"usage","message":"missing required arguments: <BUILD>","hint":"deploy push <BUILD>","next":["deploy push --help"],"retryable":false,"exit":2,"detail":{"kind":"missing_required","cmd":"deploy push","args":["<BUILD>"]}}}
```

- **One answer shape.** With `--json` (or `<PREFIX>_JSON=1`), standard output gets exactly one line: `{"ok":true,"data":..}` or `{"ok":false,"error":{..}}`. A refused command line uses the same shape, with `std.cli`'s structured error as `detail`.
- **Failures an agent can act on.** A `clot.Failure` has a fixed `code`, a `message`, a `hint`, the commands to run `next`, whether a retry may work, and its own exit code.
- **`--llms`.** Prints every command, option, env variable, example and exit code as compact markdown. `--llms --json` gives the same as JSON, with a JSON Schema for each command's input in the shape tool definitions use.
- **A skill file.** `clot.skill<T>(config)` returns the `--llms` text as a `SKILL.md`, ready to hand to an agent.
- **No waiting on a prompt.** `clot.confirm("Delete?")` asks a person. With no terminal it fails with `confirmation_required` and a hint to pass the confirming option.
- **Documented exit codes.** The failures listed in `Config.failures` appear in `--help` and `--llms`.

Agents write clot programs well too: the whole API is one `Config` value and one `run` call, misspelled field names are refused at startup, and `examples/deploy` is a complete program that CI builds and runs on every commit.

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## Install

clot reads `.env` and TOML files through Blood's `config` package, so first grant that package file and env access in your `package.blood` (or `workspace.blood`):

```blood
grants: [Grant { via: ["clot", "config"], caps: [.Env, .Fs] }]
```

Then add clot:

```sh
blood pkg add github:michidk/clot@v0.3.0 --caps Env,Fs,Process,Stdio,Tty
blood pkg lock
```

## Use

```blood
namespace deploy

/// Ship builds to a zone.
@derive(cli.Command)
@cli.Command(version: "1.2.0")
pub struct Cli {
    verbosity: clot.Verbosity,
    @cli.Command(short: "z", help: "Target zone", value_name: "NAME")
    zone: Option<str>,
    @cli.Command(help: "Every zone")
    all: bool,
    @cli.Command(help: "API token")
    token: Option<str>,
    cmd: Cmd,
}

@derive(cli.Command)
pub enum Cmd {
    /// Push a build
    Push { @cli.Command(help: "Overwrite what's there") force: bool },
    /// Show status
    Status,
}

/// What `push` answers: the `data` of the `--json` reply.
@derive(std.Json)
pub struct Pushed { zone: str, forced: bool }

/// The work: an ordinary function that fails with a `clot.Failure`.
priv fn act(cli: Cli) -> clot.Reply fails { clot.Failure } {
    match cli.cmd {
        .Push { force } => clot.ok(Pushed { zone: cli.zone.clone() ?? "all", forced: force }).next(["deploy status"]),
        .Status => fail clot.Failure {
            code: "not_logged_in", message: "no session", hint: "run `deploy login`", exit: 3,
        },
    }
}

pub fn main() -> u8 {
    let config: clot.Config = clot.Config {
        env_prefix: .Some("DEPLOY"),
        dotenv: .Some(".env"),
        config_file: .Some("deploy.toml"),
        secrets: ["token"],
        rules: [clot.Rule.RequiredUnless { field: "zone", unless: ["all"] }],
        examples: [clot.Example { cmd: "push", line: "deploy push --force -z eu" }],
        failures: [clot.Failure { code: "not_logged_in", message: "No session", exit: 3 }],
        external_subcommands: true,
    }
    provide { std.sys.Host } {
        clot.run<Cli>(config) { cli => try { act(cli)? } catch { f => f.reply() } }
    }
}
```

The body of `clot.run` answers with a `clot.Reply`: `clot.ok(value)` for data, `clot.done()` for none, or a failure's `.reply()`. `.text("..")` sets what a person reads instead of the pretty-printed data, and `.next([..])` suggests commands. A Blood closure can't name the failure it raises, so the work lives in a function and the body turns its failure into a reply.

```sh
DEPLOY_ZONE=us deploy status          # env
deploy push                           # zone and push.force from deploy.toml
deploy --config prod.toml push        # another config file
deploy help push                      # deploy push --help, plus Examples:
deploy sync                           # runs deploy-sync from PATH
deploy push --json                    # one JSON line for an agent
deploy --llms                         # the whole program, described for an agent
```

Every `clot.Config` field is optional. Fields are named `zone` on the root and `push.force` in a subcommand; a name that matches no field is refused when the program starts.

## Fallbacks

Each field takes the first of: the command line, its env variable, the `.env` file, the config file, a `Rule.DefaultIf`, and its own default.

- **Env:** `env_prefix` names every option and flag `<PREFIX>_<FIELD>` (`DEPLOY_PUSH_FORCE` in a subcommand); `no_env` opts fields out, and an explicit `@cli.Command(env: ..)` keeps its name. Flags read `true/false/yes/no/on/off/1/0`, counts read a number (`DEPLOY_VERBOSE=2`), lists split on commas. Two fields mapping to one name are refused.
- **Files:** `dotenv` and `config_file` (TOML: field names, subcommands as tables). The config file is `--config <FILE>`, then `<PREFIX>_CONFIG`, then `config_file`. A missing default file is skipped; a missing named file or a broken one stops the run.
- **Errors name the source:** `invalid value 'maybe' for 'DEPLOY_ALL (environment)'`. Values of `secrets` fields are replaced by `<redacted>` in every error.
- **Provenance:** `clot.parse_traced<T>` also returns a `clot.Origin` per field (`Cli`, `Env`, `DotEnv`, `Config`, `Default`).

```toml
zone = "eu"
tags = ["a", "b"]

[push]
force = true
```

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## Rules

`Rule.RequiredUnless { field, unless }`, `Rule.RequiredIf { field, other, equals }` and `Rule.DefaultIf { field, other, equals, value }` cover what `std.cli`'s `require`/`conflicts` can't. A broken rule fails with `std.cli`'s own missing-argument error.

## Help and docs

- A `help [COMMAND]...` subcommand on every command with subcommands (`help_command`, on by default).
- `examples` per command, in help, man pages and markdown.
- clap-style color (`color`; `Auto` follows `NO_COLOR`, `CLICOLOR_FORCE`, `TERM=dumb` and the terminal).
- Wrapping at `width`, else `$COLUMNS`, else the terminal width.
- Help on an empty line (`help_if_empty`) and unique subcommand prefixes (`infer_subcommands`).
- `clot.man_pages<T>` gives one roff page per command, `clot.markdown<T>` a reference for the whole tree.
- `clot.spec<T>(config).spec` is the `cli.Spec` clot parses with, for `cli.complete` and friends.

## Completions

`std.cli`'s `--completions bash|zsh|fish` prints a static script. `clot.complete_env<T>` adds dynamic completion, like clap's `CompleteEnv`: the program answers each TAB itself from the spec it parses with, for bash, zsh, fish, elvish, PowerShell and Nushell. `clot.run` calls it for you; with `clot.parse`, put `if clot.complete_env<Cli>(config) is .Some(code) { return code }` first in `main`. Load the script for your shell:

```sh
source <(COMPLETE=bash deploy)                       # ~/.bashrc
source <(COMPLETE=zsh deploy)                        # ~/.zshrc, after compinit
COMPLETE=fish deploy | source                        # ~/.config/fish/config.fish
eval (E:COMPLETE=elvish deploy | slurp)              # ~/.config/elvish/rc.elv
$env:COMPLETE = "powershell"; deploy | Out-String | Invoke-Expression; Remove-Item Env:\COMPLETE  # $PROFILE
```

For Nushell, save `COMPLETE=nu deploy` to a file and `source` it from `config.nu`; it chains to any external completer already set. Values come from each field's `complete:` hint or its type's choices; files and directories are left to the shell.

## Programs

- `clot.run<T>(config) { t => .. }`: the whole program. The body returns a `clot.Reply`; `run` prints it for a person or as JSON and picks the exit code. With `external_subcommands`, a top-level word that names no subcommand runs `<name>-<word>` from `PATH` with the rest of the line.
- `clot.parse<T>`, `clot.parse_from<T>(config, args)` for tests, and `clot.parse_traced<T>`, when you want only the parsed value. They accept `--json` and `--llms` but don't act on them, so set `agent: false` there.
- `clot.read_input(op)` / `clot.write_output(op, bytes)`: the file a `cli.RawOperand` names, or stdin/stdout for `-`.
- `clot.Verbosity`: `-v`/`-q` counts to flatten into any command; `level()` is their difference.

### External subcommand trust

`external_subcommands` is off by default. Enabling it intentionally grants process execution: clot finds
`<name>-<word>` on `PATH` and runs it with the remaining arguments as separate OS byte strings, without a shell.
The subcommand word must contain only ASCII letters, digits, `-` or `_`, and cannot start with `-`; path traversal,
whitespace and shell metacharacters are refused before lookup. The program name comes from the application's
trusted configuration or executable name, not a config-file value.

Plugins inherit the invoking user's access and environment. Blood's capability grants do not sandbox a child.
Only enable this for applications that intentionally support trusted local plugins, keep `PATH` under your
control, and validate plugin-specific inputs in the plugin. Never use an untrusted request to choose which
plugin to run; leave this option disabled for such inputs. `clot.parse*` never starts a plugin.

Tests swap the environment and filesystem as services:

```blood
test "env fills the zone" {
    provide { std.sys.MemFs, std.sys.SystemStdio, std.sys.Env.Fixed(std.sys.EnvMap.from([("DEPLOY_ZONE", "eu")])?) } {
        let cli: Cli = clot.parse_from<Cli>(clot.Config { env_prefix: .Some("DEPLOY") }, ["status"])?
        assert cli.zone == .Some("eu")
    }
}
```

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## How it works

clot rebuilds the derived spec through `std.cli`'s public builders, adding env names, `--config`, `--json`, `--llms` and `help` subcommands. It walks the command line once to find the chosen subcommands and the fields already given. Values from env, files and `DefaultIf` become ordinary `--name=value` words placed after the last subcommand word, so `std.cli` checks their types, refinements and conflicts as if typed. The line keeps every original word's bytes. The raw variables are hidden from `std.cli` by a small `std.sys.Env` layer, so they're never read twice.

## Files

All sources are in `src/`:

- `config.blood`: `Config` and its types (`Rule`, `Example`, `Source`, `Origin`, `Verbosity`)
- `spec.blood`: the rebuilt spec, config checks, field references and env names
- `scan.blood`: the light command-line walk
- `fallback.blood`: `.env` and TOML loading, and fallback values as argv words
- `parse.blood`: `parse*` and the rewritten command line
- `run.blood`: `run` and external subcommands
- `reply.blood`: `Reply`, `Failure`, `confirm` and how each is printed
- `llms.blood`: `--llms` and the skill file
- `rules.blood`, `errors.blood`: rules, and errors that name their source
- `complete.blood`: `COMPLETE=` answers and the six registration scripts
- `help.blood`, `docs.blood`, `io.blood`: help extras, man pages and markdown, input and output

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## Development

Each source has a `*_tests.blood` beside it; `fixture_tests.blood` holds the shared `deploy` fixture. Native tests need Clang 16+.

```sh
blood test
blood check && blood lint
```

`AGENTS.md` lists the design rules a change has to keep, and `PLAN.md` the roadmap.

## License

[MIT](LICENSE)
