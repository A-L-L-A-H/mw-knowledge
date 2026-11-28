# @moonwitness/knowledge

Offline, typed structural contracts for the XIV core knowledge record envelope,
explicit canonical identity resolution, and PROV-inspired provenance graphs.

## What it does

Provides canonical JSON Schema (Draft 2020-12) contracts for knowledge records,
identity resolution (`mw:<kind>:<token>`), PROV-inspired provenance graphs, and
source artifact manifests. Exports TypeScript type guards, validators, and a
standalone dataset validator CLI.

## Quick start

```bash
# Install dependencies
bun install

# Build the package
bun run build

# Run typecheck
bun run typecheck

# Run tests
bun test

# Validate a dataset (after build)
node scripts/knowledge/validate.mjs path/to/dataset

# Create a snapshot digest (after build)
node scripts/knowledge/snapshot.mjs path/to/dataset
```

## Verify

```bash
bun run build
bun run typecheck
bun test
```

## Configuration

No runtime configuration required. All contracts are compile-time TypeScript
types and JSON Schema files under `schemas/`.

## Notes

- The JSON Schema at `schemas/knowledge-record.schema.json` is the canonical
  Draft 2020-12 contract.
- Canonical ontology and corpus version registry lives in `ontology/`.
- The standalone dataset validator requires a prior `bun run build`.
- Source artifact manifests require exact SHA-256 and byte length.
- Visibility values follow the accepted K0-005 vocabulary.
- Rights clearance remains a separate gate; structural validity does not
  establish legal permission or authorize a release.