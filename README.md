# roidnet-workflows-selftest

Self-test for the shared release workflow guards. No app code.

## What it tests

`guard-revenuecat-key.yml` runs the guard the release preflight runs, for the
cases it has to answer: a valid secret, a key built into the app, no key at all,
and a key of the wrong shape. It checks out
`RoidNet-Ai/roidnet-workflows/.github/scripts/check_revenuecat_key.sh` and
asserts the exit code and the `use_define` output for each case.

It replaces two workflows that called the whole release workflow and could never
pass: with no key the preflight refused correctly and the wrapper counted that
refusal as a failure, and with `key_in_build: true` the release went on to build
an Android app this repo does not have.

A full Android release is not tested here and cannot be: it needs a real app with
its signing prerequisites.
