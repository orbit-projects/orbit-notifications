# Orbit Notifications: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

## Release readiness

Before publishing, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Build and inspect both wheel and source distribution, confirming the public contract, license,
typing marker, and dependency metadata are present. Verify clean installation on the declared
CPython 3.11–3.14 range and keep the published dependency set provider neutral; this package must
not acquire a channel SDK, queue, Core dependency, or delivery store.

Review changes against the one-recipient async send contract. Confirm channel matching, bounded
plain-text fields, redacted representations, generic caller-facing failures, cancellation
propagation, and the `NotificationReceipt` meaning: adapter-reported provider acceptance, not
device receipt or human visibility. Keep `notification_id` documented as a correlation value, not
an idempotency guarantee. The capability does not retry, persist, queue, schedule, or resolve
consent/preferences. Do not imply those behaviors in API docs or release notes.

Review compatibility with provider adapters without importing their assumptions into the shared
contract. Each adapter owns provider SDKs, credentials, lifecycle, failure classification, and
idempotency support; ambiguous timeout behavior must be documented by that adapter. Check that
destinations, message bodies, and provider diagnostics remain excluded from representations and
caller-facing errors. Keep personal-data access, consent, retention, and logging policy at the
application/provider boundary.

Record deterministic fake-sender checks and hosted CI separately from provider validation. A live
provider check should name the provider, API/SDK version, account/environment, channel and response
cases exercised, timeout/ambiguous-result behavior, and any cost or delivery limitations. Fake
senders do not establish provider acceptance or recipient delivery; state unverified provider
behavior in release notes.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.
