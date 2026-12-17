# Audit Status

Last updated: 2026-12-17

## Current Baseline

- Auditor: OtterSec
- Report: `audits/2026-ottersec-solana-foundation-dvp-audit.pdf` (assessment 2026-11-02 to 2026-11-04, report 2026-11-13)
- Audited snapshot: [#24](https://github.com/solana-foundation/dvp/pull/24), head `c93078703c741534f9bcb78702d2ddd1d479d279`
- Audited code on `main`: `06e678d0054fc2b3f80d047c4a05df75fef9bce7` ([#54](https://github.com/solana-foundation/dvp/pull/54))
- Compare unaudited delta: https://github.com/solana-foundation/dvp/compare/06e678d0054fc2b3f80d047c4a05df75fef9bce7...main

Audit scope is commit-based. Commits after `06e678d` are considered unaudited until a new audit or mitigation review updates this file.

### Scope

The audit covered the program changes combined in #24: confidential settlement for leg B
([#20](https://github.com/solana-foundation/dvp/pull/20)), zero-rate transfer-fee mints
([#23](https://github.com/solana-foundation/dvp/pull/23)) and InterestBearing / ScaledUiAmount mints
([#22](https://github.com/solana-foundation/dvp/pull/22)), plus the client, test and dependency updates
in the same snapshot.

All 5 findings (2 high, 3 informational) are resolved. The two high findings were fixed by
[#41](https://github.com/solana-foundation/dvp/pull/41) (OS-DVP-ADV-00) and by restricting
`ApplyConfidentialDvp` to `user_b` after close (OS-DVP-ADV-01). The fix commits named in the report
are pre-squash commits on the #24 branch.

### Program binary

`06e678d` reproduces the audited program byte for byte:

```bash
solana-verify build --library-name dvp_swap_program \
  --base-image solanafoundation/solana-verifiable-build:4.2.2 \
  --arch v3 --cargo-build-sbf-args="--tools-version v1.54"
solana-verify get-executable-hash target/deploy/dvp_swap_program.so
# 06f66d0944b462e2bec44eb337c25dbafa92169bbc91eae0724e202def425101
```

Dependency bumps on `main` after `06e678d` change the binary hash, even without program source changes.

## Deployment

- Mainnet runs `df9919ed02c25a93620e7f6820107c9050ce3b92` (tag `program-v0.1.0`), which predates this audit.
- The audited changes are not deployed yet.

## Previous Audits

- Cantina, https://cantina.xyz/portfolio/fe870bb4-d96d-4902-8aec-9dfcfa2d6a79, covering the public DvP program before the confidential extension.

## Verification Commands

```bash
# Commits after the audited baseline
git log --oneline 06e678d0054fc2b3f80d047c4a05df75fef9bce7..main

# Program changes after the audited baseline (should be empty for an audited release)
git diff --stat 06e678d0054fc2b3f80d047c4a05df75fef9bce7..main -- program/ idl/
```
