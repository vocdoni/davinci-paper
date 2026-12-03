# Pending to review, notes

## Slot-space collisions (63-bit slots)

Slots are derived from the voter's address (`spec.md` §2.2 `slotCtx`, v2's rule):
`slot = 16 + (BE64(SHA256("davinci-slot-v1" ‖ address)[0..8)) mod (2^63 − 16))`,
so the slot space is ~2^63 keys.

**Accidental collisions** are negligible (birthday bound M²/2^64): ~5·10⁻⁸ for a
1M-voter census, ~5·10⁻⁴ for 100M. A collision is detected, not silent: on-chain
census contracts refuse a registration whose slot is taken; off-chain lists must be
checked for duplicate slots by sequencers and clients (§8.2).

**Deliberate collisions** are where 63 bits is thin:

- Targeting one specific voter costs ~2^63 address generations: expensive, not
  out of reach for a state-level attacker.
- Targeting *any* of M voters costs ~2^63 / M: for M = 10⁶ that is ~2^43 trials,
  hours on one GPU.

The attack (spec.md §8.2): grind an address colliding with a victim's slot and
overwrite their ballot. The only defence is the slot-uniqueness check at
registration. With it, the attacker gains at most a denial of registration for one
victim, and only if they register first.

**Open points**

- Off-chain and token-based censuses rely entirely on organizers and verifiers
  enforcing the duplicate-slot rule; nothing in the hash prevents the collision.
  Confirm each census origin has an enforced check (gate 9 covers on-chain
  contracts only).
- Widening the slot range does not help much: the limit is the 160-bit address
  space feeding the hash and the multi-target bound, not the 63-bit output.
  The real fix, if wanted, is deriving slots from a value the attacker cannot
  grind (e.g. the census leaf position or a registry-assigned index).

## Vote-identifier namespace (2^63 keys)

Vote-ID leaves are never removed (§7), and every cast, first vote or revote, consumes
one key in `[N, 2^64)`, N = 2^63. So in theory:

- total casts per election ≤ 2^63;
- total revotes ≤ 2^63 − (number of voters who cast).

This is never the binding limit:

- **Collisions come first.** voteIDs are random 63-bit hashes; after ~2^31.5 ≈ 3·10⁹
  casts a fresh ID hits an existing leaf with noticeable probability. The batch
  program rejects it (voteID must not be in `root_{b−1}`) and the client resamples
  `k`. Nothing breaks, but the namespace is effectively exhausted long before full.
- **Per-batch rate limit.** A slot admits at most one ballot per batch (§5.3).
- **Cost and time.** Each cast is a full package in blob data (~10 KB at ν=8) inside
  a finite voting period.

No lifetime cast cap is set on purpose (§5.3): a demandable budget would hand a
coercer a test. Nothing to change; recorded so nobody reads 2^63 as a designed limit.

## DA cost as a function of the KEM ciphertext size

Moved here from `mathematical-spec.tex`: the batch formula below is an estimate, not a
rule of `spec.md` (the per-warden payload term `c + 96` is a guess at the wrapped share
plus commitment; spec.md §8.6 only says "≈1.2 KB"), and Classic McEliece is a scheme
spec.md §8.6/§15 withdrew, listed only for comparison.

Let `c = |ct_i|` be the KEM ciphertext size, `K` the admitted packages of a batch,
`FW ≤ K` its first writes, `n_f` the active fields and `B = 126,976` the payload bytes
of one blob; a batch may span at most 32 blobs (spec.md §8.6).

```
pkg(c)   = 72 + ν(32 + c + 8·n_f)                      # spec.md §8.6
batch(c) ≈ K·pkg(c) + 8(K + FW) + ν(c + 96) + 32        # estimate
blobs(c) = ⌈batch(c) / B⌉
Kmax(c)  = ⌊(32B − ν(c + 96) − 32) / (pkg(c) + 16)⌋
```

| ν = 8, n_f = 16, K = FW = 256 | c | pkg | batch | blobs | Kmax |
|---|---|---|---|---|---|
| ML-KEM-768 (pinned) | 1,088 B | 10,056 B | 2.59 MB | 21 | 402 |
| HQC-128 | 4,497 B | 37,328 B | 9.60 MB | 76 | 107 |
| HQC-192 | 9,042 B | 73,688 B | 18.9 MB | 150 | 54 |
| Classic McEliece 460896 (withdrawn, §8.6) | 156 B | 2,600 B | 0.67 MB | 6 | 1,552 |

HQC-128 is NIST level 1; the level-matched comparison to ML-KEM-768 is HQC-192.
