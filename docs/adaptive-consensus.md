# Adaptive Consensus: Reputation-Weighted Dynamic Threshold

> Issue #387 — replaces the fixed M-of-N threshold with a weight-based quorum
> where each signer's influence is proportional to their historical accuracy.

## Overview

The classic M-of-N consensus model treats every signer equally regardless of
track record.  A signer that consistently submits values far from the final
consensus score is just as influential as one that is almost always correct.
The adaptive consensus model corrects this by assigning each signer a **weight**
inversely proportional to their mean absolute deviation from past consensus
outcomes, and requiring accumulated weight (not raw head-count) to exceed an
admin-configurable quorum ratio.

## Key Concepts

### Signer Weight

```
signer_weight(addr) = BASE_WEIGHT / (1 + ema_deviation(addr))
```

Both values are stored in **fixed-point ×10000** units so all arithmetic is
integer-only (no floating point, required for Soroban's deterministic execution
model).  `BASE_WEIGHT = 10000` represents a perfect-accuracy signer.

- A signer with zero historical deviation has weight `10000 / (1 + 0) = 10000` (full weight).
- A signer with `ema_deviation = 5000` (50 score points, normalised) has weight
  `10000 / (1 + 0.5) ≈ 6667`.

### EMA Deviation

After every consensus event the contract updates each participating signer's
deviation tracker via an Exponential Moving Average:

```
new_ema = alpha * |submission - consensus| + (1 - alpha) * old_ema
```

`alpha` is configurable in basis points via `set_accuracy_ema_alpha(alpha_bps)`,
bounded to `[10, 500]` bps.  A small alpha (slow EMA) makes the weight
resistant to short-term gaming.

Non-participating signers' EMA is **not penalised** — missing a round does not
increase their deviation.

### Bootstrap Phase

New signers start with `BASE_WEIGHT` until they have accumulated at least
`MIN_ACCURACY_ROUNDS` (default 5) consensus participation events.  This prevents
a brand-new signer from immediately being assigned a low weight due to a single
outlier submission before the EMA has meaningful data.

### Weight Floor

`set_signer_weight_floor(floor)` prevents any signer's weight from falling below
`floor` regardless of a long run of inaccurate submissions.  This means a
colluding quorum cannot permanently exclude a legitimate signer by pushing its
deviation so high that its vote counts for nothing.

### Effective Threshold

```
effective_threshold = total_active_weight * quorum_ratio_bps / 10000
```

With the default `quorum_ratio_bps = 6700` (67%), a set of three equal-weight
signers (total weight `30000`) requires `30000 * 6700 / 10000 = 20100` of
accumulated weight to reach consensus — i.e. at least two out of three must vote.

## API

| Function | Auth | Description |
|---|---|---|
| `submit_adaptive_vote(signer, wallet, asset_pair, score, ...)` | signer | Accumulate a weighted vote; fires consensus when threshold + epsilon conditions are met |
| `get_signer_weight(signer)` | none | Current dynamically-computed weight |
| `get_signer_ema_deviation(signer)` | none | Stored EMA deviation (fixed-point ×10000) |
| `get_effective_threshold()` | none | Current quorum threshold in weight units |
| `set_accuracy_ema_alpha(alpha_bps)` | admin | EMA smoothing factor [10, 500] bps |
| `set_quorum_ratio(ratio_bps)` | admin | Quorum ratio [1, 10000] bps |
| `set_min_accuracy_rounds(n)` | admin | Bootstrap rounds before EMA is applied |
| `set_signer_weight_floor(floor)` | admin | Minimum weight any signer can have |

## Events

| Topic | Data | When |
|---|---|---|
| `sgn_wt_upd` + signer | `(new_weight, new_deviation)` | After each consensus event, per participating signer |
| `cons_adpt` + wallet + asset_pair | `(consensus_score, total_weight, signer_count)` | When adaptive consensus fires |

## Consensus Flow

```
signer A  ──submit_adaptive_vote(score=72)──►  accumulate vote (weight=9500)
signer B  ──submit_adaptive_vote(score=74)──►  accumulate vote (weight=10000)
signer C  ──submit_adaptive_vote(score=71)──►  accumulate vote (weight=8800)
                                               total_weight = 28300
                                               threshold    = 18961 (67%)
                                               spread       = 3 ≤ epsilon(5)
                                               ✓ CONSENSUS FIRES
                                               weighted_median = 72
                                               update EMA for A, B, C
                                               emit cons_adpt
                                               write RiskScore(score=72)
```

## Security Properties

1. **Gaming resistance** — the EMA alpha lower bound (10 bps) prevents an
   attacker from keeping the EMA frozen by setting it to zero, while the upper
   bound (500 bps) prevents instantaneous weight manipulation via a single
   submission.

2. **Colluding exclusion prevention** — the weight floor ensures no signer can
   be silenced regardless of how many bad rounds they contribute.

3. **Bootstrap safety** — new signers get `BASE_WEIGHT` until enough observations
   accumulate, preventing a bad first submission from permanently handicapping them.

4. **No self-inflation** — a signer cannot inflate their own weight by submitting
   near-consensus values during low-activity periods because the EMA window
   accumulates over *all* rounds, not just recent ones, and is bounded by the
   alpha parameter.
