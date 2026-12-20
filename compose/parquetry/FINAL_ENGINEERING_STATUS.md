# Parquetry V6.4 — final engineering status

Validation date: 2026-12-19

Status: accepted with documented limitations

Development status: closed for the current scope

## Final revisions

- Parquetry repository: <https://github.com/jemacchi/parquetry>
- Parquetry branch: `feat/spatial-read-improvements`
- Parquetry V6.4 commit: `896cd6f263f6ef75d12f0d74b369d762b45dfe5a`
- Upstream comparison baseline: `a695f4bea6d9bb4102502e3420c3ac9675489217`
- GeoServer Cloud integration branch: `feat/parquetry-local-integration`
- Initial integration commit: `68509a029e64b973e16ee1dd21eb08927331d6cc`
- Required Java version: Java 25

V6.4 preserves the original single-pass execution strategy by default. The predicate-first and late-materialization
pipeline is explicitly enabled with `read-strategy=staged`. Spatial covering overrides are independent from execution
strategy selection.

## Accepted implementation

The completed work includes:

- default-geometry BBOX translation in GeoTools;
- configurable external spatial coverings;
- staged predicate evaluation and late materialization;
- avoidance of WKB acquisition after an empty candidate mask;
- retained chunk reuse between predicate refinement and output materialization;
- ordered, bounded concurrency across independent row groups;
- thread-safe page-location and learned-index metadata access;
- narrow generic MAP predicate pushdown;
- preservation of stateful spatial probe ordering;
- restoration of upstream page planning and learned page-index behavior;
- an explicit opt-in read strategy, leaving upstream behavior as the default.

The implementation is generic. OpenPlanetData is a demanding validation case, not an architectural special case in
Parquetry.

## Functional regression status

A manual complete Maven reactor validation used:

```bash
./mvnw -B -ntp \
  -Dgpg.skip=true \
  -Dmaven.javadoc.skip=true \
  -DskipTests=false \
  -Dmaven.test.skip=false \
  clean verify
```

All modules completed except the `par` CLI application. The remaining failure was
`ExtentFilterParityIT.parAndDuckDbSelectTheExpectedRows`, caused by a DuckDB SQL parse error near a polygon literal.
The same failure was reproduced at the upstream baseline with the same integration test and is classified as a
pre-existing upstream issue, not a demonstrated V6.4 regression. The full reactor must therefore not be described as
completely green, and the upstream assertion must not be weakened or skipped.

## Performance status

The existing P1 JMH matrix compared upstream with the V6.4 default `SINGLE_PASS` strategy across primitive and
dictionary decoding, nullable columns, page pruning, filtering tiers, spatial pruning, spatial gates, JTS filtering,
residual filtering and counts.

Confirmatory three-fork runs produced:

| Scenario | Upstream | V6.4 | Difference |
| --- | ---: | ---: | ---: |
| Spatial pruning, shuffled | 3.628 ms/op | 3.645 ms/op | +0.48% |
| Spatial pruning allocation | 2,555,640 B/op | 2,553,852 B/op | -0.07% |
| JTS application-side filtering | 3.300 ms/op | 3.408 ms/op | +3.25% |
| JTS application-side allocation | 12,654,108 B/op | 12,962,696 B/op | +2.44% |

These reruns did not demonstrate a material default-strategy performance regression.

## Validated GeoServer Cloud environment

WFS, WMS and GeoWebCache were validated with:

| Parameter | Effective value |
| --- | --- |
| CPU | 2 CPUs per service |
| Container memory | 8 GiB per service |
| JVM heap | 6 GiB per service |
| Tileverse DATA cache | 2 GiB per service |
| Maximum cacheable read | 256 MiB |
| JAI memory capacity | 0.15 |
| Read strategy | `staged` |
| Parquetry/Tileverse diagnostic logging | DEBUG |

The three services have independent runtime data caches. GeoWebCache uses its persistent disk volume. The reproducible
workflow is maintained in this directory through `make parquetry-up`, `parquetry-down`, `parquetry-rebuild`,
`parquetry-status` and `parquetry-checksums`.

## Dataset and datastore

- Dataset: `https://download.openplanetdata.com/osm/planet/geoparquet/v1/planet-latest.osm.parquet`
- Validated snapshot date: 2026-12-19
- Size: 186,885,240,700 bytes
- ETag: `"ae9afe046605af577bdd47397f1ef292-5570"`
- Layer: `test:planet-latest.osm`
- CRS: EPSG:4326
- Geometry: `geometry`
- Style: `test:osm-benchmark`

The dataset does not declare the tested bbox covering in its GeoParquet metadata, so the datastore supplies this
trusted external covering:

```json
{
  "geometry": {
    "xmin": ["bbox", "xmin"],
    "ymin": ["bbox", "ymin"],
    "xmax": ["bbox", "xmax"],
    "ymax": ["bbox", "ymax"]
  }
}
```

No complete local dataset download, derived generalized dataset, geometry simplification or dataset-specific
preprocessing was required.

## Final integration results

### WFS

All eight requests returned HTTP 200 and each repeated response was byte-identical to its pair.

| Scenario | First | Repeat | Features |
| --- | ---: | ---: | ---: |
| Empty Pacific | 17.325 s | 0.391 s | 0 |
| Tandil identifiers | 42.076 s | 1.553 s | 982 |
| Tandil secondary roads | 6.495 s | 2.629 s | 20 |
| Tandil complete features | 2.735 s | 2.508 s | 982 |

The complete feature response was approximately 32.3 MB. Measurements were sequential; the first request in each row
must not automatically be interpreted as an independently cold-cache measurement.

### WMS

All eight requests returned HTTP 200 and repeated response pairs were byte-identical.

| Scenario | First | Repeat |
| --- | ---: | ---: |
| Empty Pacific | 16.000 s | 0.537 s |
| Tandil complete rendering | 43.740 s | 2.660 s |
| Tandil secondary roads | 7.264 s | 2.697 s |
| Adjacent region | 2.950 s | 2.874 s |

Interactive OpenLayers navigation was exercised successfully. The benchmark style has no scale-dependent rules;
continental and global rendering requests should be avoided.

### GeoWebCache / WMTS

The final isolated validation returned HTTP 200 for all seven requests. The first combined validation had returned
HTTP 400 for WMTS requests; its cause remains unconfirmed.

| Scenario | Cache | Time |
| --- | --- | ---: |
| First tile, metatile A | MISS | 54.376 s |
| Repeat tile A | HIT | 10.516 ms |
| Adjacent tile B | HIT | 8.621 ms |
| Repeat tile B | HIT | 7.366 ms |
| First tile, metatile C | MISS | 3.002 s |
| Repeat tile C | HIT | 8.110 ms |
| Return to tile A | HIT | 8.932 ms |

Median cache-hit latency was 8.621 ms. Responses were valid 256 × 256 RGBA PNGs; repeated tiles were byte-identical,
the ETag remained stable, no ERROR entries occurred in the isolated GWC log, and final GWC memory use was about
2.53 GiB of 8 GiB.

## Physical I/O interpretation

The earlier V6.3 integrated traces measured 852,050,622 remote range bytes, of which six WKB chunks accounted for
809,796,126 bytes (95.04%). No exact duplicate ranges were found in those traces. These byte figures belong to V6.3
and must not be presented as V6.4 measurements without inspecting a complete V6.4 trace archive.

The remaining cold-read cost is dominated by large geometry chunks. Nearby warm queries can reuse cached chunks, while
geographic jumps can cause substantial new remote acquisition. Increasing CPU alone did not remove this I/O cost.

## Known limitations

- Cold remote reads can take tens of seconds.
- Geographic jumps can acquire additional large WKB chunks.
- Runtime data caches are finite and service-local.
- Persistent GWC tiles can become stale after dataset updates; snapshot-aware invalidation is not implemented.
- Global-scale rendering and production multi-user scalability are not validated.
- The upstream DuckDB CLI integration-test failure remains unresolved.
- The initial WMTS HTTP 400 behavior remains unexplained.
- Numeric `osm_id` alone does not represent complete OSM identity, which also includes object type.

These limitations are accepted and must remain visible.

## Deferred and future work

Selective WKB page acquisition (A3) is **deferred** and is not part of V6.4. Do not implement it without a new explicit
scope and upstream-compatible validation.

Producer-side optimization is a separate future initiative: **OpenPlanetData GeoParquet Optimization — Phase II**.
Potential Argentina-first experiments include smaller row groups, lower byte-size targets, improved spatial grouping,
GeoParquet 1.1 covering metadata, column/offset indexes and WKB page-size tuning. Candidate row-group configurations
are 61,440/128 MB, 30,720/64 MB and 15,360/32 MB, compared with the current 122,880/256 MB baseline. These are
experiments, not approved production settings. Parquetry V6.4 remains unchanged during that initiative.

## Evidence

Preserve the original logs, JMH JSON, Maven reports, commit identifiers, checksums and dataset identity. Most artifacts
are under `~/tmp/parquetry/`, including:

- `preparation.zip`
- `v64-confirm-20261219T151543Z.zip`
- `v64-functional-20261219T173428Z.zip`
- `p41-upstream.log`
- `p41-v64.log`
- `parquetry-validation-20261219T101259Z.zip`
- `parquetry-validation-20261219T175757Z.zip`
- `parquetry-validation-20261219T180643Z.zip`
- `gwc-v64-validation-trace.log`

Distinguish independently inspected artifacts, terminal-reported results and deployment-agent reports. Never invent
missing measurements or infer byte equality from equal response sizes.

## Final decision

Parquetry V6.4 is accepted and the current development phase is closed. A single remote planet-scale OSM GeoParquet
file was consumed through Parquetry, GeoTools, GeoServer Cloud WFS/WMS and GeoWebCache without downloading the complete
dataset or producing derived datasets.

Do not initiate additional implementation, builds, deployments or benchmarks unless explicitly requested. Remaining
work is limited to report consolidation, reproducibility documentation and preparation of upstream pull requests.
