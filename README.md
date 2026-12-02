# Shopify upgrade evidence — EchoEmpire

A focused, free engineering example for Shopify app agencies: does our draft-order warning selection survive the Admin GraphQL2026-10 upgrade?

[Rendered worked example](https://echoempire-shopify-preflight.pages.dev/shopify-preflight/examples/pricerule-2026-10/?src=github-shopify-upgrade-evidence-v1) · [Free offline preflight](https://echoempire-shopify-preflight.pages.dev/shopify-preflight/?src=github-shopify-upgrade-evidence-v1)

## The documented change

Shopify's [June23,2026 notice](https://shopify.dev/changelog/posts/remove-pricerule-from-draft-order-discount-warning) removes `DraftOrderDiscountNotAppliedWarning.priceRule` in2026-10. Use `discountTitle` and `discountCode` on the warning instead. See the exact authored operations in [before.graphql](operations/before.graphql) and [after.graphql](operations/after.graphql). Nothing here executes a mutation or contacts a store.

The legacy operation validates against the requested2026-07 documentation capture with a deprecation warning. It fails against the requested2026-10 capture because `priceRule` is absent. The replacement validates against both captured schemas. That answers a field-validation question; it does not establish equivalent discount behavior.

## Reproduce the existing checked example

Use Linux/Python3.12. Download the two immutable artifacts below into a fresh directory. All network calls download public artifacts, not store data. Then install the hash-pinned bundled wheel offline:

```sh
curl -fLO https://echoempire-shopify-preflight.pages.dev/shopify-preflight/downloads/echoempire-preflight-0.1.0-preview.tar.gz
curl -fLO https://echoempire-shopify-preflight.pages.dev/shopify-preflight/examples/pricerule-2026-10/shopify-pricerule-example.zip
printf '%s  %s\n' 105f6a65f58ed1e17301ebcbf65939434b7f3e1ca4f2203492ed149b9a9ac937 echoempire-preflight-0.1.0-preview.tar.gz | sha256sum -c -
printf '%s  %s\n' a9966a7d2021425052779c13eede78264bb2aeff98c639849d92c0df7a6b1d2f shopify-pricerule-example.zip | sha256sum -c -
tar -xzf echoempire-preflight-0.1.0-preview.tar.gz
unzip shopify-pricerule-example.zip
cd echoempire-preflight
python3 -m venv .venv
.venv/bin/python -m pip install --no-index --find-links wheels --require-hashes -r requirements.lock
.venv/bin/python -I -B preflight.py ../shopify-pricerule-example/manifest.json report-pricerule.json
# Expected exit2: unknown readiness, two operations assessed.
.venv/bin/python -I -B verify_report.py ../shopify-pricerule-example/manifest.json report-pricerule.json
# Expected exit1: independent gate rejects unknown served-version evidence.
```

The full captures, original report, inventory and checksums are in the example ZIP. Do not change unknown to ready to make the gate pass. A fresh output filename is required. A report checker rejecting unknown provenance is an expected limitation, not a failed migration repair.

## Provenance and coverage

[evidence/provenance.json](evidence/provenance.json) records exact schema SHA-256 hashes, official proxy URLs, requested versions, retrieval timestamps, authentication:none and actually served versions:null. The captures were retrieved December1,2026. No served-version header was supplied. They are public documentation schemas, not authenticated production/store schemas. [Report excerpt](evidence/report-excerpt.json) retains exact per-version validation and deprecation findings.

Exactly two authored operations in one demonstration app are covered. No customer code, deployed operation inventory, credentials, private receipts or local Foundry records are included. Source and target schemas are full official-proxy captures in the verified ZIP, not invented SDL. graphql-core3.2.14 is the pinned supported runtime; this is not3.3.2 compatibility certification.

Not checked: runtime authorization, real mutation inputs/responses, discount behavior, performance, business correctness, complete app discovery, every breaking change or upgrade safety. No customer results, time savings, agency counts or market validation are claimed.

## Optional aggregate feedback

[Consented completion/blocker form](https://echoempire-shopify-preflight.pages.dev/shopify-preflight/completion?src=github-shopify-upgrade-evidence-v1). Keep all code, schemas and credentials local. The fixed source label `github-shopify-upgrade-evidence-v1` accompanies an optional submission in private provenance. It is self-reported navigation, not independent referral or human verification. No submission is an unknown outcome.

The host records bounded daily aggregate page/archive requests, fixed source/referral buckets and declared owner/suspected-bot buckets. No application IP, cookie, visitor-ID or raw-referrer retention. Raw requests are not unique people, completed downloads or assessments. Owner probes are excluded where marked; unmarked owners/bots can remain unclassified. This repository itself uses GitHub's normal hosting behavior.
