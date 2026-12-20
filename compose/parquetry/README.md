# Local Parquetry GeoServer Cloud environment

This directory is the durable development profile for running GeoServer Cloud
against a locally built Parquetry checkout. It replaces the former `/tmp`
compose overrides and data-directory snapshots.

## Final project status

Parquetry V6.4 is accepted with documented limitations and the current development scope is closed. See
[`FINAL_ENGINEERING_STATUS.md`](FINAL_ENGINEERING_STATUS.md) for the validated revisions, regression and performance
results, integration evidence, known limitations, deferred A3 work and the independent OpenPlanetData Phase II
initiative.

## Repositories and branch

- GeoServer Cloud: `/home/jmacchi/dev/geoserver/geoserver-cloud`
- Parquetry: `/home/jmacchi/dev/tileverse/parquetry`
- Parquetry development branch: `feat/spatial-read-improvements`
- Deployed V6.4 baseline: `896cd6f263f6ef75d12f0d74b369d762b45dfe5a`

Override paths when needed:

```bash
make parquetry-up PARQUETRY_REPO=/path/to/parquetry
make parquetry-rebuild PARQUETRY_JAVA_HOME=/path/to/jdk
```

## Daily commands

```bash
# Start/recover the environment from existing local Parquetry JARs.
# Docker rebuilds only changed overlay layers.
make parquetry-up

# After changing Parquetry source: compile the affected dependency closure,
# rebuild the three lightweight overlays, and deploy.
make parquetry-rebuild

make parquetry-status
make parquetry-checksums
make parquetry-down
```

`parquetry-down` preserves Docker volumes, local images and the generated
runtime. It deliberately does not use `down -v`.

## Runtime contract

WFS, WMS and GWC use the same four locally built artifacts:

- `parquetry-format`
- `parquetry-core`
- `parquetry-catalog`
- `parquetry-geotools`

The overlay images replace the corresponding `1.0-RC7` libraries in the
GeoServer Cloud applications. `verify.sh` compares their SHA-256 values with
the staged local JARs.

Effective service configuration:

- WFS/WMS/GWC container limit: 8 GiB each
- WFS/WMS/GWC CPU limit: 2 CPUs each
- JVM maximum heap: 6 GiB
- Tileverse data cache: 2 GiB
- Maximum cacheable read: 256 MiB
- JAI memory capacity: 0.15
- Parquetry and Tileverse logging: DEBUG
- shared persistent tile volume; no automatic truncation or seeding
- explicit bbox covering for `test:planet-latest.osm`
- explicit staged read strategy for `test:planet-latest.osm`
- `osm-benchmark` style registered without replacing `generic`
- GWC `STYLES` filter permits `osm-benchmark` separately
- EPSG:4326/EPSG:900913, 4x4 metatiling, gutter 0 and expiration 0 retained

Generated files and copied JARs live below `runtime/`, which is ignored by Git
and can always be reconstructed by `make parquetry-prepare`.

## Development history and invariants

The current Parquetry work includes:

- explicit spatial-covering resolution;
- predicate-first staged acquisition and late materialization;
- no WKB fetch when the preceding candidate mask is empty;
- retained row-group chunks to prevent duplicate predicate/output WKB reads;
- bounded concurrent processing of independent row groups with ordered output;
- thread-safe page-location metadata initialization;
- narrow `mapGet(map, literal-key)` comparison pushdown.

Important invariants for future work:

- never schedule geometry acquisition before earlier predicate stages finish;
- preserve original row positions and nested/repeated alignment;
- retain AND/OR/NOT semantics when forming physical stages;
- keep buffer ownership bounded and release on cancellation;
- do not serialize the entire reader to solve local concurrency issues;
- exact spatial refinement remains required for conservative coverings.

Known ScreenMap audit findings are not implemented here: the V6.1 concurrent
late-materialization path shares a stateful, single-threaded probe across row
groups and bypasses page-level ScreenMap planning. The translucent
`osm-benchmark` style also causes GeoTools to disable ScreenMap. Treat these as
future source tasks, not deployment configuration changes.
