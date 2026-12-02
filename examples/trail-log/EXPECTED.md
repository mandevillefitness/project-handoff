# Worked result

## Current goal

Fix CSV export so an embedded comma survives a round trip. Preserve header and field order. [Project scope](PROJECT.md)

## Decision

The maintainer deferred JSON on November 28. [Current state](NOW.md)

## Last verified

The fixture split one note into two fields on revision r17. Verification on the current revision is still open. [Test receipt](evidence/csv-check.txt)

## First action

Rerun the embedded-comma fixture against the current code. If it reproduces, fix CSV serialization and rerun the round-trip check plus the header and field order check. This documentation example uses a fictional test receipt.
