# Moonshot Vendor Live-Test Pruning Design

## Status

Approved in conversation on 2026-07-10.

## Context

`tests/ai/vendors/moonshot/` currently contains six live-test examples. They no
longer represent six useful, runnable Moonshot Platform checks:

- Three Anthropic Messages examples are permanently skipped because that route
  was archived from the built-in curated catalog.
- `test_custom_base_url_openai_live.py` fails when an inherited, non-empty
  `MOONSHOT_API_KEY` is rejected. It also sets the override to the same URL used
  by the built-in Moonshot endpoint and prints the URL without asserting which
  URL reached the client, so it does not provide meaningful custom-base-URL
  verification.
- The OpenAI complete and stream examples still represent valid Moonshot
  Platform routes and should remain.
- The Makefile contains a target for a nonexistent
  `test_kimi_openai_tools_live.py` file, plus targets for the obsolete examples.

The separate built-in Kimi Code route has already been verified with a real
request as `kimi-code:kimi-code-anthropic:kimi-for-coding`. This cleanup does
not need to rewrite Moonshot Platform tests into Kimi Code tests.

## Goals

- Remove permanently skipped or misleading Moonshot vendor live examples.
- Remove stale Makefile entry points that cannot provide a valid check.
- Preserve the two valid Moonshot OpenAI Platform live examples.
- Leave the product catalog, provider implementation, and Kimi Code examples
  unchanged.

## Non-goals

- Adding a new `tests/ai/vendors/kimi_code/` suite.
- Changing how live tests handle rejected credentials.
- Changing the default pytest marker selection.
- Refactoring `reset_api_providers` or adding new custom-base-URL behavior.
- Modifying unrelated coding or harness work already present in the worktree.

## Proposed Changes

Delete these four files:

- `tests/ai/vendors/moonshot/test_kimi_anthropic_complete_live.py`
- `tests/ai/vendors/moonshot/test_kimi_anthropic_stream_live.py`
- `tests/ai/vendors/moonshot/test_kimi_anthropic_tools_live.py`
- `tests/ai/vendors/moonshot/test_custom_base_url_openai_live.py`

Keep these two files:

- `tests/ai/vendors/moonshot/test_kimi_openai_complete_live.py`
- `tests/ai/vendors/moonshot/test_kimi_openai_stream_live.py`

Remove the following Makefile targets and their `.PHONY` entries:

- `vendor-ai-moonshot-anthropic-complete`
- `vendor-ai-moonshot-anthropic-stream`
- `vendor-ai-moonshot-anthropic-tools`
- `vendor-ai-moonshot-openai-tools`
- `vendor-ai-moonshot-custom-base-url-openai`

Keep the Moonshot OpenAI complete and stream targets.

Before editing, search the repository for references to every deleted path and
target. Remove only direct stale references; do not broaden the change into a
documentation or catalog migration.

## Error Handling and Test Semantics

The retained live examples keep their current behavior:

- no `MOONSHOT_API_KEY`: skip at collection;
- rejected non-empty credentials: skip after `AIAuthenticationError`;
- other provider or protocol failures: fail.

This design intentionally does not resolve the broader policy question of
whether an explicitly configured but rejected live credential should fail.

## Verification

After the deletion:

1. Confirm no deleted filename or removed Makefile target remains referenced.
2. Run Ruff against the retained Moonshot vendor tests.
3. Run `tests/ai/vendors/moonshot` and inspect skip/failure reasons.
4. Run the full test suite with `uv run pytest tests -q`.
5. Run `git diff --check` and inspect the final scoped diff.

No success claim is valid unless these commands complete with fresh evidence.

## Risks and Mitigations

- **Loss of a custom-base-URL live check:** the removed test does not assert the
  effective client URL and uses the catalog's existing Moonshot URL. Removing
  it does not discard a meaningful assertion. A proper offline unit test can be
  designed separately if this API requires direct coverage.
- **Loss of Moonshot Platform coverage:** the valid OpenAI complete and stream
  checks remain.
- **Accidental overlap with concurrent work:** stage and commit only this design
  document during the design phase, and later edit only the four named files and
  Makefile entries.
