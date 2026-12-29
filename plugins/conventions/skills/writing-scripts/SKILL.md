---
name: writing-scripts
description: Use whenever naming, writing, or reviewing a script under scripts/ or .githooks/, in any repository without its own script skill, such as `standards:writing-scripts`.
---

# Writing Scripts

A script is run from the root directory, by a person or by a CI job, and is never imported by a suite.

## Naming a Script

A shell script is named to the pattern below, in that order, with only `<main_technology>` mandatory:

```text
<main_technology>-<main_technology_command>-<verb(s)>-<object>.sh
```

The name is at most 20 characters, counting `-` and not counting `.sh`, and states at least the technology or a verb. Drop the optional words from the right until it fits, rather than abbreviating a word:

| Name                     | Reads As                                        |
| ------------------------ | ----------------------------------------------- |
| `docker-compose-test.sh` | docker, compose, the tests                      |
| `docker-run-compile.sh`  | docker, run, compile                            |
| `git-install-hooks.sh`   | git, install, the hooks                         |
| `hadolint.sh`            | hadolint, and there is only 1 thing it can lint |

A Python script keeps `snake_case` and states a verb and its object, e.g. `resolve_test_cases.py`, because the extension already states the technology.

## Writing a Shell Script

Every shell script follows the same rules, so a reader of 1 can read them all:

| Rule                   | Means                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------ |
| Abort Outside the Root | Check for a file that only exists at the root, then exit 1, because every path is relative |
| Comment Every Function | A block above it stating Globals, Arguments and Outputs, in that order                     |
| Declare Constants      | `readonly` at the top, uppercase, for anything the script does not compute                 |
| Fail Early             | `set -o errexit` at the top, and `set -o nounset` and `set -o pipefail` when they apply    |
| Keep `main` Last       | Define `main`, call it as the final line with `"$@"`, and put no logic outside a function  |
| Prefix Every Message   | `[DONE]`, `[ERROR]`, `[INFO]` or `[WARNING]`, with `[ERROR]` on stderr                     |

A CI log is read by whoever the run failed for, so a message says what was being attempted and, when it failed, what to do about it.
