# Hi, I'm Hisham 👋

I'm an Electrical and Computer Science student in Chennai, India. I build mobile apps for students and contribute tests, examples and bug fixes to open-source projects.

## [ECWian](https://github.com/hishamsal/ECWian) · Attendance companion

I built ECWian to help students at Ethiraj College see how missing a class would affect their attendance. More than 100 classmates have used it.

The app syncs with the college's iBoss portal, shows attendance margins with progress rings and tracks upcoming exams. Students can check their last synced data offline.

**Built with** React Native, Expo, a WebView bridge, AsyncStorage and EAS Build.

## Selected open-source work

### Merged contributions

- **[Pillow](https://github.com/python-pillow/Pillow/pull/10899)** — Fixed incorrect pixel values when libtiff decodes signed 32-bit TIFF images whose byte order differs from the host’s.
- **WFDB-Python** — [Fixed XQRS calibration](https://github.com/MIT-LCP/wfdb-python/pull/1083) so detecting beats in a selected ECG interval matches running the detector on that interval alone. [Fixed resampling with NumPy sampling rates](https://github.com/MIT-LCP/wfdb-python/pull/1098) and tested that annotations stay aligned with signal peaks.
- **[scikit-rf](https://github.com/scikit-rf/scikit-rf/pull/1597)** — Fixed voltage and current calculations for transmission lines with a single electrical length and frequency-dependent impedances. Added regression tests against the quarter-wave line equations.
- **[Mapbox GeoJSON-VT](https://github.com/mapbox/geojson-vt/pull/199)** — Calculated polygon area relative to the first vertex so rounding errors don’t erase small polygons. Added a regression test for both winding directions.
- **[fast-csv](https://github.com/C2FO/fast-csv/pull/1354)** — Fixed a bug that silently dropped fields from wider rows and padded shorter rows when exporting key-value pairs without headers. Added regression tests for varying row widths, duplicate keys and explicit headers.
- **Pygments** — [Fixed syntax highlighting for JavaScript and TypeScript private identifiers](https://github.com/pygments/pygments/pull/3610) such as `#$count` and `#π`. [Fixed the SQLite console lexer](https://github.com/pygments/pygments/pull/3649) to preserve final lines without a trailing newline and report token positions across the full session. Added regression tests for both fixes.
- **API Budget Guard** — [Tested exact USD conversions down to a millionth of a dollar](https://github.com/NewFlipper/api-budget-guard/pull/56) and added examples for [asyncio and Flask workers](https://github.com/NewFlipper/api-budget-guard/pull/57) and [reserving budget before an OpenAI SDK call](https://github.com/NewFlipper/api-budget-guard/pull/58).
- **AI Benchmarks** — [Linked the official Mu-SHROOM dataset and evaluation code](https://github.com/FrontierMiningAI/ai-benchmarks/pull/9) so readers can find the data and scorer together.

### Open pull requests

- **[python-control](https://github.com/python-control/python-control/pull/1285)** — Preserve input and output channels when reconstructing models from transposed impulse responses. Correct direct feedthrough scaling for unit-area impulses and test both fixes.
- **[pydicom](https://github.com/pydicom/pydicom/pull/2458)** — Prevent a second RGB conversion from changing colours in subsampled JPEG 2000 images. Added regression tests for Pillow and pylibjpeg, including images with full-resolution chroma.
- **[Babel](https://github.com/python-babel/babel/pull/1602)** — Bypass the cache for raw locale data so loading it first no longer hides inherited language names. Added regression tests for both load orders and cache clearing.
- **[Mapbox Supercluster](https://github.com/mapbox/supercluster/pull/269)** — Use the index to distinguish clusters from individual points so a user-defined `cluster` property cannot break `getLeaves()`. Added a regression test for page order and property preservation. A [separate fix](https://github.com/mapbox/supercluster/pull/267) clears stale cluster properties when reloading a dataset.
- **[MessagePack](https://github.com/msgpack/msgpack-javascript/pull/311)** — Reject invalid dates before they silently become the Unix epoch. Tested that the encoder can still handle a valid date after an error.
- **[Graphlib](https://github.com/dagrejs/graphlib/pull/278)** — Speed up incident edge lookups by scanning adjacency maps directly. Checked edge order and filtering against the original implementation on three network datasets.
- **[geokdbush](https://github.com/mourner/geokdbush/pull/27)** — Keep global searches from losing cities as the radius grows. Checked results against an independent spherical distance calculation.
- **[D3 Array](https://github.com/d3/d3-array/pull/323)** — Prevent arithmetic overflow from producing an invalid histogram bin count for large finite inputs.
- **[date-fns TZ](https://github.com/date-fns/tz/pull/86)** — Make invalid dates safe to print while preserving the error for ISO serialization.

[All merged contributions](https://github.com/pulls?q=is%3Apr+author%3Ahishamsal+is%3Amerged) · [Open pull requests](https://github.com/pulls?q=is%3Apr+author%3Ahishamsal+is%3Aopen)

## Get in touch

[LinkedIn](https://www.linkedin.com/in/hishamsal1/) · [Email](mailto:hishamsal@proton.me)
