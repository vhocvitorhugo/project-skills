---
name: weather-data-reproducibility
description: "Record and verify provenance manifests for weather-data inputs and derived artifacts, including object identity, selections, software versions, transformations, and hashes."
category: data
risk: safe
source: self
source_type: self
date_added: "2026-09-24"
author: ShianMike
tags: [weather, reproducibility, provenance, checksums, grib2, netcdf]
portable: true
tools:
- claude-code
- cursor
- gemini-cli
- codex-cli
- antigravity
---
## Portabilidade

Esta skill é **agnóstica de IDE**: funciona em qualquer agente que carregue `SKILL.md` (Claude Code, Cursor, Codex, Gemini CLI, Antigravity, etc.). Substitua placeholders como `<agent-skills-dir>`, `<agent-project-dir>` e `<context-agent>` pelos caminhos do **seu** workspace.



# Weather Data Reproducibility

## Overview

Create a compact provenance manifest that identifies the exact weather inputs,
subsets, software, transformations, and output artifacts used by a run. Verify
the manifest before claiming that a result can be replayed or reproduced.

This skill records and checks lineage. It does not discover or download data by
itself; pair it with the appropriate model, observation, radar, or satellite
fetching skill.

## When to Use This Skill

- A map, sounding, time series, dataset, or benchmark must be auditable.
- Weather inputs came from mutable URLs, mirrors, byte-range subsets, or caches.
- A result must distinguish model initialization, forecast lead, and valid time.
- Temporary GRIB2, NetCDF, radar, satellite, or observation files will be
  deleted after processing.
- Two outputs differ and their inputs or processing environment must be compared.
- A publication or release needs machine-readable data and software provenance.

Do not claim bit-for-bit reproducibility merely because a source URL and run
time were logged.

## Reproducibility Contract

Decide which claim the workflow supports:

- **Traceable:** The source and processing history can be audited.
- **Replayable:** The same identified inputs can still be retrieved and the
  recorded procedure can be rerun.
- **Bitwise reproducible:** The rerun is expected to produce identical bytes in
  a pinned environment.
- **Scientifically reproducible:** Equivalent inputs and methods produce the
  same scientific conclusion within a stated tolerance.

Record the intended claim and its tolerance. Mutable remote objects, floating
software versions, lossy images, parallel reductions, and platform-dependent
code can make the stronger claims impossible.

## Minimum Manifest

Use a versioned JSON document. Keep request intent separate from the source that
was actually resolved.

```json
{
  "schema_version": 1,
  "created_utc": "2026-09-18T09:00:00Z",
  "claim": {"level": "replayable", "tolerance": null},
  "request": {
    "dataset": "hrrr",
    "product": "prs",
    "requested_valid_time": "2026-09-18T12:00:00Z",
    "variables": ["temperature", "relative_humidity"]
  },
  "resolved": {
    "initialization": "2026-09-18T06:00:00Z",
    "forecast_hour": 6,
    "valid_time": "2026-09-18T12:00:00Z",
    "provider": "aws"
  },
  "inputs": [
    {
      "role": "pressure_fields",
      "uri": "s3://bucket/exact-object-key",
      "object_identity": {
        "etag": "opaque-identity",
        "last_modified": "2026-09-18T07:01:02Z",
        "size_bytes": 987654321
      },
      "selection": {
        "inventory_uri": "s3://bucket/exact-object-key.idx",
        "inventory_sha256": "HEX_DIGEST",
        "byte_ranges": [[1000, 1999], [5000, 6999]]
      },
      "materialized_sha256": "HEX_DIGEST"
    }
  ],
  "processing": {
    "software": {"application": "1.2.3", "python": "3.13.7"},
    "parameters": {"point": [35.22, -97.44], "nearest_method": "model-aware"},
    "transformations": ["decode GRIB2", "convert K to degC"]
  },
  "artifacts": [
    {
      "path": "sounding.png",
      "media_type": "image/png",
      "size_bytes": 123456,
      "sha256": "HEX_DIGEST"
    }
  ]
}
```

Use `null` for an intentionally absent value and omit fields whose meaning is
unknown. Never fill a required-looking field with a guess.

## Identify Every Input

For each remote object or API response, record as available:

- provider, dataset, endpoint, bucket, and exact key or immutable URL;
- version ID, generation number, release, or dataset revision;
- ETag as opaque object identity, `Last-Modified`, and content length;
- provider-supplied checksum and checksum algorithm;
- a locally computed SHA-256 for downloaded or materialized bytes;
- response media type and content encoding;
- retrieval time and successful fallback provider;
- license or attribution identifier when required.

An S3 ETag is not always an MD5 digest, particularly for multipart or encrypted
objects. Store it for identity and compute a cryptographic content hash when
the actual bytes must be verified.

## Record the Selection

The source object alone is insufficient when only part of it was used. Record:

- GRIB2 inventory URI and inventory content hash;
- exact inventory rows, search expression, and inclusive byte ranges;
- Zarr group, array names, chunk keys, and coordinate slices;
- API query parameters and a hash or retained copy of the raw response;
- station identifier scheme and observation time interval;
- radar site/product and scan interval;
- satellite platform, product, sector, channel, and scan interval;
- requested coordinates plus the actual selected grid point and distance.

Preserve the order in which selected binary ranges were assembled. Hash the
materialized subset separately from the full remote object's identity.

## Record Weather Time Semantics

Use explicit UTC timestamps and name their meaning:

- models: initialization, forecast lead, and valid time;
- station observations: observation, correction, and ingestion time;
- radar: volume or product scan start and end;
- satellite: scan start, scan end, and file creation time;
- retrieval: when the client fetched the metadata and bytes.

Do not replace these with one ambiguous `timestamp` field. Record the calendar
and leap-second handling if the source or application requires it.

## Record Processing and Environment

Capture only details that can change the result:

- application version and source commit, including dirty-tree status;
- decoder and scientific library versions;
- runtime and operating-system or architecture details when relevant;
- command arguments or structured parameters;
- unit conversions, QC decisions, interpolation, coordinate selection, and
  aggregation rules;
- deterministic random seed when randomness is present;
- container image digest or environment lock-file hash when available.

Do not dump an entire environment full of unrelated packages merely because it
is easy. Prefer a lock file plus the versions of software that actually touched
the data.

## Hash and Write Atomically

The Python standard library is sufficient for local artifact hashes and a
canonical, atomically replaced JSON manifest:

```python
import hashlib
import json
import os
import tempfile
from pathlib import Path


def sha256_file(path, chunk_size=1024 * 1024):
    digest = hashlib.sha256()
    with Path(path).open("rb") as handle:
        for chunk in iter(lambda: handle.read(chunk_size), b""):
            digest.update(chunk)
    return digest.hexdigest()


def write_manifest(path, manifest):
    path = Path(path)
    payload = json.dumps(
        manifest, ensure_ascii=False, sort_keys=True, separators=(",", ":")
    ) + "\n"
    # Destination parent must be an owned, trusted directory, without symlink components.
    parent = path.absolute().parent
    if any(p.is_symlink() for p in [parent, *parent.parents]):
        raise ValueError("Symlinked manifest parent")
    fd, temporary = tempfile.mkstemp(prefix=".manifest-", dir=parent)
    try:
        with os.fdopen(fd, "w", encoding="utf-8", newline="\n") as handle:
            handle.write(payload)
            handle.flush()
            os.fsync(handle.fileno())
        os.replace(temporary, path)
    finally:
        if os.path.exists(temporary):
            os.unlink(temporary)
```

Hash artifacts only after their writers are closed. If the manifest itself must
be signed, sign the canonical bytes using the project's established signing
workflow rather than inventing a custom scheme.

## Verify and Replay

Before replay:

1. Validate the manifest schema version and required fields.
2. Re-resolve every immutable object identity. Fail if an object changed unless
   the reproducibility contract explicitly permits an equivalent replacement.
3. Download or locate inputs and compare size plus a real checksum.
4. Reapply the recorded selection and confirm the materialized subset hash.
5. Recreate the pinned processing environment and transformations.
6. Produce artifacts in a new output directory.
## Referências complementares

Material extenso em `references/extended.md` (carregar `[Sob demanda]`).
