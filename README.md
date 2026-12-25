# StockCutoff — independently review an inventory count before proposing an adjustment

## Update (25 December): StockCutoff v2 — independently reproduced and repinned

The original Lane 3 submission and v1 evidence below remain unchanged. The Windows review found a real cross-platform execution issue and new warehouse scenarios; both before/after results were independently reproduced on Linux. The extended checker is now backed by an explicitly versioned v2 rule contract, fresh Knolo MCP query receipts, and a new byte pin rather than reusing v1 rules for features they excluded.

| Evaluation | Original | V2 |
|---|---:|---:|
| 26-case synthetic development/evaluation suite | 9/26 (34.62%) | 26/26 (100%) |
| 14-case synthetic post-change holdout | 8/14 (57.14%) | 14/14 (100%) |
| Original bounded unit suite | 11/11 | 11/11 |

All 40 expected outputs matched with actual V2 Knolo-gated batch verification on Linux. Three rule receipts were verified and cited; the V2 pack reproduced byte-identically from a fresh publisher-to-receiver build. This is synthetic evaluation, not a claim of real-world accuracy or externally blind validation.

- [V2 complete source, knowledge image, receipts, reproduction scripts and results](StockCutoff-V2-verified-source.zip)
- [V2 results, exact pins, limitations and commands](STOCKCUTOFF-V2-RESULTS.md)
- [Offline operator workbench](StockCutoff-V2-operator-workbench.html) (download and open locally)
- [Original Windows independent review evidence, unchanged](StockCutoff-Windows-independent-review.zip)

The following historical sections describe the original V1 submission.


Lane 3 entry for the [Knolo challenge #294](https://github.com/HiveForensics-AI/knolo-core/issues/294).
Original synthetic demonstration; Apache-2.0.

## Why this matters

A technician counts 90 cable spares at 10:00. The opening ledger had 100, and
a completed issue removed 10 before counting. A later reception adds 20, so the
review-time ledger says 110. Comparing the count of 90 directly to 110 would
propose an incorrect minus-20 adjustment. The count must be aligned to the actual
physical movement sequence. An inventory agent can retrieve and cite that rule,
while a separate checker computes the correction from supplied, explicit inputs.

StockCutoff has three original rule cards in a portable Knolo knowledge image:
- SC-01 — align count and journal boundaries; later movements are not variance.
- SC-02 — dispatch and arrival represent distinct custody events; in-transit
  stock is not attributed to the destination prematurely.
- SC-03 — distinguish no correction, candidate adjustment for human review,
  and a blocking ambiguity. No stock is changed.

The CLI checker only reads a JSON case and prints a result. It never connects to
an ERP, changes inventory, uses a model, or sends data. The receipt verifies that
a specific rule query replays against the pinned image; it does **not** prove
the underlying physical count, journal completeness, or business claim.
Independent executable tests evaluate arithmetic and conservative hold decisions.

## Download and reproduce

Download [stockcutoff-source.zip](stockcutoff-source.zip) and extract into an empty directory. The archive contains the complete source tree, test fixtures, original rule cards, pinned image, lockfile and real receipt evidence. Run the commands below in the extracted directory. The standalone `.v5` and JSON files in this repository duplicate the corresponding archive evidence for convenient review.

## Try the example

Node 24 recommended. No dependencies are needed for the inventory arithmetic.
```sh
node check.mjs source/aligned.json
node check.mjs source/missing.json
node check.mjs source/transit.json
node check.mjs source/mismatch.json  # HOLD; exit 1
node --test test.mjs
```

| Case | Decision | Count-time variance | Review-time quantity |
|---|---|---:|---:|
| aligned | NO_CORRECTION | 0 | 110 |
| missing | REVIEW_CORRECTION | -2 | 108 |
| transit | NO_CORRECTION | 0 | 110; 10 in transit |
| arrived | NO_CORRECTION | 0 | 90; transit cleared |
| mismatch | HOLD | — | — |
| gap / unknown / duplicate / wrongUnit | HOLD | — | — |

## Verify the submitted image and receipts

Install the challenge's explicitly named versions locally using the lockfile.
No lifecycle scripts. After dependency installation, all commands are offline.
```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test
npm run verify
./node_modules/.bin/knolo receipt verify evidence/cutoff.receipt.json --pack evidence/skills.v5
./node_modules/.bin/knolo receipt cite evidence/cutoff.receipt.json --pack evidence/skills.v5
```

The shipped image SHA-256 is
`d909e54bc8fd0a0f0f46ce9044eda8d6d2721b87fdaea9ab815d4919e8a626c5`.
State root:
`sha256-697b7af7df6122eb0a2b98320f5bef32aeb675e350bb4c451bca7f659a65ea22`.

Actual source-backed results in evidence/:
- cutoff.verify.json, transfer.verify.json and review.verify.json:
  `ok=true`, `decision=allow`, `integrity=record-and-replay`, caller redacted.
- the matching .cite.json files are verified-answer pointers.
- the matching .search.json files contain observed first hits and receipt IDs.
- test-results.txt records 11 passing tests including 30,342 bounded cases.
- verification-results.txt records all three verified queries, six cross-topic
  receipt swaps rejected by the application, and a tampered image rejected by Knolo.
- export-report.json is official export output with only its absolute local
  path shortened to the image filename for distribution.

To run a fresh builder-to-receiver smoke locally (not rebuild the submitted
evidence), use `bash rebuild.sh`. This requires Bash. The script uses isolated
temporary publisher and receiver homes and mounts a copied image with its exact
pin. It queries via MCP stdio, validates first hits and the retrieved object,
exports portable redacted receipts, verifies/cites them, and checks topic binding.
A rebuild may yield different byte pins or receipt IDs; verify each new image with
the receipts generated for that exact image. Existing evidence is not overwritten.

## Boundaries

The synthetic contract assumes a complete ordered journal, known count boundary,
one exact SKU/bin/unit, whole nonnegative quantities, and one complete dispatch
and receipt per transfer ID. No partial receipts, unit conversions, uncertain
physical posting order, unobserved movements or transfer dispatches before the
baseline are inferred. A HOLD response never supplies a correction. A
REVIEW_CORRECTION is advice to an authorized inventory operator, not permission
to post a transaction. This is an operational example, not an accounting or
inventory audit standard.

No private data, session logs, customer records, secrets, private memory or
transcripts are included. 

## Technical references

- [Challenge issue](https://github.com/HiveForensics-AI/knolo-core/issues/294)
- [Share and mount guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md)
- [Portable receipt guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md)

All three source rule cards, fictional data and checker were authored specifically
for this example, not copied from a competitor or third party. Knolo dependencies
retain their own licenses.

## Optional evidence-gated inventory checker

Download [stockcutoff-verified-source.zip](stockcutoff-verified-source.zip) for the complete runnable extension and unchanged original receipt evidence.


The original checker and its sample receipts are independently useful, but a host
must not mistake a verified receipt for permission to apply an adjustment.
This extension connects the two workflows with an explicit fail-closed boundary:

```sh
node verified-check.mjs source/missing.json
node verified-check.mjs source/mismatch.json   # HOLD, exit 1
node --test gated.test.mjs
bash policy-regression.sh
```

The wrapper uses the exact published CLI to verify and cite **all three** rule
receipts. It snapshots the pack and receipts into a private temporary directory,
checks the independently reviewed, compiled-in image byte digest, state root,
policy root, receipt principal, query plan and authorized first-hit object for
each rule, and refuses a correction when any check fails. The exported JSON
contains the byte SHA-256 of the supplied case file and the three actual
receipt/citation pairs. Untrusted `*.search.json`, `pins.json` and
`*.verify.json` files do not influence that decision. The verifier does not
require the recipient to mount a pack or access any service.

A valid receipt for SC-03 supplied in place of SC-01 fails the rule binding even
if auxiliary metadata is rewritten. A missing receipt, altered policy root or
modified image fails closed. Verified rule evidence cannot override a malformed
or inconsistent business case. A different case may legitimately produce a new
result but must have its own case digest. The genuine mount-policy negative test
shows the published CLI rejects unrelated policy roots before creating a mount.

The case digest is a local integrity reference, not a digital signature or a
receipt-backed proof of the reconciliation. In particular, the receipt principal
`box:reader` authorizes knowledge reading, **not** the identity of the current
operator or the authority to post a transaction. Redaction hides the original
caller. Explicitly review new pack, policy and rule pins in code before upgrading
this demonstration; do not learn a trust anchor from the incoming receipt.
The original v5 image, pins and all three receipts are unchanged.

Actual output: `evidence/gated-missing.json` (verified advisory recommendation
-2, candidate 108), `evidence/gated-test-results.txt` (seven passing adversarial
regressions) and `evidence/policy-regression.txt` (mount refused, exit 1).
