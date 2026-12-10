# camel-scan-data

Known vulnerabilities in Apache Camel's dependencies: a nightly [grype](https://github.com/anchore/grype) scan of
Camel's own SBOM (`camel-sbom/camel-sbom.json`) plus the runtime dependency tree of every Camel module, for one
release tag and its maintenance branch.

The data is produced by `.github/workflows/scan.yml` and committed here; read it straight from
`https://raw.githubusercontent.com/talismanplatform/camel-scan-data/main/<file>`.

## Refs

| Ref | Why |
| --- | --- |
| `camel-4.22.3` | the release |
| `camel-4.22.x` | its maintenance branch: a finding on the tag but not here is already fixed upstream |

The refs are `CAMEL_TAG` and `CAMEL_BRANCH` in the workflow. A ref whose scan fails keeps its previous data.

## Files

| File | Contents |
| --- | --- |
| `versions.json` | `{tags: [{ref, camelVersion}], branches: [{ref, camelVersion}]}` |
| `scan.json` | newest `scannedAt` across the refs plus the list of the per-ref stamps |
| `<ref>/scan.json` | `{ref, camelVersion, scannedAt, camelCommit, grypeVersion, findings, runUrl}` |
| `<ref>/vulnerabilities.json` | one row per finding, below |
| `<ref>/modules.json` | `{core: [...], components: [...], dsl: [...]}`: the module directories that carry a tree |
| `<ref>/<group>/<module>/mvn-tree.json` | `mvn dependency:tree -DoutputType=json -Dscope=runtime` of that module |

A row of `vulnerabilities.json`:

| Field | Contents |
| --- | --- |
| `vulnerability` | advisory id (`CVE-…` or `GHSA-…`) |
| `cve` | the related CVE id of a GHSA advisory, else `null` |
| `groupId`, `artifactId`, `name`, `installed`, `type` | the affected artifact |
| `fixed_in` | fixed versions, or the fix state in parentheses (`(not-fixed)`) |
| `severity` | grype's scale: Critical, High, Medium, Low, Negligible, Unknown |
| `epss` | EPSS probability, from the advisory or its related CVE; `null` when none |
| `risk` | grype's risk score |
| `kev` | `{dateAdded}` when CISA lists it as known exploited, else `null` |
| `dataSource`, `description` | from grype |

`scannedAt` is a UTC ISO 8601 instant taken on the runner right after grype finishes.

## License

Apache License 2.0, see `LICENSE`.
