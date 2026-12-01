# Documentation index

**Current milestone status: M1 closed for owner-approved asynchronous local
development; M0 remains closed for its ratified non-production scope.** The
[M1 closeout](m1-closeout.md) records the accepted envelope, retained qualification
evidence and exclusions. Production and profile activation remain disabled.
The [M0 close-out addendum](m0-closeout.md) preserves its original task dispositions.
The original plans and historical records below remain preserved.

1. [Design v2](kryvola-design-v2.md) and [Implementation plan v2](kryvola-implementation-plan-v2.md) are the approved architectural and roadmap context from 25 October 2026. They explicitly supersede v1.
2. [ADR 0001: schema authoring amendment](adr/0001-schema-authoring.md) records the subsequent explicit user decision. It supersedes v2 only for authoring/toolchain ownership, preserving its runtime and wire boundaries.
3. [ADR 0002: foundation delivery scope](adr/0002-foundation-scope.md) limits this work to a buildable initial scaffold.
4. [Ownership and review responsibilities](ownership.md) and [ADR 0003: release governance](adr/0003-release-governance.md) propose the KRY-001 inventory and immutable candidate/release process. ADR 0003 retains its historical proposed status; [ADR 0004](adr/0004-solo-owner-agentic-review.md) and the actual ratification govern the current solo-owner scope. Use the [ADR template](adr/template.md) for new decisions.
5. [Harness](harness.md) maps requirements to code and checks.
6. [Progress](progress.md) records evidence and remaining work. File timestamps do not establish authority.

[Current M0 non-production ratification](m0-ratification-approved.md) records the
actual solo-owner decision for the qualified five-component set. The historical
[M0 ratification candidate](m0-ratification.md) and its pending sign-offs remain
preserved; their frozen status is not the current solo-governance decision.
Production, deployment and acceptance publication remain separately disabled.

[FHE-Q1 assurance and consent](assurance.md) describes the M0-PR2 preview schemas, reference policy checks, evidence modes and residual threat boundaries. Its baseline fixture remains disabled and unreviewed.

Other repositories consume a checked, commit-pinned copy of `generated/`, not this repository's source tree. Change a contract here, run generation/verification, commit it, then explicitly update consumers' `spec.lock.json` and artifacts.

[Reference and identity previews](control.md) describes M0-PR4 contracts, strict decoding, status separation and wire-preview limitations.

[Engine API and transport boundaries](engine.md) describes M0-PR5 negotiation, events, cancellation and byte-budget contracts.

[Native wire generation](native-wire.md) describes M0-PR6 bindings, pinned native toolchains, golden vectors and the separate Docker conformance gate.

[Canonical objects and commitments](canonical.md) describes M0-PR7's opt-in signed-format candidate, reference framing, fixed corpus and remaining native/trust gates.

[FHE-Q1 arithmetic and v2 migration](fhe-q1-arithmetic.md) resolves issue #17's plan/Engine mismatch with an explicitly versioned modular candidate and a cross-contract reference checker.

[Immutable authoring policy](policy.md) documents issue #18's readonly containers, runtime mutation guards and public declaration type tests.

[Effect validation facade](validation.md) documents issue #19's additive branded results, safe typed failures and validation-phase boundaries.

[Rust canonical conformance](canonical-rust.md) describes M0-PR8's isolated parser/commitment adapter, fixed vectors and Docker gate.

[Python canonical conformance](canonical-python.md) describes M0-PR9's isolated adapter and direct Rust/Python output comparison.

[C++ canonical conformance](canonical-cpp.md) describes M0-PR10's restricted adapter, sanitizer checks and three-language differential gate.

[Attempt and fence model](state-attempts.md) describes M0-PR11's bounded exploration, negative controls, atomic boundaries and runtime qualification gaps.

[Disclosure and recovery model](state-release.md) describes M0-PR12's stable identity, release deduplication, cancellation/revocation races and recovery quarantine.

[Measurement and release candidates](measurement-release.md) describes M0-PR13's shared model/report/candidate schemas, exact file bindings, units and preview qualification limits.

[Proposed M0 closure](m0-closure.md) separates administrative record consistency,
authenticated review and final composition acceptance. Scope/exclusions remain
pending review; this convention grants no M1 admission or profile activation.

[Experimental contract publication](publication.md) describes committed bundle
qualification, manual publishing and independently pinned verification.

[Pending successor ratification decision](m0-ratification-decision.md) binds the
frozen candidate and historical records to an exact administrative review packet.
All eight decisions and composition/approval inputs remain pending.

[Pending composition qualification ledger](m0-composition-qualification.md) records
missing release/live evidence and provides a local retained-evidence consistency
checker. It cannot replace Platform qualification or authenticate approvals.

[Successor ratification record checks](m0-ratification-record.md) bind proposed
administrative records to retained composition evidence without authenticating or
approving them. Actual approvals remain pending.

[Qualified M0 ratification proposal](m0-ratification-proposal.md) freezes the tested
composition and proposed exclusions for review. It is not actual ratification;
all eight reviewer decisions remain pending.

[ADR 0004: solo-owner agentic review](adr/0004-solo-owner-agentic-review.md) adopts
one consolidated agentic review and one explicit owner decision for the new
fake-only M0 route. Historical eight-role records remain preserved; actual owner
approval is pending.

[The actual solo-owner review package](m0-solo-review/README.md) contains the
qualified subject, consolidated agentic findings and deliberately pending owner
policy. Review the limits before posting any approval; a merge is not approval.

[Versioned state-model test oracle](state-oracle.md) documents additive M1 transition
graphs, sample traces, source provenance and consumer normalization responsibilities.
