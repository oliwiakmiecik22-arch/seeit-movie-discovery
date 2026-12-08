# Dependency review

Reviewed 8 December 2026. `npm audit` reported four moderate findings through the development-only chain `@vue/test-utils` → `js-beautify` → `editorconfig`, `glob` and `minimatch`. `npm audit --omit=dev` reported no findings at that time. Audit counts can change as packages and advisories change.

The reported [glob](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4) and [minimatch](https://github.com/advisories/GHSA-g3hv-75wg-m249) issues concern excessive processing or unexpected matching when particular patterns are supplied. These packages support tests and formatting; this review did not identify a movie-search feature that accepts those patterns. That observation does not prove every development workflow is unaffected.

Keep CI inputs and test fixtures trusted, rerun the audit before release, and prefer compatible upstream test-tool updates. No cross-major dependency override has been added solely to suppress the warnings.
