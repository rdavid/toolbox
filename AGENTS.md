# Guidelines

`toolbox` is a collection of Unix shell utilities for backups, media,
networking, and everyday tasks.
Read the shared rules at
https://raw.githubusercontent.com/rdavid/prompt/master/README.txt
before starting any task, unless they are already loaded.

## Structure

`app/` holds the utilities, one POSIX `#!/bin/sh` script per tool, for
example `bak`, `ival`, `myip`, and `sift`.
`cfg/` holds the configuration files these utilities read.
`README.adoc` is the user-facing documentation.
CI and lint configuration lives in `.github/workflows/` and
`.github/styles/`.
Treat `.redo/` as build metadata and never edit it by hand.

## Build

This project uses `redo` (or `goredo`) as its task runner, which runs the
`*.do` files directly.
The project has no test suite, so `redo lint` is the verification step.

- `redo all`: run the default target, which runs `lint`.
- `redo lint`: run every linter that `lint.do` lists and skip the missing
  ones.
- `redo clean`: remove generated files.

## Style

Every script builds on the external Shellbase framework.
Install it with `brew install rdavid/tap/shellbase`, which puts `base.sh` on
`PATH`.
After its header each script declares
`readonly BASE_APP_VERSION=0.9.YYYYMMDD` and runs `. base.sh`.
The framework provides shared helpers such as `cmd_exists`, `cmd_run`,
`map_get`/`map_put`, logging, and argument handling.
Run external commands through `cmd_run`, which logs each command and its
failures.
Call a command directly only where `cmd_run` cannot fit, such as in pipes
and command substitutions.
