---
title: "DoneitP1/DepBisect"
owner: "DoneitP1"
name: "DepBisect"
fullName: "DoneitP1/DepBisect"
description: "Find dependency-update combinations that break your tests in reproducible clean Python environments."
sourceUrl: "https://github.com/DoneitP1/DepBisect"
stars: 253
forks: 19
language: "Python"
topics: ["debugging", "delta-debugging", "dependency-management", "developer-tools", "pytest", "python", "uv"]
license: "MIT"
homepage: "https://pypi.org/project/depbisect-cli/"
defaultBranch: "main"
snapshotDate: "2026-12-28"
pushedAt: "2026-12-27T22:05:24Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# DepBisect

**Find which Python dependency updates actually broke your tests.**

*图片：Tests*
*图片：License: MIT*
[*图片：PyPI*](https://pypi.org/project/depbisect-cli/)

A grouped dependency update changes six packages. CI breaks, but testing each
upgrade alone still passes. The culprit may be an interaction between packages.

DepBisect is an open-source Python CLI for dependency regression debugging.
It compares pinned dependency snapshots, creates an isolated virtual
environment per candidate, runs your own test command, and uses delta debugging
to find a locally minimal failing combination.

### See it work

Actual output from the included offline demo:

```text
Status: FOUND | probes: 8 | verified 1-minimal: True
Outcomes: PASS=5, FAIL=3, UNKNOWN=0
  dbdemo-alpha: 1.0 -> 2.0
  dbdemo-beta: 1.0 -> 2.0
```

Six package upgrades went in; two interacting upgrades came out. The other four
were not required to reproduce this particular failure.

- **Test-driven:** works with pytest or any command using the documented exit codes.
- **Repeatable:** fresh venvs, a trusted offline wheelhouse and JSON probe reports.
- **Lockfile-aware:** exact `name==version` pins and a deliberately restricted
  native `uv.lock` subset.
- **Evidence, not blame:** installation conflicts and timeouts are UNKNOWN,
  never counted as passing or as a demonstrated regression.

## Install from PyPI

```bash
python -m pip install depbisect-cli
depbisect --version
```

[PyPI package](https://pypi.org/project/depbisect-cli/) · GitHub releases

## Quick start: run the demo

Requires Python 3.10+ with pip/venv (Python 3.11+ for uv lockfiles).
Clone once; the demo then builds tiny local wheels without downloading packages.

```bash
git clone https://github.com/DoneitP1/DepBisect.git
cd DepBisect
python demo/make_wheels.py
python -m depbisect diff demo/good.txt demo/bad.txt
python -m depbisect bisect demo/good.txt demo/bad.txt --project demo/project --wheelhouse demo/wheelhouse --execute --test python test_regression.py
```

For the installed CLI, run `python -m pip install .` from this repository,
then use `depbisect` instead of `python -m depbisect`. The distribution name
is `depbisect-cli`; the installed command and importable module remain
`depbisect`. See release notes for changes.

See local test results · See GitHub CI · Native uv.lock support

## When to use DepBisect

- A grouped Dependabot or Renovate update breaks a test suite, and several
  dependency versions changed together.
- Your application passes with an older lockfile and fails with a newer one.
- You need a small, reproducible candidate set before reporting an upstream bug.

Unlike `git bisect`, which usually searches project commits, DepBisect varies
the package versions while keeping a selected copy of your project fixed.
It is not a dependency resolver, vulnerability scanner or security sandbox.

## Real project

Supply two complete, platform-specific snapshots in exact `name==version`
format. Comments are supported; ranges, URL installs, markers, extras,
recursive includes and hashes are rejected in flat snapshots. Export pinned
dependencies for the same Python version and OS from your two environments
(or use the native uv.lock subset below). A snapshot is the
full dependency closure, excluding the separately provided test tooling
bootstrap; incomplete pins may produce UNKNOWN.

```bash
python -m depbisect diff good.txt bad.txt
python -m depbisect bisect good.txt bad.txt --project ./my-test-project --wheelhouse ./trusted-wheels --execute --test python -- -m pytest -q
```

For both `bisect` and `probe`, pip reads `--wheelhouse` from its original path.
If that directory is inside `--project`, each temporary project copy skips
just that subtree. Other directories with the same name are copied as usual.
An external wheelhouse or one equal to the project root leaves the normal
copy rules unchanged. Use a separate subdirectory to avoid copying wheels
stored at the project root.

Include pytest itself in your snapshots if needed. The tested command receives
exit code semantics: **0 pass, 1 regression, anything else unknown**. Adapt
test commands to that convention. Avoid commands that return 1 for setup
errors unrelated to the regression.

You can opt into network-backed package installation with `--allow-index`;
default installation is offline and only prebuilt wheels are accepted.
`--json` emits trials, result, source snapshot SHA-256 hashes, package counts,
PASS/FAIL/UNKNOWN totals, grouped unknown reasons and an actionable next step. Set
`--budget` for maximum actual probe executions (default 64) and `--timeout` per
subprocess (default 120 seconds).

Each trial records the elapsed time for one fresh probe, including environment
setup, installation, dependency checks and the test command. In `--json`,
`trials[].duration_seconds` and `summary.total_probe_seconds` are numeric seconds.
The total includes individual PASS, FAIL and UNKNOWN probes (not candidate-group outcomes). Cache hits and candidates
skipped for lack of budget add no trials or time.

### Check repeated trials for flaky tests

Use `bisect --repeats N` (default 1) to run each unique candidate in N
fresh environments, including the known-good and known-bad snapshots.
Only unanimous PASS or unanimous FAIL establishes that candidate outcome.
Mixed results and any UNKNOWN observation produce aggregate UNKNOWN.
`--budget` counts actual executions, not groups: if fewer than N executions
remain, the entire new group is skipped (UNKNOWN), and no partial group
can certify a result. Cached groups cost no additional executions.
For example, `--repeats 3 --budget 60` permits at most 20 unique candidates.
Use `--progress` to see each actual attempt; `--json` keeps the individual
`trials` and adds `repeated_candidates` with aggregate `outcome` and
zero-based `trial_indices`, plus `summary.repeats` and `remaining_budget`.
This is a consistency check, not statistical proof that a test is stable.
The single-snapshot `probe` command still runs exactly once.

Add `--progress` to `bisect` to see each probe start and finish on stderr.
Each line shows the probe number, budget and candidate size. The completion
line includes the outcome and reason. Cache hits stay silent, and `--json`
still writes a single report to stdout.

## Export a failing candidate (v0.3)

Save the exact candidate package pins for reproducing the failure outside the
search, instead of manually combining the reported changes with the baseline:

```bash
python -m depbisect bisect demo/good.txt demo/bad.txt --project demo/project --wheelhouse demo/wheelhouse --execute --write-candidate failing.txt --test python test_regression.py
python -m depbisect diff demo/good.txt failing.txt
```

The output is a sorted, complete flat name/version snapshot of the observed
failing candidate, including additions and removals. FOUND means it is verified
1-minimal under the test oracle; PARTIAL means it failed but minimality remains
unverified (the command still exits 2). If the boundary conditions fail, no
file is created. Existing files are never overwritten; choose a new path in
an existing directory. When used with `--json`, the report adds a
`candidate_export` object describing whether the export was written and its
minimality status. An exported uv candidate is a flat pin projection, not a
hash-verified uv.lock. Reproduce it using the same trusted wheelhouse and test
environment.

### Replay one exact snapshot

Use `probe` to recheck an exported candidate without running the reduction
search again. It creates a single fresh environment using the same runner
and package/dependency validation as `bisect`.

```bash
python -m depbisect probe failing.txt --project demo/project --wheelhouse demo/wheelhouse --execute --test python test_regression.py
```

With `--json`, the report includes the single outcome, reason, elapsed
seconds, original snapshot SHA-256 and runtime context. The exit code
is **0 for PASS, 1 for FAIL, or 2 for UNKNOWN or usage error**. A FAIL is one
observed test failure, not evidence of 1-minimality or causation. Use
`bisect` to isolate changes and verify minimality. The same supported flat and
uv snapshot limits apply. For a flat snapshot named `.lock` or uv content
with another suffix, select the parser using `--input-format flat` or
`--input-format uv`, respectively. Installation is offline unless `--allow-index`
is explicitly provided; the `--execute` opt-in remains required.

## Native uv.lock support (v0.2)

For a supported uv lock, name it `uv.lock` or another filename ending in `.lock`.
No conversion is needed.

```bash
python -m depbisect diff tests/fixtures/good.uv.lock tests/fixtures/bad.uv.lock
python -m depbisect bisect old.uv.lock new.uv.lock --project ./my-test-project --wheelhouse ./trusted-wheels --execute --test python -- -m pytest -q
```

Both `diff` and `bisect` accept `--input-format {auto,flat,uv}`. The default
`auto` detects each snapshot by filename: `.lock` is uv (case-insensitive), and
other suffixes are flat pins. When both input files use a different naming
convention, choose the parser explicitly without renaming the files:

```bash
# Exact name==version pins with a .lock suffix.
python -m depbisect diff good-requirements.lock bad-requirements.lock --input-format flat
# uv lock contents saved with a .txt suffix.
python -m depbisect diff good-uv.txt bad-uv.txt --input-format uv
```

An explicit choice applies to both snapshots, regardless of their suffixes.
Invalid input is an error, not a fallback to the other parser. Use `auto` for
mixed-format comparisons; the restriction on mixed-format bisect still applies.

Use `diff --detailed` to see which changes affect the project's own dependencies.

```bash
python -m depbisect diff old.uv.lock new.uv.lock --detailed --json
```

A dependency listed by the virtual root is `direct`, even if another package
also depends on it. Other reachable packages are `transitive`. A missing pin
is `absent`. With two uv locks, the detailed diff also shows changes of role
at the same version, for example `helper: 2 -> 2 [transitive -> direct]`.
Flat pins have an `unknown` role, so a comparison involving a flat file only
reports pin changes. Detailed JSON adds `before_role` and `after_role` to
each change. Without `--detailed`, the output stays the same.

The parser accepts uv lock version 1, revisions 0–5, for a **single virtual root
project** using the public PyPI registry. It requires a complete reachable
dependency graph, one exact version per package, universal Python wheels
(`py3-none-any` or `py2.py3-none-any`), and a simple Python lower bound
(`>=3.11`, optionally with an upper bound, e.g. `>=3.11,<3.14`).
The virtual root is excluded from the package pins. The project directory is
copied for testing rather than installed automatically.

**Deliberate limits:** platform-specific/native wheels, environment or resolution
markers, extras, dependency groups, editable/workspace packages, alternative
indexes, git/local/URL sources, and unknown lock features are rejected instead
of guessed. Export a flat platform-specific dependency closure in these cases.
Use the same project and Python range for both locks; mixed formats can be
compared with `diff` but cannot be executed by `bisect`. Running Python must
satisfy the lock range.

This is a **name/version projection**, not `uv sync`: uv artifact hashes, source
URLs, and wheel selection are not enforced during installation. Use a trusted
wheelhouse containing the expected artifacts. The lock parser never downloads
or executes its URLs. An installer error or incompatible combination is UNKNOWN,
not evidence that a package caused a regression.

### Reproduce a real-package behavior change

The checked-in fixtures are uv 0.13.15 lockfiles generated from public PyPI
metadata for certifi 2025.8.3 and idna 3.10 / 3.11. This example demonstrates a
version-specific exception contract on Python 3.12, **not an upstream bug claim**.
Download the public wheel artifacts first, then run the bisect entirely offline:

```bash
python -m pip download --only-binary=:all: --no-deps -d wheelhouse certifi==2025.8.3 idna==3.10
python -m pip download --only-binary=:all: --no-deps -d wheelhouse idna==3.11
python -m depbisect bisect tests/fixtures/good.uv.lock tests/fixtures/bad.uv.lock --project demo/uv-project --wheelhouse wheelhouse --execute --test python test_contract.py
```

This should isolate the idna change on Python 3.12. Unicode version behavior
can differ on other interpreters. The offline synthetic demo remains the
portable deterministic smoke test.

## What the result means

- FOUND: observed a failing subset and every one-change removal passed;
  **1-minimal under this test oracle**, not globally minimal or proof of blame.
- PARTIAL: a smaller failing set may exist; budget or unknown outcomes prevented
  verifying 1-minimality. No unknown result is treated as passing.
- BASELINE_NOT_PASSING / REGRESSION_NOT_REPRODUCED / NO_CHANGES: the boundary
  conditions for reliable isolation were not met.

For a PARTIAL result, the text report lists which single removals could not
be verified. In JSON, `unknown_removals` names changes whose removal was
probed and returned UNKNOWN. `budget_skipped_removals` names changes whose
removal could not be tested within the budget. For example, `["a"]` means
the check **without** the change to `a`. Both arrays refer only to the final
candidate. Skipped checks never contribute to the trial count or outcome totals.

Exit 0 means FOUND (or successful diff); exit 2 means other bisect statuses
or usage error. Installation failures, dependency conflicts, subprocess
timeouts and other test exit codes are UNKNOWN.

## Safety

Only run **trusted test code and wheels**. This CLI requires `--execute`
and never invokes a shell implicitly. Each candidate gets a fresh venv,
temporary copied project (common private/build files and symlinks excluded),
temporary home directory, minimized subprocess environment and no implicit
pip index access. It does not modify the original checkout or write to GitHub.
These controls are **not a security sandbox**: code could still access your
host/network. Use a dedicated container or disposable VM for untrusted
packages; do not rely on the filename exclusions to sanitize a project.
Raw subprocess output is deliberately not saved or printed. Timeouts
apply per subprocess, not to total runtime or arbitrary descendants;
run trust-bound workloads.

## Development

```bash
python -m unittest discover -s tests -v
```

Next steps include environment-aware lock resolution, stronger artifact hash
verification, repeat/flakiness detection, resumable caches and container execution.

### Runtime context in bisect reports

`bisect --json` includes a `runtime` object alongside `inputs`. Compare
`depbisect_version`, `python_version`, `python_implementation`, `os` and
`architecture` when identical snapshots give different results. The
`index_mode` field is `offline` by default or `allow-index` when explicitly
enabled. It describes permission to use the index, not whether a download occurred.
