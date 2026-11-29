# BlindJoin Threat Model

**Status:** Draft · **Version:** 0.2 · signet/testnet, experimental, unaudited

**Canonical for:** security goals, adversary classes, scope, and residual risks.

**Related:** [PROTOCOL.md](PROTOCOL.md) — normative wire spec + the attack→rule mapping · [AUDIT-CHARTER.md](AUDIT-CHARTER.md) — code-level dispositions · [SECURITY.md](../SECURITY.md) — supply-chain posture + vulnerability reporting.

This is the project's threat model: what BlindJoin protects, what it does not, and who it is for. It deliberately claims **less** than "anonymity" — every claim that depends on an open issue is marked. The normative rules that enforce these goals, and the mapping from each attack to the specific rule that answers it, live in [PROTOCOL.md](PROTOCOL.md) under "Attack classes and protocol response."

## 0. Status and maturity

BlindJoin is **experimental software for Bitcoin signet/testnet**, unaudited, under active development. It is not for mainnet or real funds. This document describes the protocol's *intended* security posture; several goals below are **not yet met by the current code** and are marked inline. See the [README](../README.md) and [SECURITY.md](../SECURITY.md).

## 1. What BlindJoin is, and who it's for

BlindJoin is a CoinJoin coordinator and client in which the coordinator is **disposable** and, by design, cannot link who put money in to who took it out. No company, no custody, no permanent directory.

It serves two roles:

- **The operator** runs a coordinator for a while and then shuts it down. They get: no custody of anyone's funds, ever; and a *small persistent footprint* — a coordinator is found through a short-lived DHT record pointing at a Tor hidden service, and once they stop republishing it, it is gone. Running one is not signing up to be a long-lived, named, subpoena-able service.
- **The participant** joins a round to break the on-chain link between their old coins and their mixed coins. They get: no custody risk; and (once the open gaps in §6 are closed) a coordinator that cannot tell their input from their output. In exchange they must manage their own wallet hygiene — see §7.

Typical round: an operator publishes an ephemeral discovery record; participants who have it register inputs, and if the round reaches the minimum size they jointly sign one transaction; then the operator shuts down and the record expires. If the round never fills, no funds move.

The goal is to **minimize how much any single coordinator instance knows, and how long it exists** — not to defeat an adversary who is already watching a specific person.

## 2. What it protects you from — and what it does not

**Protects against:**

- A coordinator **stealing** funds — structurally impossible (G2).
- A coordinator **linking** your input to your output — the design intent (G1), **not yet true against a malicious coordinator**; see §6.
- A passive observer of **some** network links correlating your two connections — mitigated by per-phase Tor circuit isolation (with a timing caveat, §5).

**Does NOT protect against (out of scope):**

- A global passive adversary who observes all Tor traffic — you inherit Tor's own threat model.
- A nation-state, or anyone already targeting **you** specifically (traffic analysis, compelling the operator's machine).
- On-chain analysis of the final transaction — equal-value outputs are visible, and round shape is a fingerprint.
- Information-theoretic anonymity (DC-nets and the like).
- Multi-round on-chain unlinkability when you reuse addresses (#15) or spend toxic change (#13) — this is on the participant and the client, not the coordinator.
- Post-quantum confidentiality of the transport (Tor's PQ rollout is incomplete; store-now-decrypt-later is acknowledged).

Supply-chain integrity is **not** out of scope — it is handled separately in [SECURITY.md § Supply-chain status](../SECURITY.md#supply-chain-status) (SLSA provenance, `cargo audit` merge-gating, SHA-pinned CI). This document does not re-cover it.

## 3. Security goals

| Goal | Statement | Status |
|---|---|---|
| **G1 Unlinkability** | A coordinator MUST NOT be able to link a participant's registered input to its registered output. | **Not met against a malicious coordinator.** Depends on the coordinator-consistency gaps (#10/#11/#12) *and* on signing-key well-formedness (§6). Closing #10–#12 reduces equivocation to the sybil residual but does not, alone, restore G1. Met against an honest-but-curious coordinator that runs the protocol. |
| **G2 No custody** | The coordinator never holds funds; every input signs the full output set under `SIGHASH_ALL`. | **Met by construction.** |
| **G3 Bounded griefing** | A malicious participant can abort a round but cannot do so repeatedly at zero cost, and attribution never breaks G1. | **Met** for the specified mechanisms (hashed ban list, consecutive-blame backoff). |
| **G4 Ephemeral discovery** | Coordinators are replaceable; no permanent named operator is required for the system to function. | **Met** by PKARR + DHT + Tor-hidden-service design. (An availability/architecture property, not a confidentiality one.) |

## 4. Adversary classes

| Adversary | Capabilities | Stance |
|---|---|---|
| **Malicious coordinator** | Full control of the process; chooses round parameters and keys; may equivocate per client; may refuse service. | Cannot steal funds (G2). **Can currently break G1** by serving per-client keys/parameters (#10) or a malformed signing key (§6). Denial of service is an accepted residual — re-discover another coordinator. |
| **Malicious / Sybil participant** | Controls funded UTXOs; may submit malformed data, refuse to sign, double-spend, or flood. | Confined by BIP-322 ownership proofs, verify-before-record, non-replaceable inputs, and the blame/ban machinery. Anonymity-set shrinkage is bounded only economically (`min_participants`). |
| **Partial network observer** | Observes some links, possibly both of a participant's phase connections. | Guard-node input↔output correlation is defeated by per-phase circuit isolation; fine-grained **timing** correlation of the two connections is a residual (§5). |
| **DHT / discovery observer** | Reads the public Mainline DHT record. | Learns that a coordinator exists, its advertised parameters (a fingerprint), its onion address, and its liveness window (publish → expire). Learns nothing about participants, who resolve the record passively. The record is short-lived by design. |
| **Chain analyst** | Observes only the final CoinJoin transaction and the public DHT. | Sees equal-value outputs with no coordinator-held input↔output link. Residual signals: round-shape fingerprint, toxic change (#13), client address reuse (#15). |
| **Global passive adversary** | Observes all Tor traffic. | **Out of scope** — inherits Tor's threat model. |
| **Targeted nation-state** | Traffic analysis, compelling the operator's machine, monitoring a specific user. | **Out of scope** for a non-targeted individual. If you are already of interest, this model does not claim to protect you. |

## 5. In-scope protections (and their limits)

- **RSA blind signatures** (RFC 9474): the coordinator signs a *blinded* token and never sees the output it authorizes — **provided the signing key is the same for everyone and is well-formed** (§6).
- **Separate Tor circuits** for input vs output registration (NORMATIVE). Stops guard-node correlation; does not, by itself, stop fine-grained timing correlation by an observer who sees both connections.
- **`SIGHASH_ALL` + participant-signed inputs:** no custody, no output substitution.
- **BIP-322 ownership proofs;** the script type is derived from the on-chain scriptPubKey, never from the client's claim.
- **Per-round ephemeral RSA keys, dropped at round end.** This is an **integrity/liveness** measure, **not a privacy one** — per issue #14 (closed), zeroizing the key serves no unlinkability function, because blinding is client-side and the key cannot unlink inputs from outputs. It bounds signing-key-recovery exposure (e.g. the Marvin timing advisory); see [PROTOCOL.md](PROTOCOL.md) and [AUDIT-CHARTER.md](AUDIT-CHARTER.md).
- **PKARR / Mainline-DHT discovery** so coordinators appear and disappear with no central directory.
- **Hashed ban list** (leaks no outpoints).

## 6. Known gaps — current, tracked, open

Split by *what* unlinkability they break. The coordinator-side gaps block G1; the on-chain gaps are the participant's and client's to manage and are visible only to a chain analyst.

**Coordinator unlinkability (blocks G1):**

- **#10 / #11 / #12 — key and round-parameter consistency.** The client does not verify it was served the same signing key and round parameters as its peers, so an equivocating coordinator can tag clients and re-link input → output. Proposed design under review: [PR #48](https://github.com/johnzilla/blindjoin/pull/48) (`docs/design/key-consistency.md`). Closing these reduces equivocation to the (separately-bounded) sybil residual.
- **Signing-key well-formedness** (surfaced in the key-consistency review; to be filed as its own issue). Even with #10–#12 closed, the per-round RSA key is coordinator-chosen and currently only parsed, not checked. A malformed key — e.g. an exponent `e` with `gcd(e, φ(n)) > 1`, or a non-semiprime modulus — can defeat the blinding itself. A client-side sanity check (size, oddness, exponent, small-factor trial division) removes the cheap cases but cannot establish well-formedness without factoring, so this stays inside the "unlinkability not met against a malicious coordinator" status until a stronger construction or a trusted-key assumption is adopted.

**On-chain linkage (visible to a chain analyst; client-side):**

- **#15 — address reuse.** The reference client reused CoinJoin output and change addresses across rounds, linking participations on-chain. An interim fix has shipped (per-round derivation index); BIP-352 silent payments is the planned structural fix.
- **#13 — toxic change.** The fixed-denomination construction produces change that links to your input and, when spent together with the mixed coin, links across transactions. Inherent to this construction; a value-credential (homomorphic-amount) redesign is out of scope for this version and is recorded as a known limitation, not a solved problem.

## 7. What you still have to do (participant responsibilities)

The protocol cannot enforce these for you:

- Do **not** reuse addresses across rounds — use a fresh derivation index or a silent-payment flow.
- Do **not** co-spend toxic change with your mixed output; prefer to leave change unspent or handle it separately.
- Obtain the coordinator's discovery record from a source you trust for that session.
- Assume you are **not** already individually targeted — if you are, this tool does not claim to help.

## 8. Accepted residual risks

Full disposition and code-level mitigations live in [AUDIT-CHARTER.md](AUDIT-CHARTER.md); upstream `cargo audit` advisory dispositions are in [`.cargo/audit.toml`](../.cargo/audit.toml). In brief:

- **Single-coordinator availability:** DHT discovery makes coordinators *replaceable*, not Byzantine-fault-tolerant within a round; the remedy for a stalling coordinator is re-discovery of another one. Funds are never at risk (G2).
- **Round-shape fingerprint** visible on-chain.
- **Sybil dilution** bounded economically, not cryptographically.
- A coordinator can **deny service** or selectively register inputs.
- **Cross-identity partition** — a coordinator could present different identities to different clients; visible in discovery, tracked with the key-consistency work.
- **PKARR replay window** (a stale record may briefly resolve to a former address) and **static fee estimation** (dynamic, mempool-aware fees are REQUIRED before any mainnet deployment).

## 9. Operational assumptions (intended use)

- The operator of a temporary coordinator is not already under targeted surveillance.
- Participants obtain the discovery record from the DHT or a side channel they trust for that session.
- Enough honest participants appear during the coordinator's uptime for the anonymity set to be useful.
- The coordinator process is stopped after its window and the record is allowed to expire.

Under these assumptions BlindJoin reduces the persistent target compared with a long-lived public coordinator and — once the §6 coordinator gaps are closed — leaves little useful mapping information on the coordinator itself. It does not claim more.

## 10. Relationship to other designs

BlindJoin keeps a coordinator role (unlike JoinMarket's maker/taker market) but makes that role ephemeral and, once the gaps close, information-poor. Unlike a fixed, well-known coordinator (a single named WabiSabi/Wasabi-style server), discovery is open and records are short-lived, so no permanent directory or operator reputation is required. It does not (in this version) use value credentials, so it retains fixed denominations and their toxic-change limitation (#13).

---

Changes that affect the goals, adversary classes, or scope above MUST update this file. The normative rules that enforce them are in [PROTOCOL.md](PROTOCOL.md); their code-level dispositions are in [AUDIT-CHARTER.md](AUDIT-CHARTER.md).
