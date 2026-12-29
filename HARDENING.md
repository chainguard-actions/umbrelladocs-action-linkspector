<!-- markdownlint-disable -->

# Hardening Report: UmbrellaDocs--action-linkspector/v1.6.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **UmbrellaDocs--action-linkspector/v1.6.0** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step writes `inputs.fail_level` to $GITHUB_ENV without stripping newlines first. The value reaches the script through the INPUT_FAIL_LEVEL env var, and line 84 runs `echo "INPUT_FAIL_LEVEL=${INPUT_FAIL_LEVEL}" >> "${GITHUB_ENV}"` with no `printf '%s' ... | tr -d '\n\r'` before it. A value that contains newlines can add any environment variable it wants (for example NODE_OPTIONS or LD_PRELOAD) to every later step. Fix: set `safe=$(printf '%s' "$INPUT_FAIL_LEVEL" | tr -d '\n\r')` and write `INPUT_FAIL_LEVEL=$safe` instead.

Locations:

- `action.yml:84`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, inputs.fail_level could inject extra environment variables, because its value was written to $GITHUB_ENV without removing newlines. The step now strips newline characters first (`safe=$(printf '%s' "$INPUT_FAIL_LEVEL" | tr -d '\n\r')`) and writes `INPUT_FAIL_LEVEL=${safe}`. The other two branches only write fixed values (`any` or `none`), so I left them as they were. This was a single edit; I didn't run anything to test it.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the 'Add cached reviewdog to PATH' step now strips newline and carriage-return characters from "$HOME/reviewdog-bin" before writing it to $GITHUB_PATH, and $GITHUB_PATH is now quoted. A HOME value with line breaks can no longer add extra PATH entries. For a normal HOME the step writes the same path as before. I haven't run the action to test it.

