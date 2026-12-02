# Conteúdo modularizado


## Output Contract

Return a traceable analysis with:

1. the radar site or satellite platform, product, channel/moment, scan interval,
   region, and time range;
2. the preprocessing, calibration, geolocation, quality masking, and temporal
   alignment steps;
3. the observed feature locations, structure, motion, and evolution with the
   supporting pixels or beams identified;
4. a clear separation between direct measurements, derived indices, and
   meteorological interpretation;
5. uncertainty, alternative explanations, and coverage limitations;
6. figures or maps that preserve timestamps, color scales, units, and source;
7. provenance for the raw or materialized products and every derived artifact.

Avoid a report that says only "severe storm," "heavy rain," or "rapidly
developing convection" without a location, time, measured proxy, and evidence
beneath the label.

## Verification Checklist

- Radar site or satellite platform and product metadata are confirmed.
- Scan start/end time, retrieval time, and analysis time are distinct.
- Geolocation, projection, scale/offset, calibration, and quality flags are
  applied.
- Beam height, beam width, range, terrain, attenuation, and radar artifacts are
  considered where relevant.
- Satellite channel meaning, scan mode, daylight dependence, and parallax are
  considered.
- Radar and satellite claims remain separate unless their alignment and
  complementary evidence are explicit.
- Feature tracking uses multiple scans and reports its motion assumptions.
- Derived products include units, thresholds, coverage, and uncertainty.

## Security & Safety Notes

- Use only public or authorized radar and satellite products.
- Do not expose AWS credentials, signed URLs, private bucket names, tokens, or
  restricted provider metadata in reports or logs.
- Treat filenames, metadata, and product attributes as untrusted input; validate
  them before constructing paths or visualizations.
- Bound scan counts, image sizes, decoding concurrency, and generated artifact
  resolution.
- Preserve NOAA, NEXRAD, GOES, and other provider attribution and license terms.

## Common Pitfalls

- **The file creation time was used as measurement time:** A delayed or
  reprocessed product was placed at the wrong point in a storm timeline. Parse
  scan start and end time.
- **A cold cloud top became a hail claim:** An infrared proxy was treated as a
  direct hail measurement. State the proxy and supporting evidence.
- **Radar and satellite features did not line up:** Scan intervals, parallax,
  geolocation, or beam height were ignored. Align the observations first.
- **A reflectivity pixel became a rain rate:** A threshold or lookup relation
  was used without its assumptions and uncertainty. Keep the measured quantity
  separate from the estimate.
- **A storm “rapidly intensified” from two frames:** A gap, feature mismatch, or
  inconsistent threshold was mistaken for growth. Use a longer sequence and
  tracking evidence.
- **Radar mosaics hid artifacts:** Values were averaged across sites or a blocked
  beam was treated as a complete field. Retain quality and source information.

## Limitations

- Radar and satellite products are remote-sensing observations with sampling,
  calibration, attenuation, parallax, and coverage limitations.
- A single product cannot uniquely identify every convective or microphysical
  process.
- Historical gaps, instrument outages, scan strategy changes, and provider
  product changes cannot be repaired by interpretation alone.
- This skill does not retrieve products, perform numerical model comparison, or
  replace official warning and emergency-management guidance.

## Additional Resources

- [NOAA Radar Operations Center interface documents](https://www.roc.noaa.gov/wsr88d/BuildInfo/Files.aspx)
- [NOAA NEXRAD on the AWS Registry of Open Data](https://registry.opendata.aws/noaa-nexrad/)
- [NOAA GOES on the AWS Registry of Open Data](https://registry.opendata.aws/noaa-goes/)
- [NOAA GOES-R documents](https://www.ospo.noaa.gov/resources/documents/goes-r.html)
