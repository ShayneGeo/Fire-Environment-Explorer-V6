# Fire Environment Explorer V6 | GitHub Pages Edition

A client-side research pilot for fire-environment analysis. GitHub Pages serves the static files in `docs/`; each visitor's browser executes the analysis. No server-side Python, Docker, Render, Conda, installer, GitHub Actions workflow or API-key sharing is required to host this edition.

## Publish the site

1. Extract the archive. Create a new GitHub repository, e.g. `Fire-Environment-Explorer-V6`.
2. Upload the contents of this extracted folder (including the **docs folder itself**, not only the files within it) to the repository's `main` branch. `docs/index.html` must exist at the repository root's `docs/` directory. The optional test folder is not part of the website. The `docs/.nojekyll` file can be included; the static files do not rely on Jekyll.
3. In GitHub, open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, branch **main**, folder **/docs**, then **Save**.
4. When GitHub reports that deployment is complete, select **Visit site**. Its usual project URL is `https://YOUR-USERNAME.github.io/Fire-Environment-Explorer-V6/`.
5. Open the website on an approved browser. Select an incident location, one or more RAWS stations, a date and the NFDRS fuel model. Open **Data sources / Import CSV** and click **Test 4 FEMS feeds**. This tests the origin of the actual deployment; the test is not proof of complete period-of-record coverage.

A public repository is normally needed for free public GitHub Pages hosting. Before publishing, obtain any necessary organizational approvals for source code, station metadata and external services. A public site is not private merely because its link is not widely distributed. Never commit restricted datasets or credentials to it. Follow agency IT and data-use policies; this version does not bypass security restrictions.

## V6 Brad feedback

- Hourly surface VPD/HDWI now lives in Hourly Conditions only. The requested historical range survives tab redraws, and the entire range is displayed by default (or choose a single month). The analysis date remains the observed-data cutoff. Each request can cover up to 12 months; previous downloads are retained for the analysis session.
- Both axes have units; markers use the existing SFDI 60/80/90/97 percentile breakpoints independently for each variable. Default baseline is the selected period (descriptive, not climatology). Optionally rank against loaded earlier months within the sidebar reference years; the chart reports actual available reference coverage. This is not official HDWI or SFDI classification. Missing data are gaps. Hourly CSV includes ranks and baseline type.
- Fire Growth overlays offer only actual daily maximum VPD and surface HDWI alongside the original NFDRS choices. Selecting either requests missing incident months automatically; a targeted retry button is available. The duplicate hourly section is removed. The existing daily-summary estimates remain in Weather, exports and exploratory statistics. Historical observations require full 24-hour UTC coverage for daily maxima.

## V5 incident-only release

- Removed the FDOP Lab navigation, page, scripts, worker, dedicated data adapter and tests. No change to incident analysis features or storage keys.
- Added independently reconstructed workbook-style daily mean VPD (kPa) and legacy HDWI (kPa·mph) as separate weather variables, matrix/CSV columns and incident-growth predictors. Based on cached values in the WEATHER sheet, columns N–S: midpoint temperature and RH; Magnus dew point with 17.27 and 237.7; vapor pressure with 0.61078, 17.269 and 237.3; legacy HDWI = VPD × mean of maximum sustained wind and gust in mph. These are daily-summary estimates, not actual hourly means. The original physical-unit upper-bound and hourly maximum variants remain available.
- Dryness ranking is ascending (1 = driest), matched to the same observed calendar cutoff. Forecast or future records are excluded. Added a chart-level regression for the reported 26.36-inch case.

## V4 targeted changes (Ben and Brad's review)

- The left sidebar can be hidden using its chevron and reopened with the Sidebar button in the top bar. The current incident, station selections, and results remain intact; maps and responsive charts receive a resize event. Sidebar starts open on a fresh page load.

- Default NFDRS fuel model Y for new incidents and unspecified models; existing explicit choices, including Z, are preserved. The import fallback also uses Y.
- Mouse-wheel zoom is anchored at the pointer on both map backgrounds; +/- controls remain centered.
- Explicit MM/DD/YYYY entry for analysis and growth dates, with native calendar selection; ISO strings remain in storage and FEMS/CSV interchange. Reports and growth chart dates use US formatting.
- Seasonal ERC default is the 80th percentile. Event type and percentile persist in existing browser preferences across tabs, reload, dashboard and PDF export. The plotted title includes selected criteria and actual ERC threshold. Rain options are also retained. Corrected the unconditional date quantile to use the fraction of qualifying years (when not every eligible year qualifies).
- Pearson r explanation, examples of negative moisture correlations, paired-day counts, direction and interpretation caveats. Existing AUC calculations and fine upper-tail percentiles are unchanged.

## V3 targeted changes (Brad's review)

- Daily weather climatology now calculates VPD (kPa) and surface HDWI (hPa·m/s) upper-bound estimates from maximum temperature, minimum relative humidity, and maximum sustained wind. Extremes need not coincide, so these are NOT measured daily maxima. Calculated per station, then averaged over complete station groups. The V5 workbook-style estimates are separate metrics.
- Actual hourly VPD = 0.6108 exp(17.27 T_C / (T_C + 237.3)) × (1 − RH/100). Surface HDWI = VPD × 10 × wind_mph × 0.44704. Daily maxima are calculated per station from concurrent hourly products, then averaged across selected stations. All 24 UTC hour slots must be valid at every station for a daily maximum. Missing/conflicting data stay blank. The selected analysis month is fetched automatically; more months can be loaded from Weather or Fire Growth (12 months per request). Hourly CSV export is available. UTC date labels may differ from station summary and local fire reporting periods. Historical hourly climatology only uses loaded months, not the entire daily period of record.
- Brad's WEATHER columns N–S contain mean temperature, mean dew point, adjusted precipitation, mean VPD and mean HDWI; cached values show HDWI computed with mean wind/gust in mph (e.g. 0.1693497 × 10 = 1.693497). V3 intentionally uses sustained wind and standard HDW units instead. The official GEFS index uses atmospheric profiles; these surface proxies are not equivalent. Wang et al. (2026) instead used daily mean surface wind times daily VPD. References: https://doi.org/10.1029/2025EF007652 and https://doi.org/10.3390/atmos9070279.
- The VPD and HDWI variants are available in daily weather climatology, daily exports/matrix, and fire-growth overlays, correlations and thresholds. Incident ROC AUC uses the chosen daily acreage threshold; below 10 positive or negative days it is withheld. 10–29/class exploratory; 30–99/class limited; 100+ per class still requires uncertainty assessment and independent validation. These heuristics are not universal statistical minima. Conventional ROC AUC (chance = 0.5) differs from Wang's normalized ignition and continuous spread excess-area metrics.
- Dryness rank now counts strictly lower historical YTD totals, so 1 is driest and ties share rank. The reference cutoff matches the observed analysis date; missing days may still bias totals as in V2.
- V2 layout, storage keys, GitHub Pages deployment and other features retained. Browser/live FEMS requests must still be verified in the deployment environment.

## Two data modes

- **Direct FEMS + browser cache**: default. The browser sends the original FEMS CSV requests directly and stores successful response chunks in IndexedDB, when browser storage is available. Historical daily data use yearly intervals and hourly data use bounded intervals. Selected-date hourly forecasts are optional; no invented forecast is inserted. If the request is denied by CORS, authorization, network or agency policy, the application reports the failure.
- **Local CSV files only**: choose the original FEMS CSV export type (daily NFDRS, daily weather, hourly NFDRS, or hourly weather/wind) and fuel model; import one or more files. The mode activates after import. Close the panel to reload, then run the analysis. Data are retained in IndexedDB, filtered to selected stations, date windows and fuel. Import files for the full period of record you intend to use. Partial coverage remains partial and must be checked against the source. Missing data are not synthesized. Hourly files must have UTC timestamps; use the correct fuel model when no fuel column exists. Imported files are never uploaded by this application. Map imagery, perimeter layers and weather graphics still make external requests.

The panel includes direct FEMS request links for your selected stations and date. They open the original service in a browser tab; if access is allowed you may save the CSV and import it. These links may be blocked, require authorization, or fail. Alternatively, obtain authorized original FEMS exports through the official system. The application cannot bypass CORS or download from a service that refuses access. An aggregate FEE output CSV is not a raw FEMS import. Do not use confidential or unauthorized data.

## Existing features

The existing JavaScript analysis, Plotly charts, mapping and satellite layer, NFDRS, weather, wind roses, SFDI, seasonal termination, fire growth, dashboard, report/PDF and CSV modules were retained. The previous server's CSV request planning and strict historical hourly reference compaction were ported to JavaScript. Hourly compaction runs in a Web Worker. User incident metadata/preferences remain in browser-local storage. The new data panel manages imported files and the direct cache. Browser storage can be cleared or restricted; retain original CSV exports and do not rely on browser storage as your only archive.

## Verification and limits

See `TEST_RESULTS.md`. Existing numerical regressions and new mocked adapter/core tests passed. The end-to-end Chromium test could not run because the execution environment blocked navigation. Live FEMS, NIFC, imagery and agency browser compatibility have not been verified. Full functional parity, forecast edge cases, large-data performance and exact Excel workbook parity are not certified. This is a research pilot, not a sole basis for operational safety decisions.


## Updating an existing repository

Replace the existing `docs/` tree with this release rather than merging it. If updating the previous V4 repository, delete the old `docs/fdop*` files and `tests/*fdop*` files as well as replacing the remaining files, so the old lab URL is no longer served. A new repository is an alternative. The incident storage keys are unchanged, but browser origin and repository storage behavior may affect access to previously saved data. Export important results first.

Run all seven retained/new Node test files under `tests/` for offline verification. See `TEST_RESULTS.md` for actual test status.
