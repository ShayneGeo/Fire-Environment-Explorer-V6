# V6 validation (December 2, 2026)

- All eight JavaScript regression test files passed, including the new `tests/test_v6_surface.js`.
- V6 synthetic regression covers August–November 2020, queued automatic and manual loads, no month-boundary duplicates, missing-hour gaps, percentile breakpoints and reference isolation, daily maxima overlay selection, and date persistence through a control rebuild.
- Changed JavaScript files passed `node --check`.
- Browser smoke test attempted with both a mocked HTTPS origin and localhost. Chromium navigation was blocked by the execution environment (`ERR_BLOCKED_BY_ADMINISTRATOR`), so full browser rendering and live FEMS requests for Cameron Peak were not independently verified. The historical regression uses synthetic observations, not actual Cameron Peak data.
- Existing storage keys, browser-only deployment, and data-source adapter are unchanged. The Node adapter test emits an expected IndexedDB-unavailable diagnostic outside a browser, but passes its request and error assertions.

## Prior V5 validation (inherited)

# Fire Environment Explorer V5 | Verification

## Executed in this build

- PASS: `node tests/test_adapter.js`: mocked direct FEMS requests, station catalog, failure reporting. Node lacks IndexedDB; uncached fallback exercised.
- PASS: `node tests/test_browser_core.js`: historical windows, CSV validation, timestamp, QA, observed-only filtering, complete-station means.
- PASS: `node tests/test_fee6.js`: reference-year filtering, wind time zones/DST, daily growth thresholds.
- PASS: `node tests/test_v3_surface.js`: VPD and HDWI units, concurrent hourly products, complete days, missing/conflicting data, observed-only filtering, dry rank/ties and ROC AUC.
- PASS: `node tests/test_v4_feedback.js`: fuel Y default, US date parsing, seasonal settings persistence/tab reconstruction, chart threshold labels, unconditional seasonal probability, pointer-centered zoom, negative Pearson correlation, collapsible sidebar.
- PASS: `node tests/test_vgov4.js`: synthetic chart, precipitation, percentile, FRISK export.
- PASS: `node tests/test_v5_incident.js`: workbook reconstruction, wettest/driest chart rank, retained assets and removal of the separate lab. Synthetic reproduction: 26.36 inches vs 14.91 inches normal (177%) yields 20/20, not 1/20.
- PASS: numerical comparison to 998 valid cached WEATHER records (within the first 1,001 worksheet rows) from the supplied XLSB. Maximum absolute discrepancy: 4.44e-16 kPa for VPD and 1.07e-14 kPa·mph for legacy HDWI. Formulas reconstructed from cached values, not directly extracted from XLSB formula tokens. No workbook or full source records included in archive.
- PASS: `node --check` on all deployed JavaScript.

## Not verified

- Browser smoke test attempted with mocked HTTPS origin; Chromium refused navigation with `ERR_BLOCKED_BY_ADMINISTRATOR`. End-to-end browser behavior, actual PDF rendering, responsive visuals, IndexedDB, date picker and map controls not certified in a real browser.
- Live FEMS/CORS, NIFC, official weather graphics, government-browser restrictions, and production GitHub Pages deployment must be tested in the actual environment.
- Numerical validation was limited to the two reconstructed workbook metrics and synthetic regressions; full Excel parity and operational predictive skill are not established. Hourly-derived daily maxima require all 24 UTC hours for each selected station and may be blank with incomplete data. Historical hourly months are loaded on demand, not automatically for the entire reference period. Daily precipitation coverage can be incomplete; ranking may be biased by missing records.

This is a research pilot. All example values used for tests are not operational recommendations.
