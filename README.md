# VaaSTermsReceipt

Consensus Validator Service Disclosures: a reusable GenLayer Intelligent Contract
that compares service terms, marketing disclosures and four explicit user requirements.
It is not a staking product, escrow, provider certification or investment recommendation.

## Workflow

1. Obtain complete, stable UTF-8 terms and marketing documents. Compute each raw
   response body's SHA-256 before registration. Pin immutable/static documents;
   a mutable page is checked only against the exact pinned version, never silently updated.
2. `register_request(provider_label, terms_url, terms_sha256, marketing_url,
   marketing_sha256, requirements_json, expires_at, parent_id)` returns a unique `vtr_*` ID.
   Requirements have exactly four nonempty keys: `fees`, `exit`, `slashing`, `operations`.
   `parent_id` is empty for a new request; only its owner can link a revision.
3. The requester calls `assess_request(request_id)`. Validators independently GET
   both documents, compare raw body commitments, assess all four disclosures, and
   compare the entire canonical result including source contents, hashes and quotations.
4. A successful assessment returns a `vrc_*` ID. Read that receipt, and the request's
   `receipt_id`, after successful consensus finality. Never read a global latest ID.
5. Original contexts and receipts stay immutable. Register a linked new request to
   change sources, retry an inconclusive assessment or compare revised requirements.
   An expired/abandoned request holds no assets and needs no refund/recovery transaction.

`consistent` requires all four findings to meet the requirements. Any explicit
conflict yields `conflict`; missing evidence, HTTP failures, changed pins, oversize
documents or malformed model output produce `inconclusive`. Disagreement among
validators can prevent the transaction from reaching consensus; it is NOT converted
into an approved receipt. Such a failed transaction leaves the registered request
available to retry before expiry; the network may still charge transaction fees.

## Trust Model And Limits

- Sources are selected by the requester. HTTPS retrieval and hash binding establish
  the fetched document version, not the provider's identity, official endorsement,
  DNS ownership, completeness of off-page terms or real service performance.
- The two documents are NOT claimed to be independent sources. They may belong to
  the same provider or be archived public snapshots. Canonical URL hostnames are
  recorded; no registrable-domain independence test is advertised.
- Only public ASCII DNS HTTPS URLs without credentials, explicit ports, query or
  fragment are accepted. This limits ambiguous authorities; it is not a DNS/IP
  firewall. The GenLayer web service must enforce its own network/redirect policy.
- Bodies must be HTTP 200, valid UTF-8 and 40-24,000 bytes each. No page is truncated
  and labeled complete. JavaScript-only or unstable HTML should be archived as
  versioned plain text first; caller-published archives remain caller assertions.
- SHA-256 covers exact bytes, including whitespace. Independently read snapshots
  that vary will not yield false agreement. Exact quotation comparison may also
  reduce consensus liveness; failure is safe, not evidence of a provider's wrongdoing.
- Every non-unknown finding requires verbatim quotations from both documents.
  Membership is checked in code; semantic relevance is assessed by independent LLMs.
  Prompt injection and shared model error remain risks; this is not legal adjudication.
- No funds, staking, delegation, transfer, wallet permission or authorization execution
  are implemented. Disclosure consistency is not provider safety or profitability.

## Tests

Python 3.12+ on Linux (WSL is supported):

```sh
python -m pip install -r requirements-dev.txt
python -m pytest tests/test_direct.py -v
```

The tests use official `gltest.direct` to execute the submitted Python contract with
mocked external web/LLM responses. They test real contract methods and validator
callbacks, not text markers. They do not replace GenVM lint or live multi-validator
Studio transactions. Live deployment evidence is recorded only after verified.

Public CI: [40 passing Direct Mode tests](https://github.com/klopp78/vaastermsreceipt-genlayer/actions/runs/46022836183)
on source commit `d9d1b378fd7070b34893860fb62f6dd189fc1d2f`.
GenVM AST lint passed (3 checks). Full SDK semantic validation is not claimed:
the installed linter's downloaded artifact bundle lacks the pinned v0.4 runner.
`examples/demo-inputs.json` provides commit-pinned public demonstration sources
and raw-byte hashes; replace its null expiry with a fresh network-based value.
These fixtures demonstrate the primitive, not verification of a real provider.

## Studio

Source: `contracts/vaas_terms_receipt.py`. GenVM v0.4 runner is pinned on line 1.
Use supported GenLayer clients and fee estimates for writes. Confirm chain ID,
FINALIZED status, execution result and record readback. The constructor has no arguments.
Deployment address and live evidence: not yet deployed.
See `deployments/status.json` for the explicit current verification state.
