# NUIST Sentinel-2 vegetation index lab

Interactive, browser-only vegetation index calculator for a user-supplied 10.02 km × 10.02 km Sentinel-2 reflectance composite around Nanjing University of Information Science & Technology.

The page includes preset and custom band formulas, aerosol and water-vapour scenarios, RGB band combinations, a shared index colour scale, and original/scenario distribution curves. Visitors can switch between the original NUIST composite and a 20 km × 20 km composite centered on Zijin Mountain. The NUIST input is a 10-band reflectance composite. Its acquisition times, solar/view geometry, AOT, and water-vapour fields are not in the TIFF.

## Zijin Mountain composite

The default RGB view uses a 20 m, 1000 × 1000 pixel Sentinel-2 L2A surface-reflectance composite centered near 118.84222°E, 32.06833°N. The center is the approximate midpoint of published bounds for Zijin Mountain. The 2026 June–August scenes were retrieved from the Microsoft Planetary Computer `sentinel-2-l2a` collection. Twelve scenes with at least 5% valid pixels in the image window were selected after masking Scene Classification Layer classes other than 2, 4, 5, and 6; duplicate processing versions of the same acquisition were deduplicated. The ten MSI bands were converted from source DN values with the verified product metadata offset (`(DN − 1000) / 10000`), resampled to the shared 20 m grid, and combined using a per-pixel median. Valid data cover 999,900 of the 1,000,000 output pixels. Source scene IDs and image bounds are in `assets/zijin-provenance.json`.

`assets/zijin-bands-f32.bin` stores the ten reflectance bands in float32 band-major order. The separate downloadable map PNG has an internal north arrow and a scale bar; the interactive web map has neither. Zijin RGB defaults to a per-channel 0th–99th percentile linear stretch to reveal dark forest detail; NUIST keeps its 2nd–98th percentile default. Both remain adjustable in the page. The atmospheric lookup uses the Sentinel-2A band response for both regions, while the Zijin composite contains Sentinel-2A/B/C acquisitions.

## Atmospheric forward model

`assets/atmosphere-6s.json` contains precomputed 6SV1.1 coefficients for the Sentinel-2A MSI spectral response in each available band. Urban aerosol represents haze; the 6S biomass-burning profile represents wildfire smoke. The lookup grid spans AOD at 550 nm from 0 to 3.5 and water-vapour columns from 0.5 to 6 cm. The browser bilinearly interpolates atmospheric path reflectance, total transmission, and spherical albedo, then computes modelled reflectance as `path + transmission * surface / (1 - spherical * surface)` for each pixel. At the default controls, extra AOD and water vapour are both zero, and the scenario bands equal the input bands exactly. With a nonzero atmosphere control, the browser adds the 6S reflectance change relative to the reference atmosphere (AOD 0, water vapour 0.5 cm) to each input band. The water slider therefore represents an additional 0–5.5 cm over that model reference.

The fixed representative geometry is solar zenith 25°, nadir view, July 15, target altitude 20 m, and ozone 0.3 cm-atm. It is a simulated observation of the supplied surface-reflectance composite, not a reconstruction of the actual acquisition atmosphere. One atmosphere is applied to the whole image. Surface reflectances outside 0–1 are clipped before forward modelling. The growth and lifecycle controls remain empirical spectral adjustments, not a canopy radiative-transfer model.

For reproducibility, use `tools/generate_6s_lut.py` with Py6S 1.9.2, scipy, and 6SV1.1. Set `SIXS_PATH` if the binary is outside `PATH`. Run `python tools/generate_6s_lut.py --shard 0` through `--shard 3`, then `python tools/generate_6s_lut.py --merge`. The original 6S model and Py6S documentation are linked in the webpage's method section.

## Publish with GitHub Pages

Place the contents of this folder at the root of the public `SynUW/viplayground` GitHub repository. In **Settings → Pages**, set **Build and deployment → Source** to **Deploy from a branch**, select `main` and `/ (root)`, then save. The page URL will be `https://SynUW.github.io/viplayground/`.

All calculations run in the visitor's browser. `assets/bands-f32.bin` is a 10 MB browser-ready export of the user-provided GeoTIFF and will be publicly downloadable if the repository is published.
