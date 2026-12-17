# OpenCode pull request reviews

Two GitHub Actions workflows run [OpenCode](https://opencode.ai) v2 against this
repository:

| Workflow | File | Trigger | What it does |
| --- | --- | --- | --- |
| Automatic review | `.github/workflows/opencode-review.yml` | `pull_request`, `workflow_dispatch` | Reviews the PR diff and posts one review comment. Installs the OpenCode CLI itself. |
| `/oc` bot | `.github/workflows/opencode-bot.yml` | `pull_request_review_comment` | Answers an inline comment that mentions `/oc` or `/opencode`. Uses [`dceoy/opencode-action`](https://github.com/dceoy/opencode-action), pinned by SHA. |

Both read their model from repository or environment **variables**, and both
fall back to a second model. The automatic review retries at **runtime**; the
bot resolves the fallback at **configuration time**, because the community
action takes a single `model` input and cannot retry.

The old `anomalyco/opencode/github` action is not used. It was removed upstream
on 2026-10-25 ([anomalyco/opencode#59032](https://github.com/anomalyco/opencode/pull/59032))
and the `opencode github run` command it called exists only in OpenCode v1.

---

## Setup

### 1. Create the GitHub environment

**Settings → Environments → New environment**, named exactly:

```
opencode-review
```

Both workflows reference it with `environment: opencode-review`, which is what
makes its variables and secrets available to the jobs. If the environment does
not exist yet, GitHub creates it on the first run, with no variables — so the
built-in defaults apply until you add them.

Do **not** add required reviewers or a deployment branch rule to this
environment. A protection rule makes every pull request wait for manual
approval before the review starts.

### 2. Add the variables

**Settings → Environments → `opencode-review` → Environment variables:**

| Variable | Required | Default if unset | Example |
| --- | --- | --- | --- |
| `OPENCODE_MODEL` | no | `opencode/deepseek-v4.1-flash-free` | `opencode/kimi-k3` |
| `OPENCODE_FALLBACK_MODEL` | no | `opencode/big-pickle` | `opencode/muse-ember-1.1-free` |
| `OPENCODE_VERSION` | no | `2.2.3` | `2.2.3` |
| `OPENCODE_MAX_MINUTES` | no | `15` | `20` |
| `OPENCODE_SERVICE_ACCOUNT_ID` | no | the `client_id` committed in the workflow | `sk_1646f51f-...` |

Variables may instead be set at **Settings → Secrets and variables → Actions →
Variables**, which applies them to every workflow in the repository. When both
are set, the environment variable wins.

`OPENCODE_SERVICE_ACCOUNT_ID` is the `client_id` of the OpenCode Console
service account. It is an **identifier, not a credential** — the workflow's
OIDC subject token is what authenticates — so a default is committed in
`opencode-review.yml`. Set the variable to point at a different service
account without editing the workflow.

### 3. Secrets

| Secret | Required | Where | Notes |
| --- | --- | --- | --- |
| `OPENCODE_API_KEY` | **no** | environment or repository secrets | Only needed as a static key. The automatic review obtains one at runtime through OIDC and does not read this secret. The `/oc` bot does read it, and only needs it for a paid model. |

### 4. Workflow permissions

**Settings → Actions → General → Workflow permissions** must allow write
access, because the `post` job publishes a review:

```
Read and write permissions
```

### 5. Repository requirements

- **Actions enabled.**
- The automatic review **skips pull requests from forks** and draft pull
  requests. Forks receive no secrets and a read-only `GITHUB_TOKEN`, so the run
  could not publish anyway; skipping them also keeps untrusted PR code away
  from the credential.
- The `/oc` bot only answers comments from `OWNER`, `MEMBER`, or `COLLABORATOR`
  authors. That gate is enforced by the called workflow.

---

## Authenticating the automatic review

`opencode-review.yml` signs in with an OIDC token exchange against the OpenCode
Console, using a **service account**. No long-lived API key is stored in the
repository.

```
GitHub Actions OIDC token  --(audience: https://opencode.ai/console)-->
  POST https://opencode.ai/console/auth/oauth/token
    grant_type=urn:ietf:params:oauth:grant-type:token-exchange
    client_id=$OPENCODE_SERVICE_ACCOUNT_ID
  --> access_token, masked and exported as OPENCODE_API_KEY
```

The step requires `id-token: write`. The exchanged token is masked with
`::add-mask::` before it is written to `$GITHUB_ENV`, and a later step fails the
job without publishing if the model's output contains that token.

Create the service account at [opencode.ai/console](https://opencode.ai/console)
under **Settings → Service accounts**, and give its key the **Models only**
permission preset — that is enough to list and call models and nothing else.

---

## Models

`OPENCODE_MODEL` and `OPENCODE_FALLBACK_MODEL` take any `provider/model`
reference.

### Free models

These `opencode/*` models are listed as free and need no credits:

```
opencode/deepseek-v4.1-flash-free     recommended primary
opencode/big-pickle
opencode/muse-ember-1.1-free
opencode/tidepool-alpha-free
opencode/iceman-free
opencode/flint-v1.1-free
opencode/hy4-flash-free
opencode/mimo-v2.6-flash-free
opencode/nemotron-3.5-lightning-free
opencode/nemotron-3.5-super-vl-free
opencode/subq-savant-1.4-free
```

Free models are rate limited and their availability can change without notice,
which is exactly why a fallback model is configured. Pick a fallback from a
different family than the primary, so a provider-side outage does not take out
both.

### Paid models

Any other `opencode/*` model, and every `opencode-go/*` model, bills the
Console workspace. The service account's workspace must have credits or an
active Go subscription, otherwise the run fails with an entitlement error and
falls back.

Check the live catalog and pricing:

```bash
curl -s https://opencode.ai/inference/v1/models | jq -r '.data[] | "\(.id)\t\(.cost.input)"'
```

### Free models and the Console key

OpenCode's documentation states that free-tier chat models are only available
**from within OpenCode**, and that other harnesses receive HTTP `403` for them
even with a Console API key. Both workflows here run the OpenCode CLI, so they
are on the supported side of that rule.

This has not been verified against a live service-account token in this
repository. Confirm it on the first run:

```bash
opencode models | grep -i free
```

If the free models are not listed, the workspace has no credits — switch
`OPENCODE_MODEL` to a paid model, or add credits.

---

## How the automatic review is secured

The design follows the hardening recorded in
[anomalyco/opencode#59032](https://github.com/anomalyco/opencode/pull/59032).
The threat is a pull request whose content, or whose own OpenCode
configuration, steers the agent into misusing the credential it runs beside.

**Privilege is split across two jobs.** `review` holds the OpenCode credential
and the checked-out PR code but has no write permission. `post` holds
`pull-requests: write` but runs no model and checks out nothing. They
communicate through an artifact. A prompt injection in the PR therefore cannot
post, edit, or call the GitHub API, because the job holding the credential
cannot write and the job that can write holds no credential.

**`GITHUB_TOKEN` never reaches the model.** It is set only on the steps that
call `gh api`. The `opencode run` step's environment contains OpenCode
variables and nothing else.

**The agent is read-only.** An inline `OPENCODE_CONFIG_CONTENT` denies `shell`,
`edit`, `webfetch`, `websearch`, `execute`, `question`, `skill`, `subagent`,
and `external_directory`, and allows only `read`, `glob`, and `grep`. Reading
`.env` files is denied.

**The PR's own OpenCode configuration is ignored.** OpenCode loads
`opencode.json` and `.opencode/` from the working directory, which here is
untrusted PR code that could grant the agent a shell or declare an MCP server.
`OPENCODE_DISABLE_PROJECT_CONFIG`, `OPENCODE_PURE`, and
`OPENCODE_DISABLE_EXTERNAL_SKILLS` restrict it to the inline configuration.

**Symlinks are deleted after checkout.** OpenCode v2's `read` and `grep` follow
a symlink to any path, while the `external_directory` rules only see the path
inside the checkout. This repository tracks no symlinks, so any symlink present
is untrusted PR content.

**PR evidence is fetched, not discovered.** The diff, changed files, and commit
list are written to `pr-context/` by a step that holds the token, and the base
and head SHAs are read once and reused, so a push mid-run cannot pair one tree
with another's diff.

**The credential cannot be exfiltrated through the report.** Every text part the
model wrote is scanned for the token before anything is sliced or published. A
match fails the job and deletes the text.

**The CLI version is pinned.** The installer is called with `--version`, so the
binary is reproducible rather than whatever `latest` resolved to.

### Residual risk

The permission rules are an OpenCode tool boundary, **not** an operating-system
sandbox. The model runs on a GitHub-hosted runner with the OpenCode credential
in its environment. If the service account key were scoped beyond **Models
only**, a compromised run could do more than call models. Keep the scope
narrow.

---

## Review output format

The agent is instructed by `.github/prompts/opencode-review.md` and must produce:

```markdown
## OpenCode Review

**Decision**: APPROVE | COMMENT | REQUEST_CHANGES

### Findings

#### `high` — short title
`path/to/file:42`

What is wrong and the concrete consequence.

What to do instead.

### Summary

At most four sentences.
```

The workflow requires the `## OpenCode Review` heading and a valid
`**Decision**:` line. If either is missing, the job fails and **nothing is
published** — a malformed report is never posted. When the heading appears more
than once, the report is sliced from the last occurrence, so earlier text that
merely quotes the heading cannot stand in for a missing answer.

Reviews are always posted as `COMMENT`, never `APPROVE` or `REQUEST_CHANGES`,
regardless of the decision line. The decision is advice to the author; it does
not affect branch protection.

Bodies longer than GitHub's 65536-character limit are truncated with a notice.

---

## Overriding the prompt

Two ways, in increasing precedence:

1. Edit `.github/prompts/opencode-review.md`. This is the standing review
   instruction and is read from the PR head, so a PR can change the prompt it
   is reviewed with — worth knowing on a repository with untrusted
   contributors.
2. Dispatch the workflow manually with a `prompt` input, which replaces the
   file entirely for that run.

---

## Manual runs

**Actions → OpenCode review → Run workflow** takes:

- `pr` — the pull request number to review. Required.
- `prompt` — optional prompt override.

Manual runs behave exactly like a `pull_request` run, including posting the
review, and they refuse a pull request whose head is in a fork.

---

## `/oc` bot usage

Comment on a line in the PR's **Files changed** tab:

```
/oc explain why this lock is needed
/opencode suggest a fix for this off-by-one
```

The bot replies in that comment thread.

### Known limitations of the v2 runtime

These come from the upstream action, not from this repository's configuration:

- It replies **only** to `pull_request_review_comment` events. `issue_comment`
  (a comment on the PR conversation, rather than on a line) does not trigger a
  reply, and neither does `workflow_dispatch`.
- Free-form review focus through a plain-text `prompt` only works on
  `runtime: v1`. The v2 bot path takes the comment text itself.
- `model` is a single required input, so there is **no runtime fallback**. The
  workflow resolves `vars.OPENCODE_MODEL || vars.OPENCODE_FALLBACK_MODEL` when
  it starts; if the chosen model is down, the run fails rather than retrying.

The workflow sets `use-github-token: true`, so it uses the workflow's own
`GITHUB_TOKEN` and does **not** require installing the OpenCode GitHub App. On
v2 that token is not placed in OpenCode's environment and `gh` runs
unauthenticated; the launcher uses it only to post the thread reply. Remove
that input to use the action's default OpenCode App flow instead, which needs
`id-token: write` and the app installed.

The action is pinned to
`cda16d479232f0998a3046425dc43747f1c4c66e` (v1.1.0). Bump it deliberately.

---

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `The OpenCode Console token exchange failed` | The service account does not exist, or does not trust this repository. Check `OPENCODE_SERVICE_ACCOUNT_ID` and the account's settings in the Console. |
| `No OIDC token available` | The job is missing `id-token: write`. |
| `Model unavailable: opencode/...` | The model ID is wrong, or the provider is not active. Run `opencode models` locally to see the catalog. |
| `EntitlementError` / `OpenCode Go subscription required` | A paid model with no credits in the workspace. Add credits, or use a free model. |
| Both models failed, job red | Read the `error events` section in the log — with `--format json`, `opencode run` reports failures as an `error` event on stdout and writes nothing to stderr. |
| Review never posted, job red at `Extract the review report` | The model produced no `## OpenCode Review` heading, or no valid `**Decision**:` line. Nothing is published in that case, by design. A weaker free model is the usual cause; try a stronger `OPENCODE_MODEL`. |
| Job skipped on a pull request | It is a draft, or its head is in a fork. Both are skipped deliberately. |
| `/oc` gets no reply | The comment is on the PR conversation rather than on a line, the author is not `OWNER`/`MEMBER`/`COLLABORATOR`, or the comment does not contain `/oc` or `/opencode`. |
| Review runs on every push | Intended. The `concurrency` group cancels a superseded run, so only the newest push is reviewed. |

### Reading the logs

The review step prints one line per OpenCode event — event type, tool name,
part type — so a long run is not silent. Tool **output** is never printed, only
identifiers. On failure, the step also prints the captured `stderr` and every
`error` event.

---

## Costs

- **Free models**: no charge, but rate limited. Availability can change.
- **Paid models**: billed per token to the Console workspace. A review of a
  large diff sends the diff and any files the agent reads.
- **GitHub Actions minutes**: the review job is capped at 45 minutes and each
  model attempt at `OPENCODE_MAX_MINUTES` (default 15).

Set a budget on the service account in the Console to cap spend.
