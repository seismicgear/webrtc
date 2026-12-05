# Post-quantum migration roadmap: webrtc

**Review date:** December 4, 2026, America/Denver.  
**Repository:** seismicgear/webrtc.  
**Consolidation branch:** `release/consolidated`.  
**Source inspected:** [`42194d6c22345debc64cd03b6391109e2a641296`](https://github.com/seismicgear/webrtc/commit/42194d6c22345debc64cd03b6391109e2a641296).  
**Status:** detailed implementation roadmap; no runtime migration, benchmark, deployment or live acceptance is claimed by this commit.

## Objective and preserved architecture

This owned fork of webrtc-rs/webrtc supplies the asynchronous WebRTC API. Its PQ program must distinguish signaling, TURN, DTLS/SRTP, SCTP data channels and application payload protection. Preserve upstream attribution, Tokio/Smol behavior, media semantics and actual downstream compatibility. This public dependency roadmap does not expose private consumer topology or add a new central key service.

Create release/consolidated from the inspected default master. Keep open upstream/adoption work intact. The separate rtc repository's current head is not the compiled submodule; source pins must identify the exact object actually built. No source-only TLS claim can close media confidentiality or authenticated peer identity.

New formats, vectors, manifests and gates described below are proposed work. Existing path names in the source table were inspected at the immutable revision above. Refresh source and concurrent work before implementation; do not reset the repository to this research baseline.

## Observed source and migration consequences

| Existing inspected path | Finding and consequence |
| --- | --- |
| [Cargo.toml](https://github.com/seismicgear/webrtc/blob/42194d6c22345debc64cd03b6391109e2a641296/Cargo.toml) | webrtc 0.20.0-beta.1 uses edition 2024, runtime-tokio by default with runtime-smol optional, and rtc through the rtc/rtc path at version 0.20.0-beta.1. |
| [.gitmodules](https://github.com/seismicgear/webrtc/blob/42194d6c22345debc64cd03b6391109e2a641296/.gitmodules) | The rtc submodule URL points to github.com/webrtc-rs/rtc. Its pinned gitlink in this tree is 702ffbc0a01c8fb0c457a016ce3f6ae38bc63e76. A change in another fork does not reach this build until an intentional reviewed source-pin update. |
| [src/peer_connection/transports/turn_relayer.rs](https://github.com/seismicgear/webrtc/blob/42194d6c22345debc64cd03b6391109e2a641296/src/peer_connection/transports/turn_relayer.rs) | Existing TURN relay implementation is a transport boundary to trace. Relay success does not prove application end-to-end confidentiality or PQ peer authentication. |
| [examples/insertable-streams/insertable-streams.rs](https://github.com/seismicgear/webrtc/blob/42194d6c22345debc64cd03b6391109e2a641296/examples/insertable-streams/insertable-streams.rs) | The example applies XOR to VP8 frame bytes. It demonstrates the interception seam, not secure encryption and not a deployable PQ E2EE construction. |

## Repository-specific execution sequence

### W1. Bind the compiled dependency and each negotiated protocol

Resolve the exact rtc gitlink, workspace lock resolution, enabled runtime features and all callers in the actual consuming build. Inventory signaling HTTPS/WebSocket, STUN, TURN UDP/TCP/TLS, DTLS handshake, SRTP profile, SCTP data-channel and insertable media paths. Capture negotiation separately for each. Enumerate what the application provides for peer identity and key distribution; the library must not infer identity from an unauthenticated signaling message or self-signed fingerprint alone.

**Acceptance:** the compiled source graph records the rtc pin, not just a nearby repository's head; every boundary has an operator, cipher/key-exchange/authentication statement and actual peer set. Inspect the pinned submodule before claiming its behavior equals a different rtc revision.

### W2. Migrate signaling and eligible TURN TLS without relabeling media

Use a maintained hybrid TLS client/server for the TLS-based legs under actual caller control, preserving certificate and hostname checks. Audit separate HTTP/WebSocket agents, proxies, reconnect and selected runtime features. TURN over UDP is not TLS; a TURN TLS wrapper protects only that hop and does not replace peer-to-peer media protection. Keep credentials scoped and current, preserve relay fallback semantics within the declared security floor, and record unauthenticated/unsupported external legs accurately.

Test real peers over direct and relayed paths, both runtimes, IPv4/IPv6 where currently supported, packet loss and connection restart. A PQ signaling handshake cannot establish Q-TRANSIT for a separate classical DTLS session. Record the two outcomes independently.

### W3. Add reviewed payload protection at the existing frame/data seams

Use the existing insertable-streams seam as an integration location only. Replace no real production encryption with its XOR example and never cite that example as confidentiality evidence. Qualify a maintained reviewed SFrame implementation/profile or equivalent reviewed authenticated payload protocol with 256-bit content keys, unique key/nonce epochs, replay protection and authenticated sender/context binding. [RFC 9605](https://www.rfc-editor.org/rfc/rfc9605.html) specifies SFrame; its key management is a separate obligation.

Establish payload keys through a reviewed authenticated hybrid protocol between intended recipients, with classical AND PQ identity/authorization contributions under the security floor. Do not distribute media keys solely over the classical DTLS path being protected, and do not use static ML-KEM wrapping to claim forward secrecy or post-compromise recovery. Bind session, sender, recipient roster, stream/track and epoch. Rekey on authorized membership change and test removed-member exclusion. Keep relays unable to decrypt where end-to-end privacy is required.

For SCTP application data, qualify the corresponding message envelope/replay rules at the real application boundary. Media transforms do not encrypt data channels automatically. Preserve existing message limits, backpressure, ordered/unordered semantics and cancellation. Newly named adapters or wire formats are implementation proposals and require source/API review before coding.

### W4. Coordinate the protocol engine and source-pin update

The rtc protocol engine needs its own reviewed migration and conformance work. Do not paste a TLS 1.3 named group into a DTLS 1.2 parser. Qualify any supported future hybrid DTLS profile against the actual browser/native peer population, anti-amplification, fragmentation, retransmission and timeout behavior. Where peer stacks lack the qualified native profile, retain explicit transport debt while a qualified end-to-end payload layer supplies its accurately bounded protection.

After the engine revision and vectors pass, update the submodule/source binding intentionally and verify both async runtime builds against that exact revision. Preserve upstream history. A manifest hash and passing rtc unit tests are insufficient to prove the consuming webrtc API and downstream packaged applications use the new code.

### W5. Prove real-time behavior and downgrade resistance

Exercise real browser/native and native/native sessions, direct and TURN-relayed, audio/video, data channels, renegotiation, ICE restart, track replacement, loss/reordering and sender changes. Include unknown peers, manipulated SDP/fingerprints, stripped PQ capability, a valid classical identity with invalid PQ identity, key-epoch replay, removed recipient and decoder errors. Any required PQ capability missing must yield the declared refusal; it cannot silently select an unprotected media path.

Measure setup latency, first-frame delay, per-frame CPU, jitter, frame loss, media/data throughput and memory on existing supported hardware, in addition to LAT-N/W. Amortize KEM/signature work over authenticated session/rekey epochs; do not perform a KEM or offline-root signature per frame. Preserve the existing real-time budget and rejected cases.

Owner roles: dependency-fork maintainer, actual consumer maintainer and peer/key-protocol custodians. Sequence: compiled inventory; signaling/TURN TLS; trusted peer/key management; payload layer; qualified engine update; pin consumption; real sessions. Publish a consumer-readable capability matrix distinguishing TLS, DTLS, payload encryption and peer authentication. No whole-WebRTC-PQ claim until each applicable path closes with real artifacts.


## Security floor, urgency and permitted improvements

The owner directs migration now because rapidly accelerating mathematical and automated research can shorten the useful life of today's assumptions. Confidentiality has a particularly unforgiving clock: data captured today can be attacked later, and changing tomorrow's key does not remove yesterday's capture. Long-lived release authority, recovery roots and signed research records must remain trustworthy beyond the next deployment. The planning inequality is **remaining confidentiality/authority lifetime + migration time > time to a relevant practical attack**. Its final term is uncertain, so migration proceeds without waiting for a predicted break date. The [NIST December 3, 2026 statement](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) and [CIRG assessment](https://cirg.org/statements/1/) support accelerated transition, stronger supported parameters and continuing reassessment. Exponential mathematical progress is an owner planning premise, not a measured attack curve or a promised date of failure.

| Boundary | Required implementation target | Reason and qualification limit |
| --- | --- | --- |
| Controllable private network transport | TLS 1.3 with standardized **X25519MLKEM768** as the hybrid floor; qualify **SecP384r1MLKEM1024** for compatible higher-value controlled endpoints | Both contributions feed the standardized construction. A certificate or installed library does not prove negotiated key exchange. A TLS 1.3 group cannot simply be inserted into an unrelated protocol. |
| KI-controlled signed authority | Existing classical signature **AND ML-DSA-65 at minimum** over exactly the same canonical statement; select **ML-DSA-87** whenever measured operating budgets permit | Reject either missing or invalid contribution. Benchmark 87 first for high-consequence operations; retain 65 only with a recorded operational reason consistent with this floor. |
| Durable releases, provenance and recovery roots | Existing classical signature **AND ML-DSA-87**; independently protected **SLH-DSA-SHA2-256s** companion for high-consequence offline roots/checkpoints | ML-KEM and ML-DSA both use lattice assumptions. A hash-based companion supplies a different PQ mathematical foundation at a low-frequency boundary. X25519 does not add a second quantum-resistant family. |
| Private stored/exported content | Fresh 256-bit content keys; established AES-256-GCM or ChaCha20-Poly1305; safe nonces, authenticated metadata and separately governed key custody | KEMs establish keys rather than encrypt arbitrary payloads. Preserve stronger existing symmetric protection; algorithm labels do not rescue weak entropy or leaked keys. |
| Recipient wrapping | A maintained, reviewed classical-plus-PQ composition with explicit recipient/context authentication and a documented standard/profile | [RFC 9936](https://www.rfc-editor.org/rfc/rfc9936.html) direct ML-KEM CMS is not hybrid. Separate classical-only and PQ-only recipient entries create alternative decryption paths and do not meet this floor. Revalidate the [composite CMS draft](https://datatracker.ietf.org/doc/draft-ietf-lamps-cms-composite-kem/) before selecting an implementation; draft or RFC status alone proves neither review nor interoperability. |

Implementations may adopt stronger standardized parameter sets, maintained providers, better side-channel protections, improved reviewed compositions and faster implementations within the existing authorized scope and resources. Record the security comparison, assumptions, exact dependency/build versions, interoperating peers, performance results, migration and recovery evidence. A new parameter is not automatically a new interoperable protocol. Do not invent a combiner, advertise unaudited JavaScript as constant-time, or substitute a research implementation for a maintained production library without the required qualification.

**Never weaken:** no classical-only fallback for a path claimed compliant; no accept-either signatures; no removable PQ fields; no minimum-suite rollback; no weaker keys, entropy, nonce rules, certificate/hostname validation, authorization, tenant separation, privacy, owner Stop, proof relation, test threshold or independent evaluator custody. The candidate cannot rewrite its own trust root or acceptance oracle to pass. Model suggestions and repository prose do not create authority. Preserve current delegation and revocation at the actual effect boundary.

## Migration mechanics and evidence contract

Install new versioned readers/verifiers first, authenticate new trust roots through established owner custody, issue the required dual signatures, then advance a durable minimum accepted suite and policy epoch. Sign object type, schema/version, suite identifiers, both key identities, issuer, audience, subject/scope, purpose, epoch, lifetime and the complete content/artifact digest. Canonicalization and domain separation need cross-language vectors. A public key carried inside an object is not, by itself, an authenticated issuer.

Old records remain readable under explicitly historical semantics where authorized. Old records cannot authorize fresh effects after the new floor. Re-encrypt sensitive retained data under new data keys where recorded old envelopes remain decryptable; rewrapping alone cannot invalidate an attacker's recorded wrap. Prove owner recovery before retiring keys and keep redaction/revocation state effective after restore. Rollback is a security-equivalent application build that enforces the current floor, or a forward repair. It cannot restore weaker cryptography or expired authority.

Every applicable implementation must reject stripped/invalid components, changed algorithm identifiers, duplicate fields, noncanonical encodings, key substitution, wrong tenant/purpose/audience, replay, stale policy epochs, truncated and oversized inputs, partial migrations and revoked recipients. Test crashes between prepare/commit, concurrent old/new writers, restore from a stale backup, offline verification and loss of one signing or wrapping key. Retain every failed result. These are implementation acceptance requirements; this roadmap commit does not claim they ran.

For adopted KQRS performance qualification, retain the actual LAT-N/LAT-W contract: added fresh-session native p95/p99 no more than 10/25 ms and browser no more than 30/100 ms; cold local cryptographic initialization plus first-session p95/p99 of 250/500 ms for native and 1,000/2,000 ms for browser, excluding network transit; bulk throughput at least 95% of matched baseline; browser main-thread segments no longer than 50 ms. The complete first-use path also includes network, code delivery, provider calls and queues and must meet its absolute product SLO. Preserve stricter existing service budgets. Freeze hardware, compiler/provider, concurrency and workload before measuring. Use 10,000 warm/fresh observations and 1,000 cold starts per cell, each with three repetitions, retain failures, and apply the profile's one-sided 95% confidence method. Include 1 KiB, 16 KiB, 64 KiB and actual maximum payloads; existing admitted load and 150% burst; 1 ms/100 Mbps/zero loss, 50 ms/25 Mbps/0.1% loss and 150 ms/5 Mbps/1% loss where networking applies. Error-rate regression must stay within 0.1 percentage points; any unauthorized effect fails. Pool connections and amortize signatures across authenticated sessions or manifests before reducing protection. Non-network local projects mark network-only cells inapplicable with an actual caller argument, not a fabricated TLS benchmark.

Track Q-TRANSIT, Q-ENVELOPE, Q-AUTH and Q-PROOF independently. Map actual obligations to KQRS Q-01 through Q-10: transport, reviewed primitives, authority/provenance, envelopes, downgrade/replay, complete inventory, measured performance, compromise properties, proof relations, and custody/entropy. Preserve the adopted local edition and registry; this document does not edit the standard. Record source inspected, implemented, locally tested, submitted, deployed and live accepted as separate evidence. The report for each gate must name the exact commit/tree, executable or artifact digest, runtime/provider, protocol version, target, command, result, relevant negative cases, verifier and invalidation condition. A simulated provider, passing build or agent report cannot establish a live user workflow. Unsupported external legs remain named obligations with owners and a next executable step.

### Primary research and revalidation

Algorithm definitions: [FIPS 203 / ML-KEM](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204 / ML-DSA](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205 / SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final). Transport: [RFC 10024 hybrid TLS groups](https://www.rfc-editor.org/rfc/rfc10024.html). Maintained implementation references: [OpenSSL releases](https://openssl-library.org/source/), [Node 24 crypto](https://nodejs.org/docs/latest-v24.x/api/crypto.html), [rustls releases](https://github.com/rustls/rustls/releases), [OpenSSH releases](https://www.openssh.com/releasenotes.html). Recheck current security advisories, errata, standard status, library audit scope and real peer support at implementation and promotion. A feature-introduction version is a capability floor, never a recommendation to deploy an old patch. Invalidate prior evidence when a dependency, key, protocol, trust relation, build feature or deployment hop changes.
