# Conteúdo modularizado

7. Compare artifact hashes for bitwise claims or documented scientific metrics
   and tolerances for scientific claims.
8. Write a new run manifest that references, but does not overwrite, the
   original.

Report the first mismatch with its role, expected value, and actual value.

## Temporary Data Lifecycle

- Write the final artifact and its manifest before deleting request-owned input
  files.
- Keep cleanup in `finally` so failures and cancellation do not leak large
  GRIB2, NetCDF, radar, or observation files.
- Never delete a shared user cache as request cleanup.
- If raw inputs are deleted and the remote source is mutable or short-lived,
  label the run traceable rather than replayable.
- A manifest is small and should normally outlive transient downloads.

## Verification Checklist

- Request intent and resolved data identity are separate.
- Every timestamp is UTC and has explicit semantics.
- Every input has an exact locator, identity metadata, and content hash when
  bytes were materialized.
- Subset rules, inventory identity, byte ranges, and selected coordinates are
  recorded.
- Software versions and result-changing transformations are explicit.
- Final artifacts have size, media type, and SHA-256.
- The claimed reproducibility level matches what can actually be replayed.
- The manifest contains no secrets or machine-specific private information.

## Security & Safety Notes

- Never record credentials, authorization headers, cookies, signed-query
  strings, private bucket names, or secret environment variables.
- Redact user names and unnecessary absolute local paths before sharing a
  manifest.
- Treat a hash as an integrity value, not proof that an untrusted input is safe.
- Validate manifest paths before opening files; do not allow `..` traversal or
  writes outside the intended output directory.
- Keep TLS verification enabled when re-fetching inputs.
- Preserve license, attribution, redistribution, and access restrictions.

## Common Pitfalls

- **ETag was labeled SHA-256 or MD5:** ETag semantics depend on the provider and
  upload method. Store it as identity and compute a real local hash.
- **A model result cannot be recreated:** Initialization and forecast lead were
  collapsed into valid time. Record all three.
- **The same URI returns different bytes:** The remote object was mutable and no
  version or checksum was pinned. Downgrade the claim or retain the input.
- **A GRIB subset differs:** The inventory version, selected rows, or inclusive
  byte ranges were omitted.
- **The artifact hash changes across systems:** The process is scientifically,
  but not bitwise, reproducible. Define and test a numerical tolerance.

## Limitations

- A manifest cannot restore data that was deleted from a mutable source unless
  the input bytes or an immutable archive were retained.
- Exact replay may require licensed software, hardware, or provider access not
  captured in a public manifest.
- Provenance establishes lineage and integrity; it does not establish forecast
  skill, observational truth, or scientific validity.

## Additional Resources

- [W3C PROV overview](https://www.w3.org/TR/prov-overview/)
- [Amazon S3 object metadata](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingMetadata.html)
- [Amazon S3 checksum guidance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html)
- [CF metadata conventions](https://cfconventions.org/)
- [NetCDF Climate and Forecast conventions](https://www.ncei.noaa.gov/products/netcdf)
