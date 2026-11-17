# Testing jiggit

Goal: prove the release, changelog, Jira-enrichment, and environment commands
work, and that colored output follows the terminal rules.

## 1. Automated checks (run before every commit)

```bash
cd ~/src/jiggit
bin/lint        # shell syntax + shellcheck over 57 files; expect "lint passed"
bin/test        # every bin/**/*.test.sh file; expect a PASS line per test
echo "exit=$?"  # must be 0
```

Run one suite or see each test:

```bash
bin/test bin/lib/config_command.test.sh     # one file
bin/test --verbose                          # per-test RUN lines
bin/lint bin/git_diff_expr                  # lint one path
```

A failing suite prints a rerun command for that file. Use it.

## 2. What is covered

| Area | Test file |
| --- | --- |
| Main CLI, help, unknown workflow → exit 2 | `bin/jiggit.test.sh` |
| `git_diff_expr` version/diff logic and debug output | `bin/git_diff_expr.test.sh` |
| Changelog generation | `bin/changelog.test.sh` |
| Release flow | `bin/release.test.sh` |
| Setup and install | `bin/setup.test.sh`, `bin/install.test.sh` |
| Shared output helpers | `bin/lib/common_output.test.sh` |
| Config, doctor, overview, env-diff, env-versions, next-release | `bin/lib/*_command.test.sh` |

## 3. Color and stream checks (manual)

```bash
bin/jiggit help                         # colored in a terminal
bin/jiggit help | cat -v                # no ^[ escape sequences
NO_COLOR= bin/jiggit help | cat -v      # empty NO_COLOR disables color
TERM=dumb bin/jiggit help               # no escape codes
JIGGIT_COLOR_OUTPUT=always bin/jiggit help | cat -v
```

Expected:
- Color only on an interactive terminal.
- `JIGGIT_COLOR_OUTPUT=always` must NOT override `NO_COLOR` or redirected
  output. The last line should show no escape sequences.
- `bin/git_diff_expr --verbose` on a pipe prints plain text.

## 4. Read-only acceptance on a real repository

Use a repository you do not mind reading. These commands must not change
anything:

```bash
bin/jiggit --help
bin/jiggit version
bin/jiggit config --verbose
bin/jiggit doctor --verbose
bin/jiggit env-versions
```

Expected: exit 0 for the commands that are configured, clear messages for the
ones that are not. `doctor` must not print credentials.

Do NOT run `assign-fix-version --apply` or `jira-create` without `--dry-run`
on a real project. Preview first, then apply only on explicit instruction.

## 5. Jira-dependent checks (optional)

`bin/jiggit doctor jira` checks the Jira connection. It needs credentials. If
they are absent, expect a clear "not configured" message, not a crash.

## Troubleshooting

- `shellcheck unavailable`: install shellcheck, or accept the skip warning.
- A test fails only in a sandbox: re-run it outside the restriction, and say
  so in the report.
