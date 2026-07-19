# Duplicate and known-case archive

## Uniswap Calibur expiry / stale validation

- Disposition: duplicate / known-root-cause lane.
- Lesson: expiry and stale-validation variants must be checked against the
  complete production entry path and prior public reports before escalation.

## PancakeSwap Infinity BinPositionManager amountMax surplus

- Disposition: duplicate of public finding #221.
- Lesson: crafted raw payloads redirecting unused `amountMax` surplus are not
  novel without a materially different root cause or deployment path.

## CCA Arbitrum block-time conversion

- Disposition: known fixed SDK bug, no submission.
- Lesson: a public fix and regression test defeat a later report even when a
  new local proof reproduces the historical behavior.

## General publication rule

Only sanitized dispositions are published here. A case is not labeled a
duplicate merely because it resembles another report; the public record must
support the disposition. Rejected-but-not-duplicate findings remain separate
from this archive.
