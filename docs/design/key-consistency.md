# Design proposal: coordinator key / round-parameter consistency (rev 6)

| Field | Value |
|---|---|
| **Status** | Proposed — rev 6; folds in the rev-5 review. Reframes the chain anchor as freshness + crypto-agility defense-in-depth (full width already closes the offline collision); adds a client-side modulus well-formedness check and separates the malicious-key *blinding* concern from `round_id` consistency; makes `parent_round_id` always-present in the canonical encoding; promotes the anchor tip-lag question to a Phase-0 decision. Not yet implemented. |
| **Issues** | [#10](https://github.com/johnzilla/blindjoin/issues/10), [#11](https://github.com/johnzilla/blindjoin/issues/11), [#12](https://github.com/johnzilla/blindjoin/issues/12); unblocks [#15](https://github.com/johnzilla/blindjoin/issues/15); surfaces a new modulus-well-formedness item (§6) to be filed separately |
| **Affects** | [docs/PROTOCOL.md](../PROTOCOL.md) (normative spec, once accepted) |

This is a proposal under review. [docs/PROTOCOL.md](../PROTOCOL.md) remains the
normative specification; nothing here is normative until accepted and merged.

## Problem (#10, #11, #12)

A malicious coordinator can serve a **distinct RSA blind-signing key — or a distinct
`round_id` — to each client**; the unblinded signature at output registration then
identifies the per-client key and re-links input → output.

Enabling state: `round_id` is `Uuid::new_v4()` (commits to nothing, #11); the client's
key check is self-referential (`SHA-256(pk) == hash`, both from the same `/info`);
the PKARR record carries no key commitment; `/info` rides the Alice
(input-registration) circuit.

**Authentication ≠ consistency.** A signature by the coordinator proves a common
*issuer*, not a common *value* — the coordinator holds the identity key and can
certify any number of internally-consistent per-client triples. Closing #10 needs a
channel the coordinator cannot serve divergent values on: peer observation (KC-02,
primary), the DHT record (KC-03, deterrence), multi-fetch probing (depth).

## Key observation

The client already holds an out-of-band-trusted identity key (`--pkarr-pubkey`,
resolved from the DHT) before any round begins. No new trust root. It provides
*authenticity*; the mechanisms below supply *consistency*. Note the boundary (§6):
authenticity + consistency of the key is not the same as *well-formedness* of the key —
the latter bears on the blinding primitive and is treated separately.

## Proposal

### 1. KC-01 — derive `round_id` from canonical parameters (#11)

Byte-exact canonical serialization (fixed order; LE integers; UTF-8 strings; `u8`/`u16`
length prefixes; `sst` in the spec's canonical order). **Rev 5 added** a round-kind
discriminator, the blame parent, and a recent-block anchor; the domain tag is `v2`.
**Rev 6** makes `parent_round_id` always-present (all-zero on fresh rounds):

```
"blindjoin:round-params:v2"   u8 len ‖ wire_version   u8 len ‖ network
u64 denomination_sats   u64 fee_rate_sat_per_vbyte   u32 min_participants
u32 max_participants   u8 len ‖ supported_script_types   u8 len ‖ output_script_type
u16 len ‖ rsa_pubkey_SPKI_DER
u8 round_kind   u8×32 parent_round_id (all-zero when round_kind = fresh)   u8×32 anchor_blockhash
```

```
round_id = RoundId(SHA-256(canonical_params_v2))     // full 32 bytes — no truncation
```

`RoundId` is a newtype over `[u8; 32]`, hex-encoded (64 chars) on the wire and in the
BIP-322 challenge (`blindjoin:round:<hex(round_id)>:utxo:<txid>:<vout>`).

- **Full width (rev 5 — the rev-4 truncation bound was wrong).** Rev 4 kept the
  128-bit UUID width on the claim that each collision trial costs a real RSA-2048
  keygen. That is incorrect: a coordinator searching for two `(params, key)` tuples
  with colliding truncated `round_id`s need not run real keygens at all. Two trial
  families, both ~one hash evaluation each:
  - **Degenerate moduli:** nothing client-side validates that `n` is a product of two
    large primes (confirmed: `client/src/round/input.rs` parses the SPKI with
    `from_spki` and performs no structural check on `n`). A coordinator can construct
    `n` from factors it already knows, derive `d` from the λ(n) it constructed, and
    produce blind signatures that verify perfectly under RFC 9474. Each candidate key
    is microseconds of bigint work, not a keygen. (This same capability has a second,
    larger consequence for the *blinding* primitive — see §6.)
  - **Param variation:** keep one real key and vary non-key canonical fields
    (`max_participants`, …), searching for param-sets whose truncated `round_id`s
    collide. Pure SHA-256 trials.
  At hash cost, a 2⁶⁴ birthday search is feasible hardware work, and the collision is
  exactly what lets per-client keys share one `/round/inputs` view — restoring the free
  input→output link that KC-02 otherwise forces into the funded-sybil residual
  (§KC-02). A 64-bit offline bound is therefore insufficient, and the fix is structural:
  **no truncation.** Full width makes the offline collision bound 2¹²⁸-equivalent work
  at hash cost — infeasible — and removes the keystretching assumption entirely.
- **Anchor block hash — freshness and crypto-agility, not the collision bound (rev 6
  reframe).** The canonical params commit to a recent main-chain block hash
  (`anchor_blockhash`), selected by the coordinator at arm (best block at depth ≥ 1 via
  its existing bitcoind RPC). **With full width the offline collision is already closed
  at 2¹²⁸ (above); the anchor is not what makes it infeasible.** What the anchor buys is
  independent and worth stating precisely:
  - *Freshness / replay-bounding:* the anchor binds each round to a point in chain time,
    so a repeated or stale `round_id` is bounded to within K blocks of the client's tip.
  - *Crypto-agility defense-in-depth:* were SHA-256 collision resistance ever to erode
    below the 2¹²⁸ birthday bound, the anchor makes any collision search
    **non-amortizable** — precomputed pairs against past/future anchors are useless, so
    the search must run online inside the arm→input-reg window. This is the backstop, not
    the primary guarantee.
  Client verification: the anchor must exist on the client's own chain view (the
  wallet's chain source) and be within K blocks of the client's tip — **height-based,
  not wall-clock**, so sparse signet periods do not false-positive. Unverifiable or
  stale → fail closed, skip/rejoin; a mid-round reorg of the anchor block is caught by
  the same check on the next poll (poll pinning, §KC-05). The check is unconditional —
  the wallet's chain view is available on every path the client can spend on; the
  `--coordinator-url` residual (identity trust) is unrelated and unchanged. The tip-lag
  liveness risk (a client behind the coordinator rejecting an honest anchor) is a
  **Phase-0 decision**, not implementation-verify — see §Open questions / Phase 0.
- **Blame-chain commitment (rev 5; always-present field in rev 6).** `round_kind`
  (fresh / blame) and `parent_round_id` are part of the canonical params, so a blame
  round's identity commits to its parent **by construction** — it cannot equal its
  parent's or a sibling's `round_id`, and the coordinator cannot present the same round
  as a "blame continuation" to one client and an unrelated round to another. The
  commitment is **transitive**: the parent id is itself a commitment to the parent's
  params (including *its* parent), so the whole ancestry is bound, not just one hop.
  `parent_round_id` is **always serialized** (all-zero on fresh rounds) rather than
  "present iff blame" — a conditionally-present field in a byte-exact canonical encoding
  is an avoidable footgun; fixed width keeps parsing unambiguous across implementations.
  Current code re-arms with a fresh key after Blame, so no free collision exists today;
  the commitment closes the door against any future key-reuse optimization. Phase-1 note:
  the parent id is **public** data (it was served on `/info` of the failed round), so
  carrying it across the `→ Idle` zeroization chokepoint in a plain field does not
  touch AUDIT-03, which governs *sensitive* state.
- `/info` MUST expose every canonical field verbatim (verify `max_participants`;
  add additively if absent).
- **Sequencing:** keygen before derivation, at the arm edge (but see KC-03 for the
  one-round-ahead variant and its AUDIT-03 interaction). RSA-2048 keygen (~0.1–2 s)
  on the arming path is acceptable; on failure the round stays unarmed and the monitor
  retries.
- **No freshness guard:** a fresh key per round makes `round_id` fresh; a deliberately
  repeated `round_id` only replays an ownership proof that re-proves true ownership of
  a still-unspent UTXO — no gain over the sybil residual. The anchor additionally
  bounds any replay to within K blocks of chain time. Saves cross-invocation client
  state.

### 2. KC-02 — input-set observation: the primary closure (#12; #15 prerequisite)

New endpoint, live from input registration through output registration:

```
GET /round/inputs → [{ outpoint, prevout_spk, chain_derived_script_type, bip322_proof }]
```

**Fetched and verified on the carol circuit, before output registration (rev 4).** The
client fetches `/round/inputs` on the isolated `/info`/poll circuit (carol, §KC-05) and
verifies — *before* it registers its output on bob — that every proof is valid against
`prevout_spk`, every proof's challenge commits to **the `round_id` it derived itself**,
and (once the PSBT is available) every PSBT input is in the observed set. Doing the
verification on carol rather than bob avoids an Alice↔Bob link and the one-shot
output-credential problem entirely (rev 3 tied this to the Bob circuit and then had to
solve a non-linking-gate problem — removed). Because carol is not linked to the input,
the endpoint can be unauthenticated or merely rate-limited; its only cost is a marginal
pre-broadcast disclosure of an input set that goes on-chain within minutes.

**Closure argument — equivocation ⇒ sybil (or liveness failure).** Proofs are unforgeable
and each commits to the `round_id` — hence to the key — its client was served. To show
victim *i* a consistent, broadcastable peer set under a per-client key, the coordinator
must either (a) populate that set with inputs **it controls** — real funded UTXOs with
valid proofs committing to `R_i` — i.e. the **coordinator-sybil attack**, a pre-existing,
separately-bounded residual (per-fake-participant funding cost; anonymity-set damage
bounded by the same `min_anonymity_set` and operator-bot-ratio analysis the threat model
already carries); or (b) manufacture two `(params, key)` tuples whose **full-width**
`round_id`s collide — 2¹²⁸ offline at hash cost (full width, §KC-01): infeasible. The
anchor additionally forecloses offline precomputation, so even a future erosion of
SHA-256 collision resistance leaves only an online, within-window search (§KC-01) —
defense-in-depth, not the primary bound. The remaining alternative — divergent sets
without sybils — is a liveness failure (the shortchanged cohort never broadcasts). Net:
the free, zero-cost tagging channel is closed; what remains is the sybil residual at its
existing price.

This endpoint is also exactly the input-set-before-output-reg machinery #15's BIP-352
silent payments need; the duplicate-`A` mitigation rides on it.

### 3. KC-03 — DHT record pin: timing-dependent deterrence (not closure)

The record gains:

```
"kh": base64(SHA-256(rsa_pubkey_SPKI_DER))     // full 32-byte hash, 44 chars
```

**Factual correction (rev 2 was wrong):** today only `st` changes between publishes —
`ds` and `mp` are static config — and republish runs on the ~300 s heartbeat
(`run.rs`, DISC-03), not at round arm. KC-03 therefore requires **new behavior:**
republish with the fresh `kh` tied to round arming.

**Timing tension, stated honestly:** round cadence and DHT propagation are both
minutes-scale, so a client resolving at join frequently holds the previous round's
record → mismatch → re-resolve → possibly skip the round. Honest flapping dilutes the
abort-as-signal deterrence. Mitigations: (a) generate the next round's key and publish
its `kh` at the **Idle edge, one round ahead**, giving propagation the idle + input-reg
windows; (b) bounded re-resolve (e.g. 5 attempts, 5 s apart), then skip-and-rejoin;
(c) multi-node resolve against withholding. Residual cost accepted: this is why KC-03
is ranked deterrence — the deterministic closure is KC-02.

**AUDIT-03 interaction (rev 4).** The one-round-ahead key in (a) is generated at
the previous round's `→ Idle` edge, so it **must survive** that transition — but `→ Idle`
sets `RoundStateInner = None`, which is the single AUDIT-03 zeroization chokepoint
(and the subject of #14). The pre-generated next-round key therefore **cannot live in
`RoundStateInner`**; it needs a separate, explicitly-scoped field with its own
`ZeroizeOnDrop` and a documented lifetime (generated at Idle → promoted into the round
at arm → zeroized at the following `→ Idle`). Design this up front in Phase 1; it
touches the exact invariant #14 is about. If the separate-slot lifetime proves awkward,
fall back to keygen-at-arm (KC-01 sequencing) and accept weaker KC-03 propagation — KC-02
is unaffected either way.

**Why full-width `kh` (rev 5 — same correction as KC-01):** a coordinator hunting two
keys that share a truncated published pin faces the same cheap trials as §KC-01
(degenerate moduli; hash-cost search) — a 128-bit truncation would again be a feasible
2⁶⁴ offline birthday. The record pin has no chain anchor to lean on, so full width is
the load-bearing choice: 2¹²⁸-equivalent work at hash cost, infeasible. Budget: apply
the spec's size-compaction decision if the worst case crosses the 220-byte warning;
update the CI pin test.

### 4. KC-04 — identity-key certificate: authenticity + evidence

```
cert_msg = "blindjoin:round-cert:v1" ‖ u64 round_epoch ‖ round_id_bytes   // round_id_bytes: 32 (rev 5)
cert     = Ed25519_sign(identity_key, cert_msg)        // /info carries cert + round_epoch
```

`round_epoch` is a per-coordinator monotonic round counter (exposed on `/info`, bound
into the cert — **rev 4**). Verified against the **out-of-band `--pkarr-pubkey`** — never
a key learned from `/info` (rev 1's `/info`-carried pubkey is dropped: it recreates the
self-referential check one level up). The domain tag blocks PKARR-packet-signature
replay as a cert.

Buys: round authenticity, and **two valid certs over the same `round_epoch` with
divergent `round_id`s = provable *concurrent* equivocation** that burns the identity.
The epoch is what makes this evidence: without it (rev 3), two divergent-`round_id`
certs are indistinguishable from two normal *sequential* rounds. A coordinator can still
try distinct epochs for concurrent victims to dodge the evidence, but that diverges what
honest peers observe (KC-02) and is itself anomalous. Does not buy consistency (the
coordinator holds this key) — KC-04 is evidence/authenticity, KC-02 is closure.

### 5. KC-05 — circuit hygiene + poll pinning

- Third isolated Tor handle (**"carol"**) for `/info`, all polls, and `/round/inputs`
  (§KC-02); alice = input reg, bob = output reg (CLI-05 extended). Resource note: three
  persistent isolated handles = three guard selections per client process — modest,
  accepted.
- **Poll pinning:** pin `(round_id, pk_der)` at first `/info`; every later poll in the
  round must match; mismatch → abort (closes mid-round key rotation).

### 6. KC-06 — modulus well-formedness (rev 6; adjacent scope, tracked separately)

The degenerate-modulus capability in §KC-01 is used there only as a collision-trial-cost
argument. It has a second, larger consequence that is **not** about `round_id`
consistency and must not be conflated with it: it bears on the **blinding primitive**.

RFC 9474 blindness assumes the signer's key is well-formed. A coordinator that chooses
the per-round RSA key can defeat blindness directly — e.g. pick `e` with
`gcd(e, φ(n)) > 1`, so `r ↦ rᵉ` is no longer a bijection on `Z_n*` and the blinded value
`m · rᵉ mod n` leaks coset structure that links a blinded registration to its later
unblinded (message, signature); or use a non-semiprime / structured `n`. The client
today performs no check on `n` beyond `from_spki` parsing after the self-referential hash
check (`client/src/round/input.rs`). The key is per-round and coordinator-chosen, so the
RFC's own mitigation — obtain the key from a trusted source or require a well-formedness
proof — is absent by construction here (the identity key + `kh` give *authenticity* of
the served key, not *well-formedness*).

**Rev 6 adds a cheap client-side sanity check** at key ingestion: modulus bit-length at
the expected size (e.g. ≥ 2048, high bit set), `n` odd, `e` a sane public exponent
(odd, `> 1`, typically 65537), and small-factor trial division of `n` against the first
few thousand primes. This removes the trivially-degenerate families (small-factor `n`)
and the cheapest blinding attacks.

**Honest limit — not a closure.** Trial division cannot establish that `n` is a product
of exactly two primes, and the client **cannot** verify `gcd(e, φ(n)) = 1` without
factoring `n`. A determined coordinator can still craft a structurally-valid-but-malicious
key. So the sanity check raises the bar and kills cheap attacks, but it does **not**
restore unlinkability against a malicious coordinator — that remains the existing
threat-model residual ([docs/PROTOCOL.md § Known gaps](../PROTOCOL.md#known-gaps-and-open-issues):
"unlinkability not met against a malicious coordinator"). This item should be filed as
its own issue (modulus / key well-formedness vs blinding), cross-referenced from here,
rather than counted among #10/#11/#12. The sanity check is client-side only — **no wire
change** — and can ship independently of the 0.3.0 cluster.

### 7. Double-fetch probing — depth only

Optional; defeasible by time-slicing (stable key within short windows). Never counted
toward closure.

## Scope and compatibility

- **PKARR path:** protected. **`--coordinator-url`:** no anchor; trust-the-operator
  (charter residual, unchanged).
- **Wire (rev 5 — breaking, not additive):** `WIRE_VERSION` 0.2.0 → **0.3.0** with a
  **changed `round_id` wire type** (UUID → 32-byte hex newtype), additive record + `/info`
  fields (`round_epoch`, `cert`, `round_kind`, `parent_round_id` (always present),
  `anchor_blockhash`), and the new `/round/inputs`. There is no lenient-parse path for
  the old `round_id` type; the version gate below is the compatibility mechanism.
- **Modulus sanity check (§6):** client-side only, no wire change; ships independently.
- **`/round/inputs` access (rev 4):** fetched on carol, unauthenticated or rate-limited.
  Decoupling verification (carol) from output registration (bob) removes rev 3's
  gate-credential-linkability problem; the only cost is marginal pre-broadcast disclosure
  of a soon-public input set.
- **Version gate — default ON:** a 0.3.0 coordinator MUST reject clients not attesting
  `X-Blindjoin-Wire-Version ≥ 0.3.0`. Otherwise 0.2.0 clients silently participate
  unprotected and a downgrade dynamic exists. New clients + 0.2.0 coordinators: **fail
  closed**. Deploy order: coordinators first.

## Residuals (explicitly not closed)

1. **Coordinator sybil** — the explicit floor: KC-02 reduces equivocation *to* it; the
   zero-sybil collision bypass is closed by construction (full-width `round_id`, §KC-01;
   anchor as defense-in-depth). Bounded as before (funding cost per fake participant;
   `min_anonymity_set`; bot-ratio analysis).
2. **Malicious-key blinding break (§6)** — a crafted-but-structurally-valid modulus/
   exponent can defeat blindness; the client's sanity check removes cheap degenerate
   families but cannot verify `gcd(e, φ(n)) = 1` without factoring. Unchanged within the
   existing "unlinkability not met against a malicious coordinator" residual; tracked as
   its own issue.
3. **Cross-identity partition** — visible in discovery; separate threat-model entry.
4. **Record time-shift + propagation flapping** (KC-03) — deterrence with diluted signal
   under adverse timing; deterministic closure is KC-02.
5. **DHT-node withholding/staleness** — DoS-class; multi-node resolve.

## Open questions (Phase-0 decisions + implementation-verify)

1. **(Phase-0 decision)** Anchor recency: the bound K, the depth ≥ 1 selection rule, and
   a **two-sided** tip-lag tolerance — a client behind the coordinator must not reject an
   honest anchor (bound K from both sides, or require sync-before-join). On signet with a
   lagging light-client backend this is a liveness risk, not a tuning detail; resolve
   before Phase 1.
2. `pkarr::Keypair` raw Ed25519 signing; else `ed25519-dalek` from the same seed,
   domain-tagged per §KC-04.
3. `/info` completeness (`max_participants`, `round_epoch`, `round_kind`, `parent_round_id`,
   `anchor_blockhash`).
4. Record size vs the 220-byte warning; compaction decision; CI pin test update.
5. Pre-generated next-round key vs the AUDIT-03 zeroization chokepoint (§KC-03) — confirm
   the separate-slot lifetime, or fall back to keygen-at-arm.
6. #15 sequencing on the same endpoint; duplicate-`A` check rides along.
7. Modulus sanity-check parameters (§6): trial-division prime bound, accepted modulus
   sizes, accepted `e` set — and whether to file/ship it ahead of the 0.3.0 cluster.

## Implementation plan (phased)

- **Phase 0 — spec + decisions:** canonical encoding v2 (incl. `round_kind` /
  always-present `parent_round_id` / `anchor_blockhash`), full-width `round_id`
  derivation, anchor selection + client verification steps **and the two-sided K bound
  (open Q1)**, `kh` field + arm-tied republish, `round_epoch`, cert format,
  `/round/inputs` + carol fetch, verification steps, compat matrix, threat-model goal-1
  language ("equivocation reduced to the sybil residual for PKARR-path clients"). File
  the §6 modulus-well-formedness issue.
- **Phase 1 — coordinator:** keygen (at-arm, or one-round-ahead with the separate
  zeroize-scoped slot) + `kh` publish; anchor fetch at arm; kind/parent tracking through
  Blame → re-arm (parent id is public data — plain field, not AUDIT-03-sensitive);
  derived full-width `round_id`; `round_epoch`; domain-tagged cert; `/round/inputs`;
  version gate ON. (`round/state.rs`, `round/manager.rs`, `round/blame.rs`,
  `api/handlers.rs`, `run.rs`, `discovery/pkarr_pub.rs`, `shared/src/protocol.rs`.)
- **Phase 2 — client:** carol circuit; recompute `round_id`; anchor check against the
  wallet's chain view (fail closed when unverifiable); cert vs pinned identity;
  `kh` vs re-resolved record; poll pinning; input-set verification on carol before output
  registration; **modulus well-formedness check at key ingestion (§6)**; fail-closed on
  0.2.0. (`round/input.rs`, `round/output.rs`, `http.rs`, `tor.rs`, `discover.rs`,
  `wallet.rs` chain source.)
- **Phase 3 — tests + dispositions:**
  - `round_id_derivation_is_canonical` (byte-exact proptest over the v2 encoding,
    incl. kind/parent/anchor; parent-field all-zero on fresh)
  - `blame_round_id_commits_to_parent` (≠ parent, ≠ sibling, deterministic given parent)
  - `distinct_params_yield_distinct_ids` (proptest sanity)
  - `client_rejects_stale_anchor`; `client_rejects_unknown_anchor`;
    `client_accepts_anchor_within_lag_bound` (two-sided K)
  - `client_rejects_round_id_not_matching_params`
  - `client_rejects_certificate_not_signed_by_pinned_identity`
  - `client_rejects_cross_protocol_signature`; `cert_binds_round_epoch`
  - `client_pins_round_key_across_polls`
  - `record_kh_matches_served_key`; `record_republishes_kh_at_arm`
  - `client_skips_round_on_kh_mismatch_and_rejoins_after_republish`
  - `equivocation_requires_sybil_fill` (test-seam coordinator serves a distinct key with
    an honest peer visible → client aborts on the peer's divergent-`round_id` proof)
  - `input_set_commitments_match_round_id`; `psbt_inputs_subset_of_observed_set`
  - `input_set_verified_on_carol_before_output_reg`
  - `client_rejects_small_factor_modulus`; `client_rejects_undersized_modulus`;
    `client_rejects_bad_exponent` (§6)
  - `old_record_fail_closed`; `coordinator_rejects_pre_030_clients`
  - `round_id_changes_when_key_changes`
  - `pregenerated_key_zeroized_on_following_idle` (if the one-round-ahead slot is adopted)
  - Issues: #10 closed by KC-02 (primary) + KC-03/KC-04 (deterrence/evidence); #11 by
    KC-01; #12 by KC-02; §6 filed separately. CHANGELOG Reported-by.

## What this closes (honest accounting)

- **#11** — KC-01 v2: `round_id` is a full-width, recomputable commitment to parameters
  + key + round kind/parent (transitive over the blame chain) + chain anchor. No
  truncation and no keystretching assumptions; the collision bound is 2¹²⁸-equivalent
  offline work, with the anchor as a non-amortizable crypto-agility backstop.
- **#10** — **KC-02 is the closure:** per-client-key equivocation is reduced to the
  coordinator-sybil residual, which the threat model already bounds. The one zero-sybil
  bypass — a manufactured `round_id` collision — is closed by construction (full width,
  §KC-01), not by a priced assumption; the anchor is defense-in-depth. KC-03 adds
  timing-dependent deterrence (propagation cost stated), KC-04 adds authenticity and
  epoch-bound burnable evidence. No single mechanism suffices; the sybil residual is the
  floor and is not new.
- **#12** — closed by KC-02 (peer observation is the deterministic layer).
- **#15** — prerequisite (input set before output registration, on carol) delivered;
  silent payments tracked separately.
- **Modulus well-formedness (§6)** — **not closed:** the sanity check kills cheap
  degenerate families but cannot restore blinding against a malicious coordinator. Stays
  inside the existing unlinkability residual; filed as its own issue.
- Not addressed: cross-identity partition, #13, direct-path trust.

## Revision history

- **rev 6** — rev-5 review folded in: anchor reframed as freshness + crypto-agility
  defense-in-depth (full width, not the anchor, closes the offline collision);
  §6 (KC-06) added, separating the malicious-key *blinding* concern from `round_id`
  consistency and adding a client-side modulus sanity check with an explicit non-closure
  statement; `parent_round_id` made always-present (all-zero on fresh) to keep the
  canonical encoding unambiguous; blame-chain transitivity stated; anchor tip-lag
  promoted to a Phase-0 two-sided-bound decision.
- **rev 5** — PR-48 review folded in: full-width `round_id` (rev 4's keystretching bound
  was incorrect — degenerate moduli and param variation reduce collision trials to hash
  cost, at which 2⁶⁴ offline is feasible); `anchor_blockhash` in the canonical params;
  `round_kind` + `parent_round_id` blame-chain commitment; `kh` justification corrected
  the same way; wire bump restated as breaking.
- **rev 4** — round_id collision bound restated; cert epoch binding; `/round/inputs` on
  carol; pre-generated-key vs AUDIT-03.
- **rev 3** — KC-02 as primary closure; DHT pin as deterrence; cert as evidence.
- **rev 2/1** — earlier constructions; rev 1's identity-signature-as-closure withdrawn
  (authentication ≠ consistency).
