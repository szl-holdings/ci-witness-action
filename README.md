# SZL CI Witness — GitHub Action

<!-- szl:header v1 -->
<!-- Native identity: szl-brand@4309f6fce89179331b0b3ed8c99494e76c5be256; Orbit v2 icon. -->
<p>
  <a href="https://github.com/szl-holdings">
    <img src="https://raw.githubusercontent.com/szl-holdings/szl-brand/4309f6fce89179331b0b3ed8c99494e76c5be256/kit/logos/orbit-v2/suite/szl-icon-32.svg" alt="SZL Holdings — Orbit v2" width="32" height="32" />
  </a>
</p>

**Control before action. Evidence after.**

[Product](https://a-11-oy.com) · [Proof](https://a11oy.net) · [GitHub organization](https://github.com/szl-holdings)
<!-- /szl:header -->

CI as witness. Each branch run of your workflow appends one hash-chained receipt to
`ci-witness.jsonl`: repository, commit, run id, measured JUnit counts, conclusion,
Python version, timestamp, chained to the previous run. Anyone can recompute the
chain offline. Regressions and fixes are detected from the linkage, not from a
dashboard colour. A red run is a witness event too.

This action wraps [`szl-ci-witness`](https://github.com/szl-holdings/szl-ci-witness)
(Python 3.11+, standard library only) and installs it at an exact, reviewed commit.

## Scope and data boundary

The excerpt documents CI workflow receipts, JUnit reports, and chain artifacts. It does not state whether the repository is non-clinical, whether PHI or patient data are excluded, or whether data are synthetic-only; these properties are UNKNOWN.

## Usage

## What this is NOT

- It is not a substitute for measured JUnit results; guessed counts and dashboard colours must not replace the JUnit report.
- It does not accept `conclusion: success` with a missing or failing JUnit report; the witness step fails intentionally.
- It does not accept a symlink as the JUnit file, and it reads the report with a 50 MB limit before artifact staging.
- It never overwrites an existing destination.
- It does not append a new record after an invalid predecessor; the predecessor fails closed first.

```yaml
name: tests
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  actions: read          # restore the previous chain artifact

concurrency:
  group: ci-witness-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: false

jobs:
  pytest:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-python@5fda3b95a4ea91299a34e894583c3862153e4b97 # v7.0.0
        with:
          python-version: "3.12"
      - run: pip install -e . pytest

      - name: Test
        id: test
        run: python -m pytest -q --junitxml=test-results.xml

      - name: Witness this run
        if: always()
        id: witness
        uses: szl-holdings/ci-witness-action@<40-char-sha>   # pin, then add '# v0.1.0'
        with:
          conclusion: ${{ steps.test.outcome }}
          junit-path: test-results.xml
          setup-python: "false"

      - name: Show chain state
        if: always()
        run: |
          echo "state=${{ steps.witness.outputs.state }} runs=${{ steps.witness.outputs.runs }}"
          echo "regressions=${{ steps.witness.outputs.regressions }} fixes=${{ steps.witness.outputs.fixes }}"
          echo "terminal=${{ steps.witness.outputs.terminal-hash }}"
```

Keep `if: always()` on the witness step so failures are recorded as well as successes.
Pass the real outcome of the test step. Never substitute a guessed count or a
dashboard colour for the JUnit report; `conclusion: success` with a missing or
failing JUnit report fails the witness step on purpose.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `conclusion` | required | `${{ steps.<test>.outcome }}` of your test step |
| `junit-path` | `test-results.xml` | JUnit XML to read measured counts from |
| `chain-path` | `ci-witness.jsonl` | receipt chain file |
| `stream` | `<workflow>:<ref>:python-<ver>` | one chain per stream |
| `python-version` | `3.12` | Python used to run the witness |
| `setup-python` | `true` | set `false` if Python is already set up |
| `witness-ref` | pinned commit | exact `szl-ci-witness` commit to install (40-char SHA only) |
| `token` | `github.token` | needs `actions: read` to restore the previous artifact |
| `retention-days` | `90` | artifact retention |
| `upload` | `true` | persist chain + report on branch runs |

`chain-path` is used for both predecessor restoration and the current append.
The uploaded artifact always contains `ci-witness.jsonl` at its root, plus
`test-results.xml` when the report exists. The JUnit file must be a regular,
non-symlink file and is read with a 50 MB limit before artifact staging;
missing reports remain permissible only under the witness's existing
non-success result rules. These stable archive names preserve
the pinned restore contract when working files have custom names or directories.
An existing destination is never overwritten, and an invalid predecessor still
fails closed before a new record can be appended.

## Outputs

`state` (`MEASURED`, `EPHEMERAL` on pull requests, or `INVALID`), `runs`, `green`, `red`,
`regressions` (JSON list of run ids), `fixes` (JSON list), `terminal-hash`, `artifact-name`,
plus the SCITT outputs below.

## SCITT action-receipt outputs

Each witnessed run is also projected into a JSON profile of IETF SCITT
AI-Agent Action Receipts
([draft-noa-scitt-ai-agent-receipt-01](https://datatracker.ietf.org/doc/draft-noa-scitt-ai-agent-receipt/),
Aug 2026, Standards Track) by the pinned `szl-ci-witness` commit, and the action
surfaces the local verdict:

- `scitt-verdict`: `SCITT_ACCEPT_DETAILS_ONLY` or a fail-closed `SCITT_HOLD:*` reason code
- `scitt-cti`: the receipt claim id (`<repo>#run=<id>#attempt=<n>`) when accepted
- `scitt-reason`: the verdict reason string

The verdict is local only: shape, payload digest and witness chain linkage are
recomputed; it is never trust, never a COSE signature, and never an appraisal
of the CI environment. Receipts stay **UNSIGNED_HONEST**. The default
`witness-ref` is pinned to `1b899f215552806d38376105f22a46aeff6bc4a2`, the
reviewed commit that carries the SCITT profile.

## Verify offline

```bash
pip install "szl-ci-witness @ git+https://github.com/szl-holdings/szl-ci-witness@1b899f215552806d38376105f22a46aeff6bc4a2"
python -m szl_ci_witness.witness verify  --chain ci-witness.jsonl   # linkage recompute
python -m szl_ci_witness.witness summary --chain ci-witness.jsonl   # runs, green/red, regressions, fixes
```

## Trust boundary (read before relying on it)

- GitHub artifact storage is retention-bounded, not a permanent independent witness.
  When the latest matching artifact is expired or the API fails, restoration fails
  closed and nothing is appended. Archive the terminal hash and the full chain outside
  the repository for independent continuity.
- An empty artifact inventory is labelled `GENESIS_OBSERVED_NO_ARTIFACTS`; it cannot
  prove that no artifacts were deleted. A fully rewritten and rehashed chain cannot be
  detected from that chain alone.
- Receipts are explicitly `UNSIGNED_HONEST`. GitHub origin checks do not turn them into
  cryptographic signatures or proof of production runtime health.
- Pull-request runs record an `EPHEMERAL` chain that is not persisted; only branch runs
  publish trusted history.
- The chain covers runs that reached the witness step. Cancelled or setup-failed runs
  leave no receipt; chain length is not proof that every revision was witnessed.

## Doctrine

Verify predecessors before appending; retain the preceding bytes. Failures are
recorded, never hidden. Timestamps are reported, never backfilled.

## License

Apache-2.0. Copyright 2026 SZL Holdings.

Estate on Hugging Face: models, datasets and Spaces are published under the [SZLHOLDINGS](https://huggingface.co/SZLHOLDINGS) org.
