# M1 closeout — accepted asynchronous local development

Decision date: **2026-12-01**. The owner accepted the supported envelope and its
exclusions and authorized closing **M01 - Durable private inference** across
Spec, Engines, Fabric, ML and Platform. This closes the agreed M1-PR1–M1-PR36
implementation and qualification scope; it does not introduce M1-PR37.

The owner's instruction was:

> I accept the asynchronous local-development envelope and its exclusions.
> Record the M1 closeout, retain the qualification evidence, and close M01 across
> all five repositories. Keep production disabled.

This is the owner's decision in the project conversation, transcribed by the
implementing agent. It is not a detached signature, a new runtime admission
token or a third-party permission grant. Spec issue #85 records the work.

## Accepted scope

The accepted profile is the frozen FHE-Q1 public unsigned-integer circuit, with
fresh owner keys, one request at a time, and asynchronous execution through the
locked local composition. Owner-local decryption matches the frozen reference.
Consent, receipts and release authorizations retain `CONFIDENTIALITY_ONLY`;
cryptographic computation integrity remains `UNPROVEN`.

The authoritative roadmap's M1 gate is in
[the implementation plan](kryvola-implementation-plan-v2.md#milestones-and-gates).
The agreed 36-PR plan's exact bytes and SHA-256 are retained in the evidence
archive. Subsequent owner-approved amendments include Engines'
[solo-owner development policy](https://github.com/stanimirivanov/kryvola-engines/blob/e9b0d104c22dc944e7c3e03b8afb0f2ca41e670c/docs/decisions/0001-solo-owner-m1-development.md).
That policy preserves exact artifact approval and provenance without requiring
another independent-reviewer handoff for this development profile.

## Exit evidence

| Criterion                       | Accepted evidence                                                                                                                                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Entry baseline                  | [Actual M0 non-production owner ratification](m0-ratification-approved.md).                                                                                                                                                       |
| Real inference                  | Published CPU TFHE/owner packages, real Redpanda, Temporal, Ray and artifact storage; owner-decrypted output equals the frozen reference; bounded histories/events and clean-log checks.                                          |
| Durable execution and transport | Complete 16-case recovery campaign: duplicates, loss, reordering, bridge/worker death, lost activity completion, corruption and oversized artifacts. Each case must recover or reach its documented safe terminal failure.        |
| Cancellation and disclosure     | Complete ten-case campaign with state-model trace checks: committed fences before acknowledgement, no new disclosure after winning cancellation, revocation, owner disconnection and stable disclosure identity through recovery. |
| Worker isolation                | Local and Kubernetes positive/negative controls, including foreign-tenant reads, stolen coordinator authority, privileged mutations, output grants, owner files, metadata, broker administration and database access.             |
| Supported envelope              | Versioned cold/warm observations with exact release/profile/harness bindings, stage timing, distributions, throughput, memory/bytes, explicit gaps and the confidentiality-only limitation.                                       |
| Distribution decision           | Verified signed releases, immutable hashes and the exact owner-approved development-only Engines subject.                                                                                                                         |

The November 18 assessment validated public reports from Platform PR #67 run
[44362997613](https://github.com/stanimirivanov/kryvola-platform/actions/runs/44362997613).
Its tested merge ref `9d19c7de8fde7e270210e049eb34cf3d6239b48d` and merged main
`cf7a6979c8be008bf46a9bab9f37a4f529e3ba1c` have the same Git tree,
`9dc40678166712fb4277f136c5adb4401ee392ff`.
The original main run
[44379263979](https://github.com/stanimirivanov/kryvola-platform/actions/runs/44379263979)
also succeeded. Its seven-day artifacts and the temporary assessment download
were no longer available on December 1. The same main source was therefore
rerun to retain complete report bytes; missing historical bytes are not
reconstructed or represented as a new verification.

The [closeout inventory](m1-closeout/record.json) identifies the retained run
attempt, original report hashes, archive hash, release pins and verification
results. The archive retains public reports and source/provenance metadata only,
not credentials, keys, plaintext witnesses or disposable fixture directories.
Extract it to a disposable directory and verify each member against the
inventory. It is repository-retained evidence, independent of Actions retention.

Verify the archive from the Spec repository root without extracting any files:

```sh
python3 - <<'PY'
import hashlib, json, tarfile
from pathlib import Path

folder = Path("docs/m1-closeout")
record = json.loads((folder / "record.json").read_bytes())["archive"]
archive = folder / record["path"]
assert hashlib.sha256(archive.read_bytes()).hexdigest() == record["sha256"]
with tarfile.open(archive, "r:gz") as retained:
    assert len(retained.getmembers()) == len(record["members"])
    assert set(retained.getnames()) == set(record["members"])
    for member in retained.getmembers():
        assert member.isfile()
        raw = retained.extractfile(member).read()
        expected = record["members"][member.name]
        assert len(raw) == expected["bytes"]
        assert hashlib.sha256(raw).hexdigest() == expected["sha256"]
print("M1_RETAINED_EVIDENCE_VALID")
PY
```

These hashes establish retained-byte consistency, not independent signatures on
the reports. Published component manifests retain their original Sigstore
bundles; the reports retain their actual hosted-run provenance and source pins.

## Exclusions and residual limits

- The committed four-request campaign observed approximately 17–18 seconds per
  request. Both p95 claims are **INCONCLUSIVE** with two samples per state; every
  observation exceeded its 15-second cold or 5-second warm objective. The
  retained hosted campaign is a separate observation, not a pooled SLO claim.
- Warm services do not establish warm keys or flushed operating-system/image
  caches. Engine key-cache behavior, isolated native CPU stage timings and
  network-wire byte counts remain unqualified. Reported bytes are serialized
  artifacts, and stage timings are request-boundary intervals.
- KIND/local Docker evidence assumes a trusted host. Physical separation,
  host-root resistance, swap/core-collector hardening and the full production
  threat model remain unqualified; the isolation overlay is not a production
  deployment qualification.
- No general model quality, hidden-model support, GPU, CKKS, proof-backed
  computation integrity, remote capacity or synchronous latency guarantee is
  admitted by this decision. Already legitimately disclosed bytes cannot be
  retracted from a recipient.
- Third-party obligations, commercial-service permission and production
  qualification remain separate. Historical M0 restrictions are not rewritten.

## Status and future changes

M01 is administratively closed for the accepted development scope across all
five repositories. This records the completed functional/failure gate for
subsequent roadmap work; it neither activates a profile nor publishes an
acceptance token. Production, production deployment and the foundation profile
remain disabled. No runtime configuration, dependency pin, published component
or permission-verification rule is changed by this closeout.

The original plan and prior records remain historical inputs. A wider envelope,
new release subject, changed trust assumption or production proposal needs a
visible successor decision and its affected qualification. Do not silently
promote this closeout into a stronger assurance or capacity claim.
