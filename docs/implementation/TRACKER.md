# Implementation tracker

Current implementation milestones; evidence and deployment limits are in
[status](../status.md). Progress values remain `open`, `in progress`, `closed`.
Merge does not close an unmet qualification criterion.

| Phase | Progress | Invariant / deliverable | PR / merge |
| --- | --- | --- | --- |
| [P00 — Foundation](PLAN.md#p00) | closed | Every phase has approved scope, testable completion criteria and a reproducible next-agent handoff. | [#23](https://github.com/arnabnandikgp/cinder/pull/23), merged `587a8ca` |
| [P01 — Workspace and harness](PLAN.md#p01) | closed | A pinned, offline-buildable workspace keeps the pure kernel separate from I/O and supplies deterministic fault-test ports. | [#24](https://github.com/arnabnandikgp/cinder/pull/24), merged `5aea02e` |
| [P02 — Financial types and identities](PLAN.md#p02) | closed | Exact units and canonical identities prevent precision loss, overflow and cross-domain replay. | [#25](https://github.com/arnabnandikgp/cinder/pull/25), merged `17a29e2` |
| [P03 — Unified ledger](PLAN.md#p03) | closed | One attributed ledger reconciles user/house claims and external exposure without hiding deficits or double-counting assets. | [#26](https://github.com/arnabnandikgp/cinder/pull/26), merged `3bd8c12` |
| [P04 — Funding, fees and reconciliation](PLAN.md#p04) | closed | Funding and fees post once to the correct owner; unexplained differences remain visible and restrict dependent actions. | [#27](https://github.com/arnabnandikgp/cinder/pull/27), merged `95fe3b7` |
| [P05 — Durable journal](PLAN.md#p05) | closed | Postings, holds and consumed-event keys commit atomically and rebuild identically after a crash. | [#29](https://github.com/arnabnandikgp/cinder/pull/29), merged `95fe3b7` |
| [P06 — Encrypted durability](PLAN.md#p06) | closed | Private state survives qualified failures without plaintext leakage, silent rollback or revived stale writers. | [#30](https://github.com/arnabnandikgp/cinder/pull/30), merged `95fe3b7` |
| [P07 — Order intents and reservations](PLAN.md#p07) | closed | Durable reservations precede dispatch; acknowledgements and timeouts cannot fabricate fills or release unknown commitments. | [#31](https://github.com/arnabnandikgp/cinder/pull/31), merged `95fe3b7` |
| [P08 — Funds and payouts](PLAN.md#p08) | closed | Partial money movements reconcile by location; only final payment discharges a user claim, exactly once. | [#32](https://github.com/arnabnandikgp/cinder/pull/32), merged `95fe3b7` |
| [P09 — Joined risk admission](PLAN.md#p09) | closed | New actions pass user, pool, capital and location-liquidity checks across bounded pending outcomes. | [#33](https://github.com/arnabnandikgp/cinder/pull/33), merged `95fe3b7` |
| [P10 — Protection claims](PLAN.md#p10) | closed | House protection absorbs eligible losses once; repeated defaults and recoveries preserve ownership and unpaid claims. | [#34](https://github.com/arnabnandikgp/cinder/pull/34), merged `95fe3b7` |
| [P11 — Liquidation and exceptions](PLAN.md#p11) | closed | Bounded liquidation and late-close handling record residual risk without silently reversing customers or erasing losses. | [#35](https://github.com/arnabnandikgp/cinder/pull/35), merged `95fe3b7` |
| [P12 — ADL and restoration](PLAN.md#p12) | closed | Qualified ADL/restoration obeys RF1 basis economics and RF2 proportional quotas within funded execution limits. | [#36](https://github.com/arnabnandikgp/cinder/pull/36), merged `95fe3b7` |
| [P13 — Pacifica observations](PLAN.md#p13) | closed | Native observations normalize losslessly with explicit provenance, completeness limits and capability qualification. | [#37](https://github.com/arnabnandikgp/cinder/pull/37), merged `95fe3b7` |
| [P14 — Pacifica execution](PLAN.md#p14) | closed | Only authorized, reserved actions are signed; unknown outcomes reconcile before retry and cleanup capacity stays available. | [#38](https://github.com/arnabnandikgp/cinder/pull/38), merged `95fe3b7` |
| [P15 — Solana vault](PLAN.md#p15) | closed | Vault movements enforce asset, authority, recipient, epoch and atomic payout-counter boundaries. | [#39](https://github.com/arnabnandikgp/cinder/pull/39), merged `95fe3b7` |
| [P16 — Funding coordinator](PLAN.md#p16) | closed | Collateral completes the supported vault/venue round trip without duplicate funding, withdrawal or customer credit. | [#40](https://github.com/arnabnandikgp/cinder/pull/40), merged `95fe3b7` |
| [P17 — Recovery program](PLAN.md#p17) | closed | Authorized, funded final claims pay once; stale roots, wrong recipients and prior ordinary payouts cannot replay. | [#41](https://github.com/arnabnandikgp/cinder/pull/41), merged `1f750b0` |
| [P18 — Private API and SDK](PLAN.md#p18) | closed | Customers access only their own scoped operations and views through a secure SDK, never raw pooled-account authority. | [#42](https://github.com/arnabnandikgp/cinder/pull/42), merged `1f750b0` |
| [P19 — Attested transport and runnable service](PLAN.md#p19) | closed | A runnable relay/private-service slice carries authenticated SDK operations through verified encrypted sessions; parent sees no private plaintext. | [#44](https://github.com/arnabnandikgp/cinder/pull/44), merged `dc5f01d` |
| [P20 — Nitro application qualification](PLAN.md#p20) | closed | The assembled confidential application runs on actual Nitro with qualified key release, egress, restore and fencing; mocks are not hardware evidence. | [#45](https://github.com/arnabnandikgp/cinder/pull/45), merged `76f3295` |
| [P21A — HTTP and WebSocket API](PLAN.md#p21a) | closed | Browser/Node HTTP and WebSocket commands and private updates preserve attested confidentiality, owner permissions and one authoritative financial journal. | #47, #48, #50 and [#51](https://github.com/arnabnandikgp/cinder/pull/51), merged `0530374` |
| [P21B — Public documentation](PLAN.md#p21b) | closed | Copy-ready MDX guides and structured method references describe implemented contracts and actual environment availability, not planned endpoints or unverified guarantees. | [#52](https://github.com/arnabnandikgp/cinder/pull/52), merged `1c2c3eb` (tracked delivery receipt only) |
| [P21 — Recovery integration](PLAN.md#p21) | closed | Fenced and reconciled funds back final claims; users obtain claim packages without the ordinary trading API. | [#52](https://github.com/arnabnandikgp/cinder/pull/52), merged `1c2c3eb` |
| [P22 — Offline adversarial acceptance](PLAN.md#p22) | closed | SDK/service-driven trading, funding and recovery workflows preserve accounting under reproducible external fixtures, process faults and races. | [#53](https://github.com/arnabnandikgp/cinder/pull/53), merged `8247d24` |
| [P23A — Venue-directed custody contract](PLAN.md#p23a) | closed | Approved escrow ownership, full-batch sweep/refund, credit and payout/recovery rules are explicit and distinguish future behavior from existing evidence. | [#64](https://github.com/arnabnandikgp/cinder/pull/64), merged `09494db` |
| [P23B — Atomic escrow program/client](PLAN.md#p23b) | closed | A deposit batch is fully swept or owner-refunded once under the fixed venue route; normal/recovery payment history cannot reset. | [#65](https://github.com/arnabnandikgp/cinder/pull/65), merged `b162d8f` |
| [P23C — Escrow funding integration](PLAN.md#p23c) | closed | One journal recognizes handoff once, gates trading on qualified credit and preserves liabilities, refunds and shared payout protection through faults. | [#67](https://github.com/arnabnandikgp/cinder/pull/67), merged `7e04a94` |
| [P23 — Live integration qualification](PLAN.md#p23) | in progress | The same workflow assertions run on approved actual Nitro/chain/venue rails; receipts, test exposure, funds and cleanup reconcile. | [#55](https://github.com/arnabnandikgp/cinder/pull/55) → [#56](https://github.com/arnabnandikgp/cinder/pull/56) → [#58](https://github.com/arnabnandikgp/cinder/pull/58) → [#59](https://github.com/arnabnandikgp/cinder/pull/59) → [#60](https://github.com/arnabnandikgp/cinder/pull/60) → [#61](https://github.com/arnabnandikgp/cinder/pull/61) → [#62](https://github.com/arnabnandikgp/cinder/pull/62) → [#63](https://github.com/arnabnandikgp/cinder/pull/63), merged through `8b93adb`; live financial acceptance deferred |
| [P25 — Backend onboarding and escrow preparation](PLAN.md#p25) | closed | A fresh wallet discovers and establishes its own private account and prepares escrow funding through the SDK without customer-specific startup configuration or a frontend. | [#68](https://github.com/arnabnandikgp/cinder/pull/68), merged `52a36ef` |
| [P26 — Second-venue assessment and implementation boundary](PLAN.md#p26) | closed | A source-pinned candidate and explicit unit ownership/evidence gates guide one second venue without inventing native support or cross-venue collateral. | [#69](https://github.com/arnabnandikgp/cinder/pull/69), merged `0af365e` |
| [P27 — BULK exact wire and fill codec foundation](PLAN.md#p27) | closed | Exact offline native bytes, identities and fill facts remain separate from financial posting, live dispatch and causal-readiness authority. | [#71](https://github.com/arnabnandikgp/cinder/pull/71), merged `b818655` |
| [P28 — BULK financial observations and execution-unit contract](PLAN.md#p28) | closed | Native financial observations retain explicit units, ownership and qualification limits; a reviewed two-unit contract precedes runtime composition. | [#72](https://github.com/arnabnandikgp/cinder/pull/72), merged `b4dce81` |
| [P29 — New-history execution-unit journal foundation](PLAN.md#p29) | closed | Explicit unit components share one durable head, customer ownership and revocation without sharing assets or exposure authority. | [#73](https://github.com/arnabnandikgp/cinder/pull/73), merged `793a05c` |
| [P30 — Signed unit-bound API and SDK contract](PLAN.md#p30) | closed | Signatures, economic identity, replies and owner/agent checks bind one explicit execution unit before later financial admission. | [#74](https://github.com/arnabnandikgp/cinder/pull/74), merged `1e9cd2d` |
| [P31 — Durable unit-scoped API history](PLAN.md#p31) | closed | Original signed operations and accepted unit-scoped grants survive replay under one head; recording does not imply financial admission. | [#76](https://github.com/arnabnandikgp/cinder/pull/76), merged `d23e33c` |
| [P32 — Unit-scoped financial admission](PLAN.md#p32) | closed | Original requests, permissions, quota and unit-local risk/holds form one replay-safe decision without native exposure. | [#77](https://github.com/arnabnandikgp/cinder/pull/77), merged `1134f94` |
| [P33 — Unit service, reads and SDK](PLAN.md#p33) | closed | Explicit unit requests and private projections share current authority, one history and bounded replay cost. | [#78](https://github.com/arnabnandikgp/cinder/pull/78), merged `3486b9f` |
| [P34 — Unit execution and reconciliation](PLAN.md#p34) | closed | Unit-owned durable preparation precedes native exposure; qualified observations reconcile only their original component. | [#79](https://github.com/arnabnandikgp/cinder/pull/79), merged `3486b9f` |
| [P35 — Unit funding and recovery](PLAN.md#p35) | closed | Unit custody routes, movements, payouts and recovery share ownership and counters without invented venue credit. | [#81](https://github.com/arnabnandikgp/cinder/pull/81), merged `3486b9f` |
| [P36 — Joined second-venue acceptance](PLAN.md#p36) | closed | Joined offline fault tests and dated native/hardware receipts state the actual integration boundary; blocked capabilities stay explicitly unqualified. | [#82](https://github.com/arnabnandikgp/cinder/pull/82), merged `3486b9f`; exact-source receipts/limits recorded; successful assembled financial completion remains P40 |
| [P37 — Bounded BULK native qualification](PLAN.md#p37) | closed | Current paper trading and test-rail evidence support only the capabilities actually observed, without production activation. | [#83](https://github.com/arnabnandikgp/cinder/pull/83), reviewed/green, merged `fd7014b` |
| [P38 — Measured two-unit deployment](PLAN.md#p38) | closed | Real enclave entrypoint loads separate native roles and one protected unit journal, without fixture authority or legacy fallback. | [#84](https://github.com/arnabnandikgp/cinder/pull/84), reviewed/green, merged `fd7014b` |
| [P39 — Joined deployed-unit workers/SDK](PLAN.md#p39) | closed | Qualified native work and confidential SDK preserve exact unit ownership, history and failure semantics. | [#86](https://github.com/arnabnandikgp/cinder/pull/86), reviewed/green, merged `fd7014b` |
| [P40 — Changed-image experimental parity](PLAN.md#p40) | in progress | Measured Nitro and supported paper evidence establish the final bounded Pacifica/BULK comparison. | [#87](https://github.com/arnabnandikgp/cinder/pull/87) / [#88](https://github.com/arnabnandikgp/cinder/pull/88), implementation merged `fd7014b`; Cinder close/cash bridge and full current-image admin acceptance remain open |
| [P24 — Release safety case](PLAN.md#p24) | open | Reviewed evidence, calibrated policy and explicit governance support an honest release decision, not automatic deployment. | — |


## Current handoff

Updated 2026-12-07. Current scope is documentation-only contributor navigation
in [PR #93](https://github.com/arnabnandikgp/cinder/pull/93). The
[README repository map](../../README.md#repository-layout) links the financial
core, journal, adapters, API/SDK, enclave application, transport and custody
program directly to their code. It distinguishes kernel close-allocation economics
from journal liquidation policy/preparation. The map was introduced at
`fdaaf8655764507903bcdfd562661ea801cd06b6`, based on merged `main` at
`a9e286c3a34ebf4c2e315f4b9dda0f7ddde6058f`.

Verification: pinned Node 24.21.0 `node scripts/check.mjs --group=contracts`
passes all 103 tests without failures or skips; phase/link and workspace guards
and `git diff --check` pass. The removed local Node runtime required an isolated,
checksum-verified official archive for these checks; global tools were unchanged.
Hosted CI and review outcomes are recorded on the linked PR.
Workspace consolidation is complete. The proposed local precision/funding
correction remains unstarted; this change advances no financial or hardware
qualification.

Implementation stack #83/#84/#86/#87/#88 is merged at
`fd7014bd9dd1d394c735d6da567318282fdc46c7`. Each exact head passed all eight
hosted checks and had no unresolved review thread before merge. Documentation
consolidation [#89](https://github.com/arnabnandikgp/cinder/pull/89) merged at
`58c9da1c7e2f690460c8195927cd256c5fe9cda7`; all eight checks also passed on
that merged tree. No implementation PR remains open from that stack.

- Review: PR #83's cumulative paper cleanup allowance was reproduced failing,
  corrected to consume all prior cleanup quantities, and verified with nine
  paper-tool tests and 98 repository contract tests. Unknown/zero-fill attempts
  and cancellation do not refund that allowance. The dependent stack is merged.
- Cleanup verification: 22 relocated/snapshotted documents were compared with
  pre-cleanup `0ae5218`; content differs only by relative-link rebasing and
  explicit phase anchors. All 46 phase IDs/dependencies and 165 acceptance
  checkboxes are preserved. The complete contract suite passes 100 tests, with
  no failures/skips; documentation links and workspace boundaries pass.
  The subsequent merge bookkeeping completes only P36's existing dated-receipt
  checkbox; it does not mark the failed financial lifecycle as passed.
- Latest native result: actual Nitro bootstrap, encrypted SDK opening and fill
  attribution passed. Cinder close remains blocked by active-account decimal
  precision/funding handling. Separate authorized teardown finished flat/revoked;
  AWS resources are removed and original private evidence preserved.
- Bookkeeping: [#90](https://github.com/arnabnandikgp/cinder/pull/90) records the completed
  consolidation merge, corrects the CI check count and archives the original
  P01 reproduction recipe without changing runtime code or phase criteria.
  It merged at `7266fd6d86d81586b70ca532a93103e6e51ac02b` after all eight checks passed.
- Review closeout: CodeRabbit's sole minor finding removed the transient
  pending-merge sentence from this handoff. The original ARM64 CI failure was
  tool setup: the live Debian mirror no longer offered the pinned OpenSSL build.
  The tool-only recipe now uses signed 2026-10-22 Debian snapshots, retaining
  the existing package versions and authenticating archive metadata/packages.
  Its cache key includes the source file; two offline regressions guard that
  boundary. No product dependency, financial policy or hardware receipt changed.
- Maintenance verification: pinned Node 24.21.0 contract suite passes all 102
  tests without skips/failures; phase/link and workspace guards pass. No new
  runtime, hardware, financial or venue result is claimed.
- Local hygiene: 21 obsolete TEE stack registrations and 34 ancestry-merged branches
  have a recovery bundle/metadata receipt under ignored `work/maintenance/20261107/`.
  All 27 non-ancestor branches, the pre-merge recovery branch, legacy-worktree metadata,
  research and the three pre-existing untracked items are preserved. The dated
  walkthrough and qualification helper are local historical references, not
  maintained product instructions or shipping configuration.
- Trunk convention: new work and stacks target `main`. Old Phoenix/PER `main`
  is preserved at `8f9c5140976f95081470ffd8370509a467e4836e` on
  `archive/phoenix-per-poc-20261107`; `product/tee-v1` retains the pre-promotion
  product snapshot `7266fd6`. Promotion [#91](https://github.com/arnabnandikgp/cinder/pull/91)
  merged at `5037a403c45960efb62aa70edd9fc67ab9401138`, with eight passing checks;
  GitHub's default branch is `main`. All four CI workflow
  filters follow `main` and retain `tee/**` PR-stack coverage. No history is reset
  or force-pushed, and existing untracked files/research are preserved.
- Promotion verification: all 103 pinned local contract tests and the phase/link
  and workspace guards pass. The new regression covers `main` push/PR triggers
  and stacked PRs in all four maintained workflows. Application crates, clients,
  programs, lockfiles and financial acceptance criteria are unchanged from `7266fd6`.
- Workspace consolidation: the normal `cinder` checkout now holds the TEE product
  and research. All 56,489 original local regular files, their permissions and
  327 symlink targets were verified before removing the redundant `cinder-tee`
  Git worktree without force. TEE local files retain their relative paths; old
  Phoenix-local artifacts are preserved in ignored
  `work/local-archive/phoenix-worktree-20261107/`. The private manifest/recovery
  records live in `work/maintenance/worktree-consolidation-20261107/`.
  The local `.agents` skills remain available; obsolete Phoenix stack metadata
  was backed up and retired. No project files, credentials or research were
  discarded, and no application or financial contract changed.
- Consolidation review closeout: [#92](https://github.com/arnabnandikgp/cinder/pull/92)
  records the canonical-workspace guidance. A fresh post-removal check on
  2026-11-16 resolved all 327 inventoried symlinks and found no target containing
  the retired checkout prefix, addressing CodeRabbit's preservation concern.
  The existing untracked files and ignored research remain local.
- Next proposed implementation: local sanitized regressions, reported-metric
  precision treatment and funding reconciliation, then joined lifecycle
  verification. That work has not started; this bookkeeping closeout changes
  no financial acceptance criterion and authorizes no new live activity.
- Deferred: Pacifica missing-credit/live financial qualification, current-image
  full SDK close/cash bridge/admin acceptance, production financial/security
  gates. No new live-run authority follows from a merge.

[Phase handoffs](../archive/implementation/TRACKER-20261023.md) retain original
Work/Verification/Unexpected/Next/PR/Merge fields and complete dated sessions.
New work should update this current handoff and add only its owning phase's
changed handoff here; do not append another full session transcript.

## P36 — Joined second-venue acceptance and qualification

Work: joined offline acceptance is merged; the approved native/hardware attempts
now have exact-source outcome/cleanup receipts with unsupported and failed
capabilities explicitly named. This completes the existing receipt criterion,
not a successful assembled financial lifecycle.
Verification: prior offline head `3237023` passed eight jobs and merged at the
SHA below. Dated October 20/21 receipts retain real bounded observations, exact
images and verified cleanup; P40 still records the failed close/cash bridge.
Unexpected: native credit/return rails and active-account precision/funding stay
unqualified. Separate direct teardown is not counted as a Cinder close.
Next: retain these limits; successful assembled financial acceptance remains P40.
PR: https://github.com/arnabnandikgp/cinder/pull/82
Merge: 3486b9f7e3f6918ab577ef4d7c8a3517c1331d9b.

## P37 — Bounded BULK native qualification

Work: the October 23 review fix at `9765666` consumes all previously admitted
standalone paper cleanup quantity before another opposite IOC can be admitted.
Uncertain/zero-fill requests and cancellation never refund that allowance.
Verification: the new cumulative-quantity regression failed before the fix and
passes afterward; all nine paper-tool tests and 98 owning-branch contract tests
pass. Final head `9765666` passed all eight hosted jobs; review threads resolved.
Unexpected: the earlier per-request bound allowed multiple full-size closes;
this finite test-tool correction changes no shipping financial policy or live
receipt. Original native evidence remains in the archived phase handoff/receipt.
Next: cleanup #89 is merged; local precision/funding work is not started.
PR: https://github.com/arnabnandikgp/cinder/pull/83
Merge: fd7014bd9dd1d394c735d6da567318282fdc46c7.

## P38 — Measured two-unit deployment assembly

Work: non-fixture two-unit assembly, distinct native roles/configuration and
bounded managed-owner startup are implemented; recipient/lease review fixes land.
Verification: final head `ddf8fc9` passed all eight hosted jobs, with resolved
review threads. Exact-image evidence remains in dated receipts, not this merge.
Unexpected: capsule size and startup validation required explicit bounds; no
fixture capital, funds controller or live activation is inferred from assembly.
Next: maintain the measured boundaries; remaining financial qualification is P40.
PR: https://github.com/arnabnandikgp/cinder/pull/84
Merge: fd7014bd9dd1d394c735d6da567318282fdc46c7.

## P39 — Joined deployed-unit worker and SDK acceptance

Work: bounded native unit workers, encrypted UnitClient and joined offline
acceptance share the protected journal without native I/O under its writer.
Verification: final head `1ec27ce` passed all eight jobs. An intermittent initial
Chrome timeout reran unchanged; no assertions/deadlines were relaxed. The same
browser sources pass other layers and the local 14-group Node/Chrome check.
Unexpected: fresh books and unsupported funding stay not-ready; common API
composition is not qualified native financial backing or cross-venue margin.
Next: cleanup #89 is merged; P40 still owns native precision/funding and actual close.
PR: https://github.com/arnabnandikgp/cinder/pull/86
Merge: fd7014bd9dd1d394c735d6da567318282fdc46c7.

## P40 — Changed-image experimental parity qualification

Work: reviewed measured-unit and quarantined paper code is merged, with actual
SDK opening/fill, partial restart and independent fencing evidence recorded.
Verification: final #87/#88 heads `19ce2d2`/`0ae5218` each passed eight hosted
jobs with no unresolved threads. An apt-mirror 403 setup failure reran unchanged.
Exact hardware source remains `e72484f`, not an inherited pass for later code.
Unexpected: six active account reports fail quote-precision decoding; later
nonzero funding remains outside paper qualification. Cinder's close did not pass.
Next: cleanup #89 is merged. Proposed local precision/funding regressions and
joined lifecycle correction are not started; another live run needs new scope.
PR: https://github.com/arnabnandikgp/cinder/pull/88
Merge: fd7014bd9dd1d394c735d6da567318282fdc46c7.
