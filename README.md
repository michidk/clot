<div align="center">

<img src="docs/assets/clot.svg" alt="clot" width="320">

**Env variables, config files, rules and richer help for Blood's `std.cli`.**

[Install](#install) · [Use](#use) · [Fallbacks](#fallbacks) · [Help and docs](#help-and-docs) · [Development](#development)

[![CI](https://github.com/michidk/clot/actions/workflows/ci.yml/badge.svg)](https://github.com/michidk/clot/actions/workflows/ci.yml)
[![Tag](https://img.shields.io/github/v/tag/michidk/clot?label=version&color=dc1f3a)](https://github.com/michidk/clot/tags)
[![Blood](https://img.shields.io/badge/Blood-0.0.19-dc1f3a)](https://github.com/anomalyco/blood/releases/tag/v0.0.19)
[![License](https://img.shields.io/github/license/michidk/clot?color=dc1f3a)](LICENSE)

</div>

<br>

<p align="center"><img src="docs/assets/terminal.webp" alt="Help for a clot program: every option lists its env variable, a --config option and an Examples section; an invalid DEPLOY_ALL value names the variable in the error" width="800"></p>

clot adds what [Blood](https://github.com/anomalyco/blood)'s command-line parser, `std.cli`, leaves out: values from env variables, `.env` and config files, rules `std.cli` can't express, a richer help page, external subcommands, completions for six shells, man pages and markdown docs. If you know Rust's clap and its companion crates, most of it will feel familiar. Your `@derive(cli.Command)` types stay as they are, and `std.cli` still does the parsing, so help, usage, errors and completions look the same with or without clot. It targets Blood 0.0.19; Blood is pre-alpha and changes between releases.

<p align="center"><img src="docs/assets/divider.svg" alt="" width="800"></p>

## Install

clot reads `.env` and TOML files through Blood's `config` package, so first grant that package file and env access in your `package.blood` (or `workspace.blood`):

```blood
grants: [Grant { via: ["clot", "config"], caps: [.Env, .Fs] }]
```

Then add clot:

```sh
blood pkg add github:michidk/clot@v0.2.0 --caps Env,Fs,Process,Stdio,Tty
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

pub fn main() -> u8 {
    let config: clot.Config = clot.Config {
        env_prefix: .Some("DEPLOY"),
        dotenv: .Some(".env"),
        config: .Some("deploy.toml"),
        secrets: ["token"],
        rules: [clot.Rule.RequiredUnless { field: "zone", unless: ["all"] }],
        examples: [clot.Example { cmd: "push", line: "deploy push --force -z eu" }],
        external_subcommands: true,
    }
    provide { std.sys.Host } {
        clot.run<Cli>(config) { cli => 0 }
    }
}
```

```sh
DEPLOY_ZONE=us deploy status          # env
deploy push                           # zone and push.force from deploy.toml
deploy --config prod.toml push        # another config file
deploy help push                      # deploy push --help, plus Examples:
deploy sync                           # runs deploy-sync from PATH
```

Every `clot.Config` field is optional. Fields are named `zone` on the root and `push.force` in a subcommand; a name that matches no field is refused when the program starts.

## Fallbacks

Each field takes the first of: the command line, its env variable, the `.env` file, the config file, a `Rule.DefaultIf`, and its own default.

- **Env:** `env_prefix` names every option and flag `<PREFIX>_<FIELD>` (`DEPLOY_PUSH_FORCE` in a subcommand); `no_env` opts fields out, and an explicit `@cli.Command(env: ..)` keeps its name. Flags read `true/false/yes/no/on/off/1/0`, counts read a number (`DEPLOY_VERBOSE=2`), lists split on commas. Two fields mapping to one name are refused.
- **Files:** `dotenv` and `config` (TOML: field names, subcommands as tables). The config file is `--config <FILE>`, then `<PREFIX>_CONFIG`, then `config`. A missing default file is skipped; a missing named file or a broken one stops the run.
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

`std.cli`'s `--completions bash|zsh|fish` prints a static script. `clot.complete_env<T>` adds dynamic completion, like clap's `CompleteEnv`: the program answers each TAB itself from the spec it parses with, for bash, zsh, fish, elvish, PowerShell and Nushell. Call it first in `main`:

```blood
if clot.complete_env<Cli>(config) is .Some(code) { return code }
```

Then load the script for your shell:

```sh
source <(COMPLETE=bash deploy)                       # ~/.bashrc
source <(COMPLETE=zsh deploy)                        # ~/.zshrc, after compinit
COMPLETE=fish deploy | source                        # ~/.config/fish/config.fish
eval (E:COMPLETE=elvish deploy | slurp)              # ~/.config/elvish/rc.elv
$env:COMPLETE = "powershell"; deploy | Out-String | Invoke-Expression; Remove-Item Env:\COMPLETE  # $PROFILE
```

For Nushell, save `COMPLETE=nu deploy` to a file and `source` it from `config.nu`; it chains to any external completer already set. Values come from each field's `complete:` hint or its type's choices; files and directories are left to the shell.

## Programs

- `clot.run<T>(config) { t => .. }`: the whole program, like `cli.run<T>`. With `external_subcommands`, a top-level word that names no subcommand runs `<name>-<word>` from `PATH` with the rest of the line.
- `clot.parse<T>`, `clot.parse_from<T>(config, args)` for tests, and `clot.parse_traced<T>`.
- `clot.read_input(op)` / `clot.write_output(op, bytes)`: the file a `cli.RawOperand` names, or stdin/stdout for `-`.
- `clot.Verbosity`: `-v`/`-q` counts to flatten into any command; `level()` is their difference.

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

clot rebuilds the derived spec through `std.cli`'s public builders, adding env names, `--config` and `help` subcommands. It walks the command line once to find the chosen subcommands and the fields already given. Values from env, files and `DefaultIf` become ordinary `--name=value` words placed after the last subcommand word, so `std.cli` checks their types, refinements and conflicts as if typed. The line keeps every original word's bytes. The raw variables are hidden from `std.cli` by a small `std.sys.Env` layer, so they're never read twice.

## Files

All sources are in `src/`:

- `config.blood`: the public types (`Config`, `Rule`, `Example`, `Source`, `Origin`, `Verbosity`)
- `spec.blood`: the rebuilt spec, config checks, field references and env names
- `scan.blood`: the light command-line walk
- `fallback.blood`: `.env` and TOML loading, and fallback values as argv words
- `parse.blood`: `run`, `parse*`, external subcommands, rules and error rewording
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
