# Conteúdo modularizado

For static output, verify the actual rendered file—not only the plotting call.
Open or inspect the image and confirm:

- nonblank data and expected radar coverage;
- correct orientation and site position;
- readable labels, units, timestamp, and color bar;
- no clipped legends or accidental all-background panels;
- correct color limits and no unintended missing-data substitution;
- aspect ratio that does not distort distance;
- file format, dimensions, and checksum for publication workflows.

For interactive output, also test zoom, time selection, product switching, and
the behavior when a sweep or scan is unavailable.

Record the plotting-library versions, projection, transformations, display
limits, masks, output path, and input identity. Pair the figure with
`weather-data-reproducibility` when it must be regenerated later.

## Output Contract

Return or publish:

1. the requested image, animation, or interactive view;
2. the exact site or mosaic domain, provider, product or moment, sweep if
   applicable, and UTC/valid time shown;
3. units, color range, missing-data policy, and quality masks;
4. projection, native grid or beam/sampling geometry, and processing
   transformations;
5. verified output path or attachment and its media type;
6. limitations that materially affect interpretation.

Do not return a plot without enough metadata for another analyst to understand
what is being displayed.

## Verification Checklist

- Site, product, moment, time, and sweep are verified from decoded metadata.
- Units, calibration, scale/offset, and missing values are applied correctly.
- PPI geometry uses the radar location and correct projection.
- Velocity uses a meaningful diverging scale and is labeled radial.
- Sweep selection states the elevation and target or beam height.
- Cross-sections disclose interpolation and source volumes.
- Animation frames are ordered, aligned, and consistently scaled.
- Invalid gates are masked rather than plotted as real weak echo.
- The rendered artifact was visually inspected after export.

## Security & Safety Notes

- Plot only public or authorized radar products.
- Do not expose credentials, signed URLs, private bucket names, or sensitive
  station details in images or logs.
- Treat metadata and product names as untrusted input; escape labels and use
  controlled output paths.
- Bound image dimensions, animation frame count, interpolation work, and memory
  use.
- Preserve provider attribution and do not imply NOAA endorsement.

## Common Pitfalls

- **The reflectivity map is displaced:** Fixed display coordinates or the wrong
  radar origin were used. Reproject the polar data explicitly.
- **Velocity colors imply storm motion:** Diverging radial velocity was
  interpreted as a full wind vector. Label the quantity as radial velocity.
- **The animation flickered between storms:** Every sweep was independently
  normalized. Use one fixed scale across verified frames.
- **Missing gates appeared as weak echoes:** No-data values were plotted as the
  minimum color. Mask them and show a distinct background.
- **The lowest sweep was called surface data:** Range-dependent beam height was
  ignored. State the beam geometry and sampling height.
- **A cross-section invented vertical detail:** Sparse sweeps were smoothly
  interpolated without gaps. Preserve resolution limits and missing sectors.

## Limitations

- Radar plots display remote-sensing observations and processed products, not
  direct surface truth.
- Display quality cannot repair terrain blockage, attenuation, calibration
  problems, or a wrong product selection.
- A static image cannot establish future motion or storm behavior.
- This skill does not fetch data, construct mosaics, or replace scientific
  interpretation and verification.

## Additional Resources

- [NOAA ROC Level II data types](https://www.roc.noaa.gov/level-two-data-types.php)
- [NEXRAD on the AWS Registry of Open Data](https://registry.opendata.aws/noaa-nexrad/)
