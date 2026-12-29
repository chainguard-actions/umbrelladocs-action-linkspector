<!-- markdownlint-disable -->

# Hardening Report: UmbrellaDocs--action-linkspector/v1.6.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **UmbrellaDocs--action-linkspector/v1.6.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step writes the user-supplied input `inputs.fail_level` (passed in through the env var INPUT_FAIL_LEVEL) to $GITHUB_ENV with `echo "INPUT_FAIL_LEVEL=${INPUT_FAIL_LEVEL}" >> "${GITHUB_ENV}"`. Nothing strips newlines first, so a value containing a newline can add arbitrary environment variables. Fix: run `safe=$(printf '%s' "$INPUT_FAIL_LEVEL" | tr -d '\n\r')` before the write and write `$safe` instead.

Locations:

- `action.yml:88`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, inputs.fail_level now has carriage returns and newlines stripped (tr -d '\n\r') before it is written to $GITHUB_ENV.

