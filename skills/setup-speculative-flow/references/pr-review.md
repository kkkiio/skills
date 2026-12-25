# Flow: Human-Gated PR Review (`pr-review`)

Configure [kkkiio/codex-review-check](https://github.com/kkkiio/codex-review-check) with `require-lgtm: true`, install `.github/PULL_REQUEST_TEMPLATE.md`, and document the speculative PR review loop and human merge handoff in `AGENTS.md`.

## Steps

1. **Install or update `.github/workflows/codex-review-check.yml`**:
   Fetch the latest example workflow from `kkkiio/codex-review-check` and ensure `require-lgtm: true` is set under `with:` so every merged `HEAD` is attested by a fresh Codex LGTM (not just resolved threads on an older commit):

   ```bash
   mkdir -p .github/workflows
   gh api repos/kkkiio/codex-review-check/contents/examples/codex-review-check.yml \
     -H "Accept: application/vnd.github.raw" > .github/workflows/codex-review-check.yml
   ```

   Ensure the step inputs in `.github/workflows/codex-review-check.yml` include `require-lgtm: true`:

   ```yaml
         - name: Check Codex review state
           uses: kkkiio/codex-review-check@<pinned-sha>
           with:
             github-token: ${{ github.token }}
             pull-request: ${{ inputs['pull-request'] || github.event.pull_request.number }}
             require-lgtm: true
   ```

2. **Install or update `.github/PULL_REQUEST_TEMPLATE.md`**:
   Copy [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) to `.github/PULL_REQUEST_TEMPLATE.md` so both the GitHub UI and coding agents share a canonical structure for high-signal PR reports (`Goal`, `Logical Walkthrough`, `Plan Drifts & Surprises`, `Live Evidence`).

3. **Add or update `### PR Workflow` in `AGENTS.md`**:
   Place the following section in `AGENTS.md` (under `## Operation Guide` if present, matching the document's language):

   ```markdown
   ### PR Workflow

   GitHub PRs are gated by [Codex Review Check](.github/workflows/codex-review-check.yml) (`require-lgtm: true`) and structured by [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).

   When asked to open or update a PR (e.g. after aligning on a design/spec):

   1. **Write a high-signal PR description**: Fill out every section of [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) (`Goal`, `Logical Walkthrough`, `Plan Drifts & Surprises`, `Live Evidence`) as an implementation report for the human — organize changes into ordered intention groups rather than file-by-file diffs, and provide real E2E screenshots or raw CLI/server execution transcripts rather than citing unit or integration test suites.
   2. **Self-heal CI & Codex Review in the background**:
      - Wait for checks with `gh pr checks --watch`.
      - If CI or `Codex Review Gate` fails, inspect the failure with `gh run view <run-id> --log-failed`. Fix valid findings (or reply with reasoning and resolve the thread), push, and trigger `@codex review` as instructed until the current `HEAD` receives an LGTM.
      - Update the PR description if fixes introduce new plan drifts or findings worth noting.
   3. **Hand off for human merge (or escalate)**:
      - Once CI and `Codex Review Gate` pass on the current `HEAD`, stop and share the PR URL with the maintainer to review and merge — do **not** merge the PR yourself.
      - Stop early and discuss with the maintainer if the review loop does not pass after 3 rounds or a finding requires changing the agreed design/spec.
   ```

4. **Remind the user** (on first-time setup) to ensure Codex code review is enabled for the repository with the **On pull request** trigger.

## Examples & Templates

- [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) — Canonical `.github/PULL_REQUEST_TEMPLATE.md` file ready to copy into a repository.
- [`pr-report-example.md`](pr-report-example.md) — High-signal PR description example following `.github/PULL_REQUEST_TEMPLATE.md`.
