# StockCutoff v2 — independent review and a versioned knowledge contract

StockCutoff is a read-only warehouse cycle-count reconciliation example. It proposes an adjustment for supervisor review, or holds for investigation. It never posts a stock adjustment. All data, cases and business rules are synthetic; receipts prove query integrity against a pinned image, not physical facts or posting authority.

## What improved

An independent Windows Antigravity review of the original contest submission at commit `a43c0b7e4114205602e8efcda2c776b3dee66b0d` found Windows SDK execution/isolation failures and extended the reconciliation logic. The original Windows evidence archive is preserved separately, without edits. We reproduced its original upstream baseline, revised checker and official receipt verification on Linux, then **created a versioned v2 knowledge pack**. The original v1 rule explicitly excluded partial receipts and transfers begun before the baseline; v2 documents these features, integer unit conversions, returns, explicit evidence flags and aligned multi-count records. The v1 pin and receipts remain available in the original entry; they are not represented as proof of the new rule scope.

| Synthetic suite | Original checker (Linux reproduced) | Improved checker + v2 rules (Linux) |
|---|---:|---:|
| Frozen 26-case development/evaluation suite | 9/26 (34.62%) | 26/26 (100%) |
| Separate 14-case post-change holdout | 8/14 (57.14%) | 14/14 (100%) |
| Original bounded arithmetic suite | 11/11 (30,342 bounded cases) | 11/11 (30,342 bounded cases) |
| Actual gated adversarial regression | Windows v1: 3/7 (shim failure) | Linux v2: 7/7 |

The 26 cases were used for improvement, so the perfect score is development-set evidence. The 14-case suite was written after changes by the same reviewing agent; it is a fresh synthetic follow-up, not independently blinded external validation. It does not establish real-world accuracy. On Linux, all 40 expected business outputs matched in actual Knolo-gated batch executions; the original pack was also independently rebuilt byte-identically. No claim that a receipt independently proves an inventory count.

## New trust anchors (contract v2)

- Pack SHA-256: `8bc8d0f17b80aa6e7ad416f73656eaa918d4c78db63df305e7c758a47d44f5ab`
- State root: `sha256-12d6315272a9ee900cc760899031941abafcf5ed7efbf3b588e4937cb2d0472a`
- Policy root: `sha256-f8a22a5f1cc3700af15056343ba8372c80927fe5c618bd69a9ffeb46608df336`
- Actual official receipts: `qr_529721dadfda45d6957164a2`, `qr_4532b564f76a405e9bc17a39`, `qr_dcb5e68e9e90496bab2fb40f`.
- Rebuilt a second time with a separate publisher and receiver: identical pack SHA-256, three fresh MCP query receipts verified and cited; old v1 evidence unchanged in historical repository.

## Reproduce locally

Node.js 24.24.0, Apache-2.0; pinned `@knolo/box@0.1.2`, `@knolo/cli@6.2.11`, `@knolo/mcp@0.2.4`.

```sh
sha256sum -c CHECKSUMS.sha256
npm ci --ignore-scripts --no-audit --no-fund
npm test
npm run verify
npm run test:gated
npm run test:policy
npm run rebuild
npm run demo
node benchmarks/runner.mjs --target . --suite benchmarks/independent-frozen/scenarios.json --gated --batch-gated --iters 500
node benchmarks/runner.mjs --target . --suite benchmarks/holdout-frozen/scenarios.json --gated --batch-gated --iters 500
```

For baseline comparison, extract `stockcutoff-verified-source.zip` from the original repository and run the same benchmark runner with that directory as `--target` (without `--gated` to compare arithmetic alone). Original benchmark hashes are unchanged: 26-case `847c749026e9d7ab3236f2785790018e647994e6a34e9fe8cdd273454f0ba7f7`, 14-case `7e3d40dba6b279d05280e432de41052af8d947d20a216c0bd3835844f2b87f15`.

Open `demo/out/shift-review-report.html` in a browser. The workbench processes five fictional cases, shows actual receipts, allows filtering and records a missing-receipt fail-closed demonstration. The HTML can be opened offline; browser interaction was not independently re-tested in this Linux environment because its standalone Chromium binary was unavailable. The demo generator ran successfully. The v2 rotation and tests were run on Linux; the Windows review tested the preceding checker and historical v1 trust anchors only. Do not claim Windows v2 was run.

## Limits

Explicit supplied evidence flags are not independently verified physical evidence. Integer conversions only; ambiguous returns or inconsistent counts remain HOLD. This demo has no live ERP integration and no customer information. The rules are author-defined synthetic guidance, not certified inventory/accounting standards. No claims about deployment, production throughput, user adoption or prize decisions.

Built and independently reviewed with AI coding assistance, under Morph / AndersonCeci's authorization for Apache-2.0 public contribution, as required by the challenge.
