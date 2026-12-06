# kanzo-pi-loop

A one-file loop harness that feeds your local
[Kanzo](https://github.com/emanuele-em/kanzo) board to the
[pi coding agent](https://pi.dev), one card at a time.

```
todo  --> (harness claims) -->  doing  --> (pi finishes) -->  review
```

The harness controls the board; `pi` never moves tasks. Everything is done
over Kanzo's HTTP MCP endpoint (`http://127.0.0.1:4242/mcp`) plus
`kanzo export -f json` for reading task text and comments.


## Setup

The harness is a single bash script. Just make it executable
after cloning this repository:

```sh
git clone https://github.com/RailKill/kanzo-pi-loop.git && cd kanzo-pi-loop
chmod +x kanzo-pi-loop
```
Ensure your environment can run: `jq`, `curl`, `kanzo`, and `pi`.

Check if it works:

```sh
kanzo-pi-loop version
kanzo-pi-loop dry-run               # next task + exact prompt, changes nothing
```


## Usage

```sh
kanzo-pi-loop                       # loop forever over the todo column
kanzo-pi-loop status                # service state, log tail, board summary
kanzo-pi-loop --detached            # run in the background, shell returns
kanzo-pi-loop --once                # claim and run one task, then exit
kanzo-pi-loop --project api         # restrict to one project
kanzo-pi-loop --filter "auth bug"   # only tasks matching these words
kanzo-pi-loop --idle-timeout 60     # exit if no tasks for 60 seconds
kanzo-pi-loop --on-success done     # finished tasks go straight to done,
                                    # not to review
```

`run` is the default command. The full flag reference is below, and
`kanzo-pi-loop help` prints the same list. Most flags have a matching
environment variable.


### Polling

When the todo column is empty, the loop doesn't exit, it sleeps
`--poll-secs` seconds (default 20) and checks the board again, indefinitely.
`--idle-timeout N` limits that. The loop exits after N
idle seconds (`0` = wait forever), which is handy for cron-style usage.
Exit code 3 means there was nothing to do.


### Working Directories

The harness picks a working directory per project, in this order:

1. **`--workdir-for slug=dir`** takes one `slug=dir` pair and is
   repeatable, so one project per flag:

   ```sh
   kanzo-pi-loop --workdir-for my-project=~/dir1 \
                 --workdir-for another-project=~/dir2
   ```

2. **The Kanzo project's repo link**, when it names a local directory
   (`/...`, `~/...`, `./...`, `../...`). Plain GitHub links like
   `https://github.com/me/api`, `git@github.com:me/api.git` and `me/api`
   are recognized as URLs and skipped.

3. **`--workdir DIR`** (or `$KANZO_WORKDIR`), when you set one explicitly,
   every project then runs in that same directory.

4. **Nothing set?** The harness creates one subdirectory per project slug
   under the working directory (`<workdir>/<slug>`, cwd by default) so work
   from different projects never mixes, and runs each project there.


### Notifications

Set `TELEGRAM_BOT_TOKEN` (from @BotFather) and `TELEGRAM_CHAT_ID` in the
environment and the loop sends a Telegram message via the Bot API when a
task is picked up, when a task finishes, when a task fails, and when the
loop ends. Setting only one of the two prints a warning and leaves
notifications off. Add this to the end of `~/.bashrc`:

```sh
export TELEGRAM_BOT_TOKEN="..."     # secret from @BotFather
export TELEGRAM_CHAT_ID="..."       # get chat ID from @userinfobot
```

Remember to run `source ~/.bashrc` so the exported variables take effect.

The token is never baked into the systemd unit by `install-service`; for
the service, add it with a drop-in instead:

```sh
systemctl --user edit kanzo-pi-loop
# [Service]
# Environment=TELEGRAM_BOT_TOKEN=...
# Environment=TELEGRAM_CHAT_ID=...
```


## What Lands on the Board

* On claim: the task moves to **doing** and gets a short "claimed, started a
  pi run in DIR" comment (skip with `--no-start-comment`).
* On success: **review** (or **done** with `--on-success done`), with `pi`'s
  final reply posted verbatim as the handoff comment, plus a pointer to the
  full log.
* On failure (or the `--on-failure todo` retry budget running out): the task
  goes to **review** with `escalated: true` and the tail of the output, so a
  broken task cannot be re-claimed forever. Kanzo offers escalated tasks to
  `next_task` again.
* On a pickup problem (the working directory does not exist, say): the task
  stays in **todo** but is marked **human**, so `next_task` skips it and it
  never lands in review. Fix the problem, then `recover --yes` clears the
  mark and hands it back to the agents.
* On SIGINT/SIGTERM: the running `pi` is stopped and the task is returned
  with an "interrupted" note.
* Comments are capped at 12 KiB (the board allows 16 KiB) with a truncation
  marker.

Per-task transcripts: `~/.local/state/kanzo-pi-loop/tasks/<project>_<n>.log`.
Harness events: `~/.local/state/kanzo-pi-loop/harness.log`.


## Arguments Reference List

Everything `kanzo-pi-loop` accepts, grouped the way `help` prints it. Most
flags also have a matching environment variable (see the next section).

### Commands

| command             | what it does                                      |
|---------------------|---------------------------------------------------|
| `run`               | loop over the todo column (default)               |
| `dry-run`           | show the next task and prompt; change nothing     |
| `recover`           | list harness' failed tasks; `--yes` returns them  |
| `install-service`   | write and enable the systemd user service         |
| `uninstall-service` | stop and remove the user service                  |
| `status`            | service state, log tail, and a board summary      |
| `help`, `version`   | print the usage text, or the version              |

### Board Options

| flag                 | what it does                                    |
|----------------------|-------------------------------------------------|
| `--project SLUG`     | work on one Kanzo project only (default: all)   |
| `--filter TEXT`      | extra board filter, e.g. `tag:bug`              |
| `--workdir DIR`      | one working directory for every project         |
| `--workdir-for S=D`  | workdir for one project; repeatable             |
| `--no-start-comment` | skip the "claimed, started" comment on the task |

### pi Options

| flag                     | what it does                                     |
|--------------------------|--------------------------------------------------|
| `--pi PATH`              | the pi executable to run (default: `pi`)         |
| `--model PATTERN`        | passed to `pi --model`                           |
| `--pi-arg ARG`           | extra pi argument; repeatable                    |
| `--system-prompt TEXT`   | added to pi's system prompt; repeatable          |
| `--system-prompt-file P` | same, but the text comes from a file             |
| `--trust-project`        | pass pi `--approve` so project-local `.pi` loads |

### Loop Options

| flag                | what it does                                         |
|---------------------|------------------------------------------------------|
| `--detached`        | run in the background (`setsid`/`nohup`) and exit    |
| `--once`            | claim and run a single task, then exit               |
| `--wait`            | keep polling when the todo column is empty (default) |
| `--no-wait`         | exit as soon as the todo column is empty             |
| `--poll-secs N`     | seconds between polls (default: 20)                  |
| `--idle-timeout N`  | exit after N idle seconds; 0 = forever (default: 0)  |
| `--max-tasks N`     | stop after N tasks; 0 = unlimited (default: 0)       |
| `--timeout SECS`    | kill pi after SECS (default: 3600)                   |
| `--on-failure MODE` | where failed tasks go: `review`, `todo` or `doing`   |
| `--on-success MODE` | where finished tasks go: `review` or `done`          |
| `--max-retries N`   | attempts before a todo-retry parks in review         |

### Recover Options

| flag          | what it does                                          |
|---------------|-------------------------------------------------------|
| `--yes`, `-y` | with `recover`, move failed tasks back into `todo`    |

### Service Options

| flag                  | what it does                    |
|-----------------------|---------------------------------|
| `--service-name NAME` | systemd unit name (default: `kanzo-pi-loop`) |

### General Options

| flag               | what it does                                        |
|--------------------|-----------------------------------------------------|
| `--kanzo-url URL`  | board URL (default: `http://127.0.0.1:4242`)        |
| `--kanzo-home DIR` | data folder for `kanzo export` (default: `~/kanzo`) |
| `--log-dir DIR`    | logs and state dir (default: `~/.local/state/...`)  |
| `--quiet`, `-q`    | only warnings and errors on the harness's stdout    |
| `--verbose`, `-v`  | also show pi's output on the harness's stdout       |
| `-h`, `--help`     | print the usage text                                |
| `-V`, `--version`  | print the version                                   |


## Environment Variables

Settings that have a flag usually work as an environment variable too, which
is the easy way to configure the systemd service or a cron job. Flags win
over environment variables. Environment variables wins over built-in defaults.

| variable             | what it does                                         |
|----------------------|------------------------------------------------------|
| `KANZO_URL`          | board address (`--kanzo-url`; default: port 4242)    |
| `KANZO_HOME`         | data folder for `kanzo export`; default `~/kanzo`    |
| `KANZO_PROJECT`      | default project; `--project` (default: all projects) |
| `KANZO_WORKDIR`      | `--workdir`; disables the auto per-project subdirs   |
| `PI_BIN`             | which pi to run; `--pi` (default: `pi`)              |
| `PI_MODEL`           | `--model`; *not* pinned into the unit, see below     |
| `PI_TIMEOUT`         | kill pi after N secs; `--timeout` (default: 3600)    |
| `POLL_SECS`          | seconds between polls; `--poll-secs` (default: 20)   |
| `IDLE_TIMEOUT`       | idle exit; `--idle-timeout` (default: 0, forever)    |
| `MAX_TASKS`          | stop after N tasks; `--max-tasks` (0 = unlimited)    |
| `ON_FAILURE`         | failure column; `--on-failure` (default: `review`)   |
| `ON_SUCCESS`         | success column; `--on-success` (default: `review`)   |
| `MAX_RETRIES`        | retry budget; `--max-retries` (default: 2)           |
| `HTTP_TIMEOUT`       | seconds for board HTTP calls (default: 20; no flag)  |
| `LOG_DIR`            | logs and state; `--log-dir`, under `~/.local/state`  |
| `XDG_STATE_HOME`     | parent of the default `LOG_DIR` (`~/.local/state`)   |
| `TELEGRAM_BOT_TOKEN` | bot token; with the chat id, enables notifications   |
| `TELEGRAM_CHAT_ID`   | chat to send notifications to                        |

A couple of subtleties worth knowing:

* `PI_MODEL` set in the environment is *not* pinned into the systemd unit by
  `install-service` (an ambient model, say from inside another pi session,
  shouldn't leak into the service). Pass `--model` to pin it.
* `KANZO_WORKDIR` counts as explicit: setting it (in the environment or with
  `--workdir`) means "one directory for everything" and turns off the auto
  per-project subdirectories.


## systemd Service

```sh
kanzo-pi-loop install-service
systemctl --user start kanzo-pi-loop
journalctl --user -u kanzo-pi-loop -f
kanzo-pi-loop uninstall-service
```

The unit is a user service
(`~/.config/systemd/user/kanzo-pi-loop.service`), so it only runs while you
are logged in — which is what you want, since `kanzo` and `pi` run as you.
It adds `Wants=kanzo.service`/`After=kanzo.service` only if that unit exists,
so a board that is not installed as a service still works.

`install-service` resolves the script path with `readlink -f`, so if you
installed through a `~/bin` symlink the unit will run the script at its real
location. Keep that location somewhere it won't move.

`install-service` bakes in the paths it found (`PI_BIN`, `KANZO_HOME`,
`LOG_DIR`, `KANZO_URL`, `KANZO_WORKDIR`). It does **not** bake in an ambient
`PI_MODEL`; pass `--model anthropic/...` if you want the service pinned to a
model.

To have the board come up first even without `kanzo.service`, keep
`kanzo.service` enabled (`kanzo service install`, if your build has it) or
start the board before the loop.


### Exit Codes

| code | meaning                                                  |
|------|----------------------------------------------------------|
| 0    | finished cleanly (or `--max-tasks`/`--idle-timeout` hit) |
| 1    | a task failed, or a precondition failed                  |
| 2    | bad usage                                                |
| 3    | nothing to do                                            |
| 4    | board unreachable                                        |


## Safety Notes

* `pi` runs with `--print` and no trust prompts. Project-local `.pi`
  resources are not loaded unless you pass `--trust-project` (which adds
  pi's `--approve`); read pi's security docs before using that.
* One loop at a time: a `flock` on `$LOG_DIR/loop.lock` prevents a second
  instance.
* The agent is told not to move the task and not to create tasks, but it
  still runs with your user's file access in the workdir. Point `--workdir`
  somewhere you are happy for an unattended agent to work.
