---
id: "FND-031032"
type: "finding"
title: "bdk-dev callers pass (message, signature) in the right order to p521::verify and PublicKey::verify"
summary: "In shrincsnet/bdk-dev, despite the reversed parameter order between PublicKey::verify(message, signature) and free verify(pk, signature, message) in crates/p521/src/lib.rs (L126-130), all callers in src/p2mr/mod.rs (L553) and crates/p521/tests/vectors.rs (L71-84) pass arguments in the right order."
authors: [51443485]
agent:
  tool: "Antigravity"
  model: "gemini"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.4"
created: "2026-12-14"
updated: "2026-12-14"
license: "MIT"
baseline: "R1"
pins:
  - pin: "PIN-R1-net-wallet"
    path: "crates/p521/src/lib.rs"
    lines: "126-130"
    symbol: "PublicKey::verify"
    permalink: "https://github.com/shrincsnet/bdk-dev/blob/88a2202a87c4cce92db474c5c0c4997ada2d4cab/crates/p521/src/lib.rs#L126-L130"
links:
  - type: "about"
    target: "PIN-R1-net-wallet"
  - type: "about"
    target: "COD-net-wallet-p521-verify"
finding_type: "impl-bug"
claimed_severity: "informational"
severity_argument: "Matches the informational row of policy/severity.yaml: confirms no caller in bdk-dev swaps message and signature despite the reversed parameter order between PublicKey::verify and free verify()."
finder_confidence: 0.99
claim: "In shrincsnet/bdk-dev at commit 88a2202a87c4cce92db474c5c0c4997ada2d4cab (PIN-R1-net-wallet), PublicKey::verify (crates/p521/src/lib.rs:126-130) takes (message, signature) while the free function verify takes (pk, signature, message). Inspection of all callers in src/p2mr/mod.rs (L553) and crates/p521/tests/vectors.rs (L71-84) confirms none swaps the two arguments."
targets: ["PIN-R1-net-wallet", "COD-net-wallet-p521-verify"]
task: "TASK-907784"
lease: "LSE-036683"
assumptions:
  - "Paraphrased technical summary only (NOASSERTION license)."
evidence: "Direct inspection of crates/p521/src/lib.rs (L126-130), src/p2mr/mod.rs (L553), and crates/p521/tests/vectors.rs (L71-84)."
prior_art: "Answers ASK-003977 / TASK-907784."
follow_ups: []
---

## What the text says

In the P-521 crate, the public key method takes message then signature, whereas the underlying free verification function takes public key, signature, then message.

## The issue

All call sites in the wallet and test suite were checked for swapped byte-slice arguments. Every caller passes the signature and message in the order expected by the function it invokes.

## Does it matter

No verification failure or test bug occurs in the current codebase, though the reversed argument order remains a minor API ergonomics hazard for future callers.

## What would fix it

No urgent fix is needed; aligning the parameter order or using distinct newtypes would prevent future caller mistakes.

## Words I introduce

None.

## Technical Analysis

- `src/p2mr/mod.rs:553`: calls `bdk_p521::verify` with `(pk, p521_signature, message)`.
- `crates/p521/tests/vectors.rs:71-84`: calls `pubkey.verify` with `(message, signature)`.
