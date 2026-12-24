# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Document local workspace installation because `orbit-notifications` is not available on public
  PyPI.
- Define a provider-neutral async contract for sending one bounded plain-text notification to one
  channel-specific target, with safe receipts and temporary/permanent error classes.
- Leave provider acceptance semantics, idempotency, retries, consent, preferences, persistence, and
  scheduling to adapters and applications; a receipt does not guarantee delivery or display.
