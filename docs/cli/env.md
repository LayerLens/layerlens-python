# layerlens env

`layerlens env` drives environments from a terminal or a CI job: create an environment,
wait for its world to build, run your agent or a model against a set of tasks, and fail the
build when the pass rate drops. It calls the Automation API, like
[`client.environments`](../api-reference/environments.md), and needs an API key with
**Automation** access, in `LAYERLENS_API_KEY`, `--api-key-file PATH` (`-` reads it from
standard input) or `--api-key` (which `env run exec` refuses: see below).

A key with **Standard** access reaches only what an agent uses: `env list`, `env tools` and
`env reset`. Every other `env` command exits `1` with `this key has Standard access; this
route needs an Automation key (Manage organization → API keys) (HTTP 403)`, `env get`
included, as it also lists the environment's task sets.

```bash
export LAYERLENS_API_KEY=...   # an Automation key
layerlens env create --type zendesk --name support-desk \
  --description-file ci/environment.md --if-not-exists --wait
layerlens env run exec support-desk --tasks-file ci/tasks.jsonl \
  --agent-name support-agent --min-pass-rate 0.9 \
  --junit results.xml --markdown "$GITHUB_STEP_SUMMARY" \
  -- python ci/agent.py
```

Wherever a command takes `ENV`, pass the environment's id or its name. Results go to
stdout, and progress to stderr; with `--format json`, stdout holds only the JSON.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success. With `--min-pass-rate`: the run finished and met it. |
| `1` | An error: authentication, permission, a refused request, a network or server failure. |
| `2` | The command line was invalid, including an empty `RUN_ID`: what a variable holds when the step that should have set it failed. Nothing is sent. |
| `10` | The run finished below `--min-pass-rate`. |
| `11` | The run or the build did not finish: it failed, was cancelled, ran out of budget or timed out, including when the API kept answering 429, a 5xx or nothing at all until `--timeout`. Also `env run exec` when every attempt ended in an error, which is how a broken command and an agent that fails on every task (a crash on import, say) both look. |
| `12` | Not used by `env` commands. (`evaluate run --wait` and `bulk eval --wait` exit `12` when an evaluation ends in anything but `success`: see [Command Reference](commands.md#evaluate-run).) |

Test for `10` to tell "the agent regressed" from "the pipeline broke". Never treat `11` as a
flake to ignore: it can be an agent that fails every task, so it must block a merge as `10`
does. A `--junit` or `--markdown` file that cannot be written (a missing directory, no
permission) is printed as an error and does not change a `10` or `11`; a run that passes the
gate exits `1` then.

## Environments

| Command | |
| --- | --- |
| `layerlens env world-types` | The apps an environment can simulate, with their tool counts |
| `layerlens env list [--search TEXT] [--hide-members]` | The project's environments. `--hide-members` is kept for compatibility: an API key's list already leaves out a composite's apps, so it changes nothing |
| `layerlens env get ENV` | One environment, with its task sets |
| `layerlens env create` | Create an environment and start building it; prints its id |
| `layerlens env status ENV` | The build: `building`, `ready` or `failed`, with its steps |
| `layerlens env wait ENV [--timeout 30m]` | Block until the build finishes; exits `11` if it failed or timed out |
| `layerlens env tools ENV` | The environment's tools, named `<alias>__<tool>` |
| `layerlens env reset ENV` | Clear the live state back to the minted world |
| `layerlens env revert ENV --to-version N` | Serve an earlier version |
| `layerlens env delete ENV --yes` | Delete the environment |

`env create` options:

| Option | |
| --- | --- |
| `--type TYPE`, `--name NAME` | Required. Repeat `--type` to build several apps in one environment (`--type gmail --type google_calendar`), each type once |
| `--description TEXT`, `--description-file PATH` | Required, one of them. The company the environment is about, in plain words |
| `--if-not-exists` | Reuse an environment of this name created from the same types (in any order) and description; fail, naming the differences, if it differs, and fail if its build failed |
| `--wait`, `--timeout DURATION` | Block until the build finishes (default `30m`) |

With `--format json`, `env create` prints `environment`, `job` and `reused`. Without
`--wait` that is the create reply, with the build `pending`. With `--wait` it is the environment
and its build job as they are once the wait ends: the served `environment_version` and
`tool_count`, and the job's final `status` and `cost_usd`.

Step names in `env status` are informational and can change; scripts should read `status`
from `layerlens --format json env status ENV`.

An agent reads the company the description is about and builds that company's app of
`--type`; the description is the only input. With several `--type`s it builds every app from
that one company, so the same people and dates appear in each:

```bash
layerlens env create --type gmail --type google_calendar --name exec-assistant \
  --description-file ci/office.md --if-not-exists --wait
```

Every `env create` makes a composite of the apps it names: its type is `composite`, and its
tools are named `<alias>__<tool>` (the type, with `_` written `-`:
`zendesk__ZENDESK_LIST_ZENDESK_TICKETS`, `google-calendar__list_events`). Each app is stored as
an environment of its own, `<name> — <Title>` (`support-desk — Zendesk`), that an API key never sees or
uses: `env list` leaves it out, an `env` command given its name finds no such environment,
and a command that starts, drives or changes it by its id is refused with a 409 that names its
composite (reads of its task sets and runs still answer). Use the composite. A
tasks file whose `actions`, `ordered` or `state` grader names a tool must name it that way, as
`env tools` lists it. See [Create and wait](../api-reference/environments.md#create-and-wait).

A failed build is never started again by `create`: `env create --if-not-exists` then exits `1`
with the API's sentence. For an environment created here, a composite, it reads:

```
"support-desk" needs a new build, and its apps are built together as a setup this request cannot build again: rebuild it from Change environment in the app, or remove it and create it again
```

and for one that cannot be built again at all:
`"support-desk" needs a new build, and it cannot be built again: <reason>; remove it and create it again`.
In CI, when `env status` shows the build `failed`, delete it and create it again:

```bash
layerlens env delete support-desk --yes
layerlens env create --type zendesk --name support-desk \
  --description-file ci/environment.md --if-not-exists --wait
```

## Task sets

```bash
layerlens env tasks list support-desk
layerlens env tasks list support-desk --set generated
layerlens env tasks generate support-desk --set generated --count 20 --budget 2.00 --wait
layerlens env tasks delete support-desk --set generated --yes
```

`tasks generate` takes `--count` (1-100), `--budget` (required), `--prompt` (defaults to the
environment's description), `--target any|discriminating|hard`, `--model` and
`--idempotency-key` (see [Retries and reruns](#retries-and-reruns)).

## Runs

Every run command takes its tasks with `--tasks-file PATH` (a JSONL file, one task per
line, stored with this run only) or `--set NAME`, and optionally `--tasks NAME,…` to run
part of them.

### env run exec

Runs your own agent, whatever it is written in, once per task. It runs on Linux and macOS
(WSL included), not on Windows. Windows does not end what an agent leaves running when it
exits, so a leftover process could go on using the attempt's token. There, drive the run
yourself (see "Driving a run yourself" below), or use `client.environments.external_run`
in Python.

```bash
layerlens env run exec support-desk --tasks-file ci/tasks.jsonl \
  --agent-name support-agent --label "$GIT_SHA" --parallel 4 \
  --min-pass-rate 0.9 --junit results.xml --markdown "$GITHUB_STEP_SUMMARY" \
  -- python ci/agent.py
```

For each task, the command after `--` runs with:

| Variable | |
| --- | --- |
| `LAYERLENS_ENV_BASE_URL` | The attempt's address: `GET /tools` and `POST /call` |
| `LAYERLENS_ATTEMPT_TOKEN` | The attempt's credential, as `x-api-key`, `Authorization: Bearer`, or the Basic password |
| `LAYERLENS_TASK_PROMPT` | The task; also on standard input |
| `LAYERLENS_TASK_ID`, `LAYERLENS_TASK_NAME`, `LAYERLENS_ATTEMPT_ID` | Which attempt this is |
| `LAYERLENS_ANSWER_FILE` | Where to write the final answer. If it is empty, standard output is the answer |
| `LAYERLENS_TRACE_ID_FILE` | Where to write the id of the agent's own trace, to link it to the attempt. Optional |
| `LAYERLENS_EXIT_TIMEOUT` | How long the LayerLens SDK waits at exit for the agent's traces to upload: 30 seconds, or half `--attempt-timeout` when that is shorter. Set only when the step does not set it |

Standard input, standard output and the answer file are UTF-8. A Python command gets
`PYTHONIOENCODING=utf-8` unless you set it; write the answer file with `encoding="utf-8"`.
The command's standard error goes to the CLI's.

A non-zero exit, no answer at all, or an answer over 64 KiB grades the attempt `error`;
running past `--attempt-timeout` (default `10m`) kills the command and grades it `timeout`.
Those are verdicts, so they count against the pass rate. But when every attempt ends in an
error, the run cannot tell a broken command (a typo, a missing dependency) from an agent that
crashes on every task: the run is still recorded as it ran, its reports are written, and
`exec` exits `11` instead of gating, saying how many attempts failed, why the first one did,
and the end of its standard error. Timeouts are the agent's verdict: a run in which an
attempt timed out, or answered, is gated as usual.

A command that cannot be started at all, or an answer the API refuses (the error names the
task), cancels the run and exits `1`. Ctrl-C or SIGTERM cancels the run, if it is still open,
and exits `11`, as does grading still unfinished at `--timeout`. Once interrupted, `exec`
submits no more answers: it kills the agents still running, gives the answers already on
their way up to 5 seconds to be graded, then cancels the run. A second Ctrl-C cancels it at
once.

#### Linking the agent's own trace

When the command writes the id of the trace it sent to `LAYERLENS_TRACE_ID_FILE`, `exec`
links that trace to the attempt, whether the attempt answered, failed or timed out. The
run's results carry it as `agent_trace_id`, beside `trace_id`, LayerLens's own trace of the
attempt, and each attempt's progress line names it: `[1/4] refund-request: answered (4.2s),
trace 6a91c0f2a7b8c9d0e1f2a3b4`. An id that is neither the id of a trace in the organization nor
the SDK or OpenTelemetry trace id of one in the project is not linked: the answer is still
graded, and the line says why, for example `…; no trace linked: the trace id "…" is not the SDK
or OpenTelemetry trace id of a trace in this project, so the attempt is not linked to it`.

An agent traced with the LayerLens SDK needs no code for this: the SDK writes there the id
the API gives the first trace it uploads, unless the file already holds an id, so an id the
agent writes itself is the one linked. `exec` keeps `LAYERLENS_API_KEY` from the agent, so
give it a key of its own with Standard access, under another name, and build its client
with that key: `LayerLens(api_key=os.environ["AGENT_LAYERLENS_KEY"])`. The SDK uploads in
the background, and as the process exits waits for queued uploads as long as
`LAYERLENS_EXIT_TIMEOUT` says: `exec` sets it to 30 seconds (half `--attempt-timeout` when
that is shorter) unless the step sets it. A trace not uploaded by then, such as the one an
agent killed at `--attempt-timeout` was recording, is not linked. An agent can call
`layerlens.instrument.flush(timeout=...)` before it exits, so its traces are sent, and the
first one's id written, before the exit wait starts. Call it after the `trace` or
`trace_context` block has ended, and after any provider stream the block returned has been
read to its end: `flush` waits only for traces already queued, and a trace is queued when its
block ends, or when the stream it handed out ends. `flush` returns `False` when traces are
still uploading at its timeout: then the trace may not be linked, so log it, or flush again
for longer if the attempt's timeout allows. `True` means nothing is left to send, not that
everything was stored: a trace the API refused, or the SDK dropped, counts as done.
`layerlens.instrument.get_upload_loss_stats()` counts those by reason (`rejected`,
`upload_error`, `circuit_open`, ...), and its trace is not linked.

The file holds one id. A file with more than one, or an id over 256 bytes, is not linked:
the attempt is graded all the same, and its progress line says why.

#### Tagging the agent's own traces

With `--label`, `exec` puts the label first in `LAYERLENS_TRACE_TAGS` for the command, before
any tags that variable already lists: a trace keeps its first 32 tags, and the label is the one
that finds the run's traces. An agent traced with the LayerLens SDK puts those tags on every
trace it records, so the agent's traces carry the run's label as LayerLens's own attempt traces
do, however many traces each attempt records:

```bash
layerlens trace list --tag "$GIT_SHA"                    # both: the attempts' and the agent's
layerlens trace list --tag environment --tag "$GIT_SHA"  # only LayerLens's attempt traces
```

The agent's traces are not tagged `environment` or with the environment's name, so a filter or a
grader rule on those keeps matching LayerLens's attempt traces alone. A label with a comma in it
stays one tag: `exec` then writes the variable as a JSON array. With a Standard key, LayerLens's
attempt traces are not listed and cannot be opened, as their grading is for an Automation key to
read. See [Trace tags](../instrumentation/tags.md).

#### Keeping the key from the agent

An Automation key can read the expected answers, so the command never gets
`LAYERLENS_API_KEY` (or its legacy names), nor any variable whose value holds the key. The
attempt token it gets reaches that attempt's tools and nothing else.

That keeps the key out of the agent's environment, but it is not a wall. An agent running as
the same user as `layerlens` can still find the key, for example in the environment of
`layerlens` or of the CI step's shell (`/proc/<pid>/environ`, `ps eww`). To hold the key from
an agent you do not trust, run the agent as another user, or in a container, and give it
only the attempt's variables. `exec` also refuses `--api-key`, since every user on the
machine can read a command line: give the key in `LAYERLENS_API_KEY` or with
`--api-key-file`.

The job's GitHub token is within the agent's reach too: `actions/checkout` leaves it in
`.git/config`. Check out with `persist-credentials: false`, and give the workflow
`permissions: contents: read`, as `samples/cicd/agent_eval.yml` does.

In GitHub Actions, run the agent in a container:

```yaml
- name: Run agent
  env:
    LAYERLENS_API_KEY: ${{ secrets.LAYERLENS_AUTOMATION_KEY }}
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}  # what the agent itself needs
  run: |
    docker build -t support-agent ci/agent
    exec layerlens env run exec support-desk --tasks-file ci/tasks.jsonl \
      --agent-name support-agent --min-pass-rate 0.9 --attempt-timeout 10m \
      -- docker run --rm -i -e LAYERLENS_ENV_BASE_URL -e LAYERLENS_ATTEMPT_TOKEN \
         -e LAYERLENS_TASK_PROMPT -e LAYERLENS_TASK_ID -e LAYERLENS_TASK_NAME \
         -e LAYERLENS_ATTEMPT_ID -e OPENAI_API_KEY \
         support-agent timeout -k 10s 9m python agent.py
```

The container sees only the variables named with `-e`, and none of the runner's processes.
It prints its answer, since `LAYERLENS_ANSWER_FILE` is a path on the runner; so is
`LAYERLENS_TRACE_ID_FILE`, so this agent's trace is not linked. A timed-out
attempt kills the `docker` client, not the container, so the agent gets its own, shorter
limit inside: `timeout -k 10s 9m` sends SIGTERM at 9 minutes and SIGKILL 10 seconds later,
for an agent that ignores SIGTERM.

`exec layerlens …` hands the step's shell over to `layerlens`. When the job is cancelled, the
signal then reaches `layerlens`, which cancels the run; without `exec`, the shell does not pass
it on, and the run stays open until it expires.

| Option | |
| --- | --- |
| `--agent-name NAME` | Required. How the agent is labelled in results and traces |
| `--label TEXT` | Free text stored with the run, such as a commit SHA. It tags the run's attempt traces, and the agent's own (see above) |
| `--parallel N` | Attempts at once, up to `25`. Default `1`. The agents' stderr is not separated |
| `--attempt-timeout DURATION` | Per attempt. Default `10m` |
| `--min-pass-rate R` | `0`-`1`; compared with the run's pass rate, over the rows whose verdict counts, and sets the exit code. A run in which no verdict counts is below any minimum above `0` |
| `--junit PATH` | A JUnit XML report, one test case per task |
| `--markdown PATH` | A Markdown summary, appended, so `$GITHUB_STEP_SUMMARY` works |
| `--timeout DURATION` | How long to wait for grading after the last attempt, then cancel the run and exit `11`. Default `30m` |

Up to 300 tasks per run, and 20 runs an hour per key on one environment. A run closes 24 hours
after it starts, and an answer submitted after that is refused (the run is cancelled and
`exec` exits `1`): keep `--parallel` and `--attempt-timeout` such that every attempt ends
well within it. At the default `10m`, one at a time, 300 tasks can take 50 hours.

### env run model

Runs a model, or an agent behind an OpenAI-compatible endpoint, through LayerLens's own
tool-calling loop:

```bash
layerlens env run model support-desk --set ci --model openai/gpt-5 --budget 5.00 --min-pass-rate 0.8
layerlens env run model support-desk --set ci --endpoint https://agents.example.com/v1 \
  --endpoint-model support-agent-v7 --endpoint-key-env SUPPORT_AGENT_KEY --budget 5.00
```

`--budget` is required, up to `100`. Also `--system-prompt-file`, `--max-steps` (up to
`50`), `--agent-name`, `--label`, `--min-pass-rate`, `--junit`, `--markdown`, `--no-wait` to
print the run id and return, and `--idempotency-key`. A run still going at `--timeout`
(default `30m`), or one the API would not show (429, a 5xx, no connection) until then, is
cancelled, and the command exits `11`; so is one interrupted with Ctrl-C or SIGTERM. Inline
tasks take up to 25 per run.

### Driving a run yourself

```bash
layerlens --format json env run start support-desk --tasks-file ci/tasks.jsonl --agent-name support-agent > run.json
RUN_ID=$(jq -r .run_id run.json)
layerlens env run submit support-desk "$RUN_ID" --attempt ATTEMPT_ID --answer-file answer.txt
layerlens env run submit support-desk "$RUN_ID" --attempt OTHER_ID --timed-out
layerlens env run finish support-desk "$RUN_ID"
layerlens env run wait support-desk "$RUN_ID" --min-pass-rate 0.9
```

If `run start` failed, `jq` leaves `RUN_ID` empty, and each command after it stops with a
usage error that says so (`Invalid value for 'RUN_ID': it is empty`, exit `2`) before it
sends anything.

`start` also takes `--idempotency-key`. `submit` takes `--answer` or `--answer-file`, or
`--error TEXT` / `--timed-out` for an agent that gave no answer, and `--trace-id` to link the
agent's own trace; an id that names no trace of the organization by its id, nor one of the
project by its SDK or OpenTelemetry trace id, is not linked, and `submit` warns on stderr. Each answer is graded before `submit` returns. A run finishes on its own
when its last attempt is graded; `finish` closes it early, and attempts never submitted count
as errors. Attempts expire 24 hours after `start`.

### Reading a run

```bash
layerlens env run status support-desk RUN_ID
layerlens env run wait support-desk RUN_ID --min-pass-rate 0.9 --timeout 30m
layerlens env run results support-desk RUN_ID --junit results.xml --markdown summary.md
layerlens env run cancel support-desk RUN_ID
```

`run wait` exits `11` at `--timeout` and leaves the run going, unless given
`--cancel-on-timeout`. Every wait keeps polling through a 429, a 5xx or a lost connection
until `--timeout`, and then exits `11` naming the last error. A run that finishes just as the timeout passes, so that the cancel
finds it ended, is read once more and gated as it ended; Ctrl-C exits `11` and leaves it going too, since `wait` did not start
it.

`layerlens --format json env run results support-desk RUN_ID` prints the run with every
attempt's verdict, evidence, answer, trace id and the agent's own trace id. The answer shown is
its first 4096 bytes, with `agent_answer_truncated: true` when it is longer; the whole answer is
what was graded. `status` is `pending`, `in_progress`,
`success`, `failure` or `cancelled`; `verdict` is `pass`, `fail`, `error` or `timeout`, or
`off_script` when a conversation task's persona broke its script, which counts neither way.

Each attempt's trace is tagged `environment`, with the environment's name and the run's
`--label`, so `layerlens trace list --tag environment --tag support-desk --tag "$GIT_SHA"`
lists the traces of the runs labelled with that commit. `run exec` tags the agent's own traces
with the label too (see [Tagging the agent's own traces](#tagging-the-agents-own-traces)).

### Finding runs, and comparing two

```bash
layerlens env run list support-desk --label main --status success --limit 5
layerlens env run compare support-desk --baseline-label main "$RUN_ID" --markdown "$GITHUB_STEP_SUMMARY"
layerlens env run compare support-desk BASELINE_RUN_ID CANDIDATE_RUN_ID
```

`run list` prints an environment's runs, newest first: `--label` and `--agent-name` match
exactly what the run was started with, `--kind` is `external` or `rollout`, and `--status`
is the status a run shows (as `run status` prints it). It lists 20 runs, or `--limit` (up to
1000), and prints a `--cursor` to go on from when more are left; `--format json` prints the
runs and `next_cursor`.

`run compare` compares two runs task by task. A task **regressed** when it passed on the
baseline and fails on the candidate: graded `fail`, `error` or `timeout`, the verdicts the
pass rate counts against the agent. It prints both runs, the pass-rate change in points,
every task that regressed with its evidence and trace, and how many recovered or are in one
run only; `--format json` prints the comparison, and `--markdown FILE` appends it to a file
such as `$GITHUB_STEP_SUMMARY`. Tasks match by id. A task sent from a tasks file has an id
made from its name, prompt and grader, so the same line in two runs is the same task, and
an edited line is a new task: listed, and never a regression. A task added to the file
never regresses either, even though it moves the pass rate.

With `--baseline-label main`, pass only the candidate's run id: the baseline is the newest
run started with `--label main` that succeeded, of the candidate's agent and kind, other
than the candidate itself. Both runs must have succeeded: a run still going, failed or
cancelled says nothing reliable about the agent, and is not compared. The baseline is the
same agent's so that another agent sharing the environment is never the baseline; when
each version of your agent runs under its own `--agent-name`, name the one on `main` with
`--baseline-agent-name`. A run with no agent name (`run model` without `--agent-name`) needs
`--baseline-agent-name` or the baseline's run id: by label alone, any agent's or model's run
could be taken as the baseline.

`run compare` exits as `evaluations compare` does, not as the other `env` commands:

| Code | Meaning |
| --- | --- |
| `0` | No task regressed. |
| `1` | A task regressed. Nothing else exits `1`. A regression exits `1` also when the `--markdown` file could not be written to; stderr says so. |
| `2` | The runs could not be compared: bad usage (an empty run id included), a run not found, still running or not succeeded, no run with that label, an API or network error, or an interrupt. Also when no task regressed but the `--markdown` file could not be written to. |

A gate in CI, on a pull request, after the run of the pull request's commit:

```bash
layerlens env run exec support-desk --tasks-file ci/tasks.jsonl --agent-name support-agent \
  --label "$GITHUB_SHA" --junit results.xml -- python ci/agent.py
RUN_ID=$(layerlens --format json env run list support-desk --label "$GITHUB_SHA" --limit 1 | jq -r '.runs[0].run_id // empty')
layerlens env run compare support-desk --baseline-label main "$RUN_ID" --markdown "$GITHUB_STEP_SUMMARY"
```

On `main`, the same job runs `env run exec` with `--label main`: that run is the baseline
the next pull request is compared with.

## Retries and reruns

A request that starts something (`create`, `run exec`, `run start`, `run model`,
`tasks generate`) carries an `Idempotency-Key`, new for each command and used for the CLI's
own resends. When its reply is
lost (a timeout, a reset connection), the CLI sends it again under the same key, and gets back
what the first one started rather than a second one. When the API answers that too many jobs
are being started with the organization's keys at once, the CLI waits as told and tries
again, for up to 30 seconds. If no reply comes, or only a server error, `run start`,
`run model` and `tasks generate` exit `1` naming the key they used, as they do when
interrupted while starting (exit `11`): the run or job may have started all the same.
`run exec`'s key stays internal: it takes no `--idempotency-key`, so after a start whose reply
never came it says to run the job again, and a run it may have started closes on its own within
24 hours.

`run start`, `run model` and `tasks generate` take `--idempotency-key KEY` for that case:
send the key such a message printed, and get back the run or job it may have started rather
than start another. Do not make up a key yourself, and do not use a CI variable: the API
keeps a key forever and answers it with the first run or job it started, without comparing
the rest of the command. A key shared by the jobs or matrix legs of one workflow run, or kept
across "Re-run jobs", hands each of them the same run, the first one, for good. A command
given `--idempotency-key` treats the run it gets back as its own: `run model` cancels it at
`--timeout`.

## Limits

| | |
| --- | --- |
| `--description` | 2,000 characters |
| `--name` | 120 characters, and as many with ` — ` and the type's title after it (the app's name) |
| `--agent-name` | 64 bytes |
| `--label` | 128 bytes |
| A request body (inline tasks, mostly) | 5 MiB (5,242,880 bytes) of JSON, and 5.75 MiB (6,029,312 bytes) once the API's gateway escapes it as text, where every quote and backslash counts twice; the CLI refuses a larger one before sending it. Run fewer or shorter inline tasks, or store them in a task set and run it with `--set` |
| The reply to a start | 5 MiB of prompts, tokens and addresses; the API refuses a start that would answer with more. Start fewer tasks at once with `--tasks` |
| A run of your own agent | 300 tasks, open for 24 hours |
| An answer, or the reason given with `--error` | 64 KiB (65,536 bytes), measured without the whitespace around it; `submit` refuses a longer one before sending it (exit `2`) |
| An answer as a run's results show it | Its first 4096 bytes, cut between characters, with `agent_answer_truncated: true`; the whole answer is graded |
