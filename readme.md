# 3DCityDB Local Climate Zone (LCZ) Docker Tool

This project provides a Docker-based workflow for importing CityGML data into 3DCityDB v5[^1] and calculating Local Climate Zones[^2] with 3DCityDB. The Docker Compose stack initializes the database, imports CityGML, runs the LCZ calculation, enriches the CityGML objects, and exports the result.

## Contents

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Input data](#input-data)
- [Pipeline](#pipeline)
- [Common commands](#common-commands)
- [Running parts of the pipeline manually](#running-parts-of-the-pipeline-manually)
- [Re-running and changing parameters](#re-running-and-changing-parameters)
- [SQL setup](#sql-setup)
- [Calculation parameters](#calculation-parameters)
- [Classification rules](#classification-rules)
- [Database access](#database-access)
- [Output](#output)
- [Detailed result data](#detailed-result-data)
- [Troubleshooting](#troubleshooting)
- [Resetting the installation](#resetting-the-installation)
- [Contributors](#contributors)
- [Citation](#citation)

## Requirements

- Docker Engine or Docker Desktop
- Docker Compose
- CityGML input data with the following requirements:
   - projected coordinate reference system (CRS) like EPSG:25832
   - LOD2 buildings from Open Data Bayern [^3]
   - landuse and trees as produced by the FME workspace that you find in the resources folder from ALKIS TN [^4], Einzelbäume [^5] and DGM1 [^6]. Trees are required: the input check stops with an error if the database contains no trees.
   - one 3DCityDB schema per database. The scripts detect the schema automatically, so a database with two 3DCityDB schemas is not supported.
   

Windows PowerShell examples assume this repository is the current directory:

```powershell
cd 3dcitydb_lcz
```

Confirm Docker is available:

```powershell
docker --version
docker compose version
```

## Quick start

1. Copy the example environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

2. Open `.env` and set a secure database password and the intended projected SRID:

   ```dotenv
   CITYDB_PASSWORD=replace-with-a-secure-password
   CITYDB_SRID=25832
   CITYDB_PORT=5432
   LCZ_FORCE_REINIT=false
   ```

3. Place CityGML files (see requirements) in [`input_data`](./input_data).

4. Start the complete pipeline:

   ```powershell
   docker compose up -d
   ```

5. Check the progress:

   ```powershell
   docker compose ps -a
   docker compose logs -f lcz-import
   docker compose logs -f lcz-run
   docker compose logs -f lcz-export
   ```

The generated result is written as a single CityGML file to [`output_data/LCZ_results.gml`](./output_data/LCZ_results.gml).

## Configuration

Configuration is read from `.env`.

| Variable | Default | Meaning |
|---|---:|---|
| `CITYDB_PASSWORD` | `changeMe` | Password for the PostgreSQL `postgres` user and the password used by import/export tools |
| `CITYDB_SRID` | `25832` | EPSG SRID used to initialize 3DCityDB; must be a projected CRS |
| `CITYDB_PORT` | `5432` | Host port mapped to PostgreSQL's port 5432 |
| `LCZ_FORCE_REINIT` | `false` | Set to `true` to rerun the LCZ setup SQL after editing the setup scripts |

Keep `.env` private; it contains the database password and should not be committed to Git.

The LCZ setup SQL stores the detected projected SRID in `lcz.lcz_params`. Geographic CRS values such as longitude/latitude CRSs are not supported by the calculation.

### Calculation parameters

The calculation parameters are stored in `lcz.lcz_params`. Their default values are defined in the `INSERT` block of [`sql/01_admin_setup.sql`](./sql/01_admin_setup.sql). After the database setup, inspect or change them through the SQL shell:

```powershell
docker compose exec citydb psql -U postgres -d postgres
```

List the current values:

```sql
SELECT param_name, param_value
FROM lcz.lcz_params
ORDER BY param_name;
```

Change a value with an `UPDATE`, for example, to include terrain in the SVF calculation:

```sql
UPDATE lcz.lcz_params
SET param_value = 'true'
WHERE param_name = 'include_terrain_in_svf';
```

After a change, the next `CALL lcz.run_all();` recomputes the phases that read the changed parameter and all later phases. See [Re-running and changing parameters](#re-running-and-changing-parameters).

The table below lists the available calculation parameters and their setup defaults. Distances are in metres, areas in square metres, and ratios are fractions between 0 and 1 unless noted otherwise.

| Parameter | Default | Purpose |
|---|---:|---|
| `boundary_buffer` | `60` | Inward buffer used to define the calculation area in meters. |
| `grid_resolution` | `10` | Side length of the calculation grid cells in meters. |
| `class_grid_resolution` | `100` | Side length of the grid cells used for LCZ classification in meters. |
| `tree_pit_radius` | `2.0` | Radius of tree-pit areas excluded from impervious-surface calculations in meters. |
| `landuse_default_imperv` | `0.40` | Fallback imperviousness ratio when no land-use mapping applies. |
| `svf_radius` | `60` | Maximum distance sampled along SVF rays in meters. |
| `svf_directions` | `8` | Number of directions sampled for SVF. |
| `svf_observer_height` | `2.0` | SVF observer height above ground in meters. |
| `svf_ray_step` | `2` | Distance between samples along each SVF ray in meters. |
| `include_trees_in_svf` | `true` | Specify whether trees are included as SVF obstacles. Forests are detected from the same trees, so with `false` the forest-cover correction (LCZ 11) is also switched off. |
| `tree_crown_ratio` | `0.35` | Factor used to estimate tree-crown radius from tree height. |
| `svf_edge_buffer` | `60` | Search margin around the calculation area for SVF obstacles in meters. |
| `include_terrain_in_svf` | `false` | Specifies whether terrain is included as an SVF obstacle. |
| `terrain_grid_spacing` | `20` | Spacing of sampled terrain points when terrain is enabled in meters. |
| `ar_cell_area` | `10000` | Reference cell area used in the aspect ratio calculation in square meters. |
| `forest_cover_threshold` | `0.80` | Tree-cover fraction threshold for the forest-cover correction. |
| `forest_psf_min` | `0.80` | Minimum pervious surface fraction (PSF) of a cell for the forest-cover correction. |
| `water_min_area` | `3000` | Minimum water area in a classification cell in square meters for the water mask. |
| `industry_psf_min` | `0.50` | Minimum PSF of a heavy-industry cell (LCZ 10) to be reclassified in the residential correction. |
| `industry_bsf_max` | `0.30` | Maximum BSF of a heavy-industry cell (LCZ 10) to be reclassified in the residential correction. |
| `industry_split_bsf` | `0.20` | Reclassified cells below this BSF become LCZ 9, cells at or above it become LCZ 6. |
| `industry_footprint_max` | `200` | Average building footprint in square meters below which a heavy-industry cell is reclassified. |
| `svf_weight` | `3.0` | Weight of SVF in the LCZ classification distance. |
| `bsf_weight` | `8.0` | Weight of building surface fraction (BSF). |
| `isf_weight` | `2.0` | Weight of impervious surface fraction (ISF). |
| `psf_weight` | `2.0` | Weight of pervious surface fraction (PSF). |
| `height_weight` | `6.0` | Weight of height (buildings and trees). |
| `ar_weight` | `4.0` | Weight of aspect ratio (AR). |
| `svf_norm_min` / `svf_norm_max` | `0.2` / `1.0` | Lower and upper SVF values used for normalization. |
| `bsf_norm_min` / `bsf_norm_max` | `0.0` / `0.9` | Lower and upper BSF values used for normalization. |
| `isf_norm_min` / `isf_norm_max` | `0.0` / `1.0` | Lower and upper ISF values used for normalization. |
| `psf_norm_min` / `psf_norm_max` | `0.0` / `1.0` | Lower and upper PSF values used for normalization. |
| `height_norm_min` / `height_norm_max` | `2.0` / `50.0` | Lower and upper building heights, in metres, used for normalization. |
| `ar_norm_min` / `ar_norm_max` | `0.1` / `5.0` | Lower and upper AR values used for normalization. |

`srid` is detected from the 3DCityDB installation and should not be set manually. Re-running the setup with `LCZ_FORCE_REINIT=true` recreates `lcz.lcz_params` and restores the defaults above.

## Classification rules

Each 100 m cell receives the LCZ class whose reference values (Stewart and Oke 2012, Table 3) are closest to its six measured parameters. The weights and the normalization limits are in `lcz.lcz_params`.

- **Ties.** If two classes have the same distance, the lower class number is chosen. This occurs between LCZ D (14) and LCZ F (16).
- **Building fraction limit.** Cells with BSF below 0.10 can only receive the land cover classes 11 to 17.
- **Aspect ratio.** Where AR is empty (no buildings), the AR term is left out of the distance.

Parameter notes:

- Use 8 or 16 for `svf_directions`.
- `ar_cell_area` must equal `class_grid_resolution` squared.
- Keep `boundary_buffer` equal to or larger than `svf_radius`.

## Input data

Place CityGML files in `input_data`:

```text
input_data/
  buildings.gml
  trees.gml
  landuse.gml
```

The importer searches recursively and imports every CityGML file it finds. The LCZ procedures expect active 3DCityDB features for at least:

- Buildings
- Ground surfaces
- Roof surfaces
- Wall surfaces
- Land-use features with generic attributes as created by the FME workspace stored in the "resources" folder
- Solitary vegetation objects as created by the FME workspace stored in the "resources" folder

Required geometries and properties are checked automatically before the calculation starts.

CityGML and 3DCityDB object data must be compatible with the configured SRID.

## Pipeline

Running `docker compose up -d` starts these services:

1. **`citydb`**
   - Starts PostgreSQL/PostGIS and 3DCityDB v5.
   - Persists database data in the `citydb-data` Docker volume.

2. **`lcz-init`**
   - Waits for `citydb` to be healthy.
   - Installs the `lcz` schema and procedures.
   - Runs once unless `LCZ_FORCE_REINIT=true`.

3. **`lcz-import`**
   - Imports all CityGML files from `input_data` into 3DCityDB.

4. **`lcz-run`**
   - Calls `lcz.run_all()`.
   - Creates LCZ export groups.
   - Enriches the city objects with LCZ attributes.

5. **`lcz-export`**
   - Exports the enriched 3DCityDB model to `output_data/LCZ_results.gml`.

`lcz-import`, `lcz-run`, and `lcz-export` exit after completing their tasks. `citydb` continues to run.

## Common commands

Start the complete pipeline:

```powershell
docker compose up -d
```

Start only the database and LCZ setup:

```powershell
docker compose up -d citydb lcz-init
```

Show container status:

```powershell
docker compose ps -a
```

Follow or inspect logs:

```powershell
docker compose logs -f citydb
docker compose logs -f lcz-init
docker compose logs -f lcz-import
docker compose logs -f lcz-run
docker compose logs -f lcz-export
```

Show the most recent log output:

```powershell
docker compose logs --tail=200 lcz-run
```

Stop containers without deleting database data:

```powershell
docker compose down
```

Restart only the LCZ pipeline after adding or replacing input data. The stored LCZ results no longer match the new data, so `CALL lcz.run_all();` stops with an "Input data changed" error. Run the calculation with `force = true` instead, which empties all results and recomputes from scratch:

```powershell
docker compose rm -f lcz-import lcz-run lcz-export
docker compose up -d lcz-import
docker compose ps -a lcz-import
docker compose run --rm --no-deps lcz-run psql -v ON_ERROR_STOP=1 -c "CALL lcz.run_all(true);" -c "CALL lcz.citydb_export_groups();" -c "CALL lcz.citydb_enrich_city_objects();"
docker compose up -d --no-deps lcz-export
```

Start the calculation only after `docker compose ps -a lcz-import` shows that `lcz-import` has exited with code 0.

## Running parts of the pipeline manually

With `citydb` running, open a SQL shell:

```powershell
docker compose exec citydb psql -U postgres -d postgres
```

Useful SQL commands:

```sql
-- Check the LCZ parameters
SELECT * FROM lcz.lcz_params;

-- Validate imported input data
CALL lcz.check_input_data();

-- Run the complete LCZ calculation
CALL lcz.run_all();

-- Create LCZ export groups
CALL lcz.citydb_export_groups();

-- Enrich city objects
CALL lcz.citydb_enrich_city_objects();
```

In a normal PowerShell command, the calculation can also be started from outside PostgreSQL:

```powershell
docker compose run --rm lcz-run psql -v ON_ERROR_STOP=1 -c "CALL lcz.run_all();"
```

The optional `citydb-tool` service can be used for additional manual import/export operations:

```powershell
docker compose --profile tools run --rm citydb-tool import citygml /data/example.gml
docker compose --profile tools run --rm citydb-tool export citygml -o /data/manual-export.gml
```

The `citydb-tool` service mounts [`data`](./data) at `/data`.

## Re-running and changing parameters

`CALL lcz.run_all();` can be called again at any time. It re-uses the results of every phase whose parameters have not changed and recomputes the rest.

**How it works.** When a phase finishes, it stores a fingerprint in `lcz.lcz_phase_state`. The fingerprint is the MD5 hash of the sorted name/value pairs of the parameters that this phase reads (listed in `lcz.lcz_phase_params`), plus the content of the lookup tables that the phase reads. On the next run, a phase is skipped only if its stored fingerprint equals the fingerprint of the current values and its result is complete. Otherwise, the phase and all later phases are emptied and recomputed.

| Phase | Parameters and lookup tables that trigger a recomputation |
|---|---|
| 0 Grid | `boundary_buffer`, `grid_resolution`, `srid` |
| 1 BSF | `grid_resolution`, `srid` |
| 2 ISF | `grid_resolution`, `landuse_default_imperv`, `srid`, `tree_pit_radius`, table `lcz.lcz_landuse_impervious` |
| 3 PSF | `srid` |
| 4 Height | `grid_resolution`, `srid` |
| 5 SVF | `include_terrain_in_svf`, `include_trees_in_svf`, `srid`, `svf_directions`, `svf_edge_buffer`, `svf_observer_height`, `svf_radius`, `svf_ray_step`, `terrain_grid_spacing`, `tree_crown_ratio`, table `lcz.lcz_svf_ray_dictionary` |
| 6 Aspect ratio | `ar_cell_area`, `class_grid_resolution`, `srid` |
| 7 Classification | `ar_cell_area`, `class_grid_resolution`, `srid`, `tree_crown_ratio`, all `*_weight`, all `*_norm_min` / `*_norm_max`, `forest_cover_threshold`, `forest_psf_min`, `water_min_area`, `industry_psf_min`, `industry_bsf_max`, `industry_split_bsf`, `industry_footprint_max`, table `lcz.lcz_reference` |
| 8 Forest correction | `class_grid_resolution`, `forest_cover_threshold`, `forest_psf_min` |
| 10 Dissolve | `class_grid_resolution`, `srid` |

Phase 8 changes `lcz.lcz_map` in place, so `forest_cover_threshold` and `forest_psf_min` also recompute phase 7. Phase 9 (residential correction) has no checkpoint; it runs on every call, and running it again on the same map gives the same result. Its four `industry_*` parameters are listed under phase 7, because a changed value must start from an unmodified map.

Examples:

- Changing `tree_pit_radius` recomputes phases 2 to 10. This includes the SVF (phase 5), which is the slowest phase, because every later phase is recomputed.
- Changing only a classification weight, for example `svf_weight`, recomputes phases 7 to 10. Phases 0 to 6 are skipped.

Check which phases were skipped or recomputed in the latest run:

```sql
SELECT step_name, status
FROM lcz.lcz_run_steps
WHERE run_id = (SELECT max(run_id) FROM lcz.lcz_run_metadata)
ORDER BY step_id;

SELECT phase_name, param_fingerprint, finished_at
FROM lcz.lcz_phase_state
ORDER BY phase_order;
```

**New input data.** At the first run, the number of active Building, SolitaryVegetationObject and LandUse features and their highest feature id are stored in `lcz.lcz_input_state`. If these values have changed at a later run, `lcz.run_all()` stops with an "Input data changed" error before any phase runs. The check detects added, removed or re-imported objects. It does not detect edits to the geometry or attributes of existing objects; after such edits, start from scratch as well.

**Start from scratch.** This empties all phase results, records the input data again and recomputes everything:

```sql
CALL lcz.run_all(true);
-- or, with the parameter name
CALL lcz.run_all(force => true);
```

**Notes.**

- `lcz.run_all()` commits after each phase. Run it as a single statement with autocommit on (the default in psql and pgAdmin), not inside `BEGIN ... COMMIT`.
- If a run is interrupted, the finished phases are kept. If the parameters are unchanged, the SVF phase continues with the strips that are not finished yet.
- The first run after installing this version computes all phases once, because no fingerprints are stored yet.
- `class_grid_resolution` and `srid` are also written into the materialized view `lcz.lcz_classification` (water mask) when [`01_admin_setup.sql`](./sql/01_admin_setup.sql) runs. Changing `class_grid_resolution` later in `lcz.lcz_params` recomputes phases 6 to 10, but the water mask keeps the old value. To change it, edit the default in `01_admin_setup.sql` and rerun the setup.

## SQL setup

The LCZ setup runs the SQL scripts listed in [`lcz-init/entrypoint.sh`](./lcz-init/entrypoint.sh), in this order:

1. [`01_admin_setup.sql`](./sql/01_admin_setup.sql)
2. [`02_install_procedures.sql`](./sql/02_install_procedures.sql)
3. [`03_citydb_groups.sql`](./sql/03_citydb_groups.sql)
4. [`04_citydb_enrich_city_objects.sql`](./sql/04_citydb_enrich_city_objects.sql)

To rerun the setup after changing these scripts, set `LCZ_FORCE_REINIT=true` and recreate the setup container. Set it back to `false` afterward:

```powershell
docker compose up -d --force-recreate lcz-init
docker compose logs -f lcz-init
```

## Database access

From the host, connect to PostgreSQL with a client such as pgAdmin or a PostgreSQL command-line tool:

- Host: `localhost`
- Port: value of `CITYDB_PORT`, default `5432`
- Database: `postgres`
- User: `postgres`
- Password: value of `CITYDB_PASSWORD`

Inside Docker, use:

```powershell
docker compose exec citydb psql -U postgres -d postgres
```

## Output

The exported file is created here:

```text
output_data/LCZ_results.gml
```

This is a CityGML file in the configured projected coordinate reference system (EPSG:25832 by default). It contains:

- The original imported CityGML objects.
- One `CityObjectGroup` for every LCZ class represented in the dissolved result map.
- The LCZ class and name as generic attributes on the exported groups.
- LCZ generic attributes on top-level CityGML objects that intersect an LCZ zone.

The generated output is therefore a CityGML file, including both zone polygons and the object classifications derived from them.

## Detailed result data

### LCZ zone groups

The dissolved LCZ result is stored in `lcz.lcz_map_dissolved` and exported as 3DCityDB `CityObjectGroup` features. Each group has an object ID of the form:

```text
LCZ_<two-digit class>_<LCZ name>
```

For example:

```text
LCZ_05_Open_mid_rise
LCZ_11_Dense_trees
LCZ_17_Water
```

Every zone group contains the following generic attributes:

| Attribute | Value |
|---|---|
| `lcz_class` | LCZ class number |
| `lcz_name` | English LCZ class name |

The group geometry is a dissolved, 2D/3D-compatible `MultiPolygon` of the 100 m LCZ class cells for that class. The members of a group are the imported 3DCityDB objects whose envelope or footprint intersects that group's polygon. Consequently, an object can be a member of more than one LCZ group.

### Attributes attached to CityGML objects

Top-level CityGML objects are enriched with ranked generic attributes. Sub-features such as boundary surfaces and openings are not enriched separately.

For an object intersecting one or more LCZ zones, the exported attributes describe the relevant zones from largest to smallest overlap:

| Attribute pattern | Meaning |
|---|---|
| `lcz_zone_count` | Number of LCZ zones intersected by the object |
| `lcz_class_1`, `lcz_class_2`, ... | LCZ class number, ranked by overlap |
| `lcz_name_1`, `lcz_name_2`, ... | English LCZ name, ranked by overlap |
| `lcz_share_pct_1`, `lcz_share_pct_2`, ... | Overlap share of the object, in percent |

Rank 1 is always the dominant or largest-overlap zone. For area features, the share is based on the intersection area relative to the feature footprint; for line features, it is based on intersection length; for point or degenerate geometries, no area splitting is possible and a 100 percent share is assigned.

Example:

```text
lcz_zone_count = 2
lcz_class_1 = 6
lcz_name_1 = Open low-rise
lcz_share_pct_1 = 72.4
lcz_class_2 = 9
lcz_name_2 = Sparsely built
lcz_share_pct_2 = 27.6
```

The generated GML still contains the original CityGML geometry and properties. The LCZ values are additional generic attributes and do not replace the source objects.

### LCZ grid and calculation tables

The database contains the intermediate and final LCZ values in the `lcz` schema:

| Table or view | Contents |
|---|---|
| `lcz.lcz_grid` | Shared analysis grid points |
| `lcz.lcz_map` | Final 100 m grid classification for every cell |
| `lcz.lcz_map_polygons` | Final grid classification as 100 m square polygons |
| `lcz.lcz_map_dissolved` | One dissolved `MultiPolygon` per LCZ class |
| `lcz.lcz_classification` | Materialized grid classification and parameter values |
| `lcz.lcz_bsf_map` | Building surface fraction by grid point |
| `lcz.lcz_isf_map` | Impervious surface fraction by grid point |
| `lcz.lcz_psf_map` | Pervious surface fraction by grid point |
| `lcz.lcz_height_map` | Building-height values by grid point |
| `lcz.lcz_svf_map` | Sky view factor values by grid point |
| `lcz.lcz_ar_map` | Aspect ratio values by grid point |
| `lcz.lcz_run_metadata` | Run date and study-area metadata |
| `lcz.lcz_run_steps` | Status and timing of the calculation phases |

The final grid table `lcz.lcz_map` contains at least the columns `gx`, `gy`, `geom`, `lcz_class`, `lcz_name`, `distance_sq`, `svf`, `bsf`, `isf`, `psf`, `height`, and `ar`. Their meanings are:

- `gx`, `gy`: lower-left coordinates of the 100 m classification grid cell.
- `geom`: grid point geometry.
- `lcz_class`: Stewart/Oke LCZ class number.
- `lcz_name`: English LCZ class name.
- `distance_sq`: weighted distance to the LCZ reference signature.
- `svf`: sky view factor.
- `bsf`: building surface fraction.
- `isf`: impervious surface fraction.
- `psf`: pervious surface fraction.
- `height`: building-height value.
- `ar`: aspect ratio.

### Useful result queries

List the LCZ classes represented in the final dissolved map:

```sql
SELECT lcz_class, lcz_name
FROM lcz.lcz_map_dissolved
ORDER BY lcz_class;
```

Count classified grid cells per LCZ class:

```sql
SELECT lcz_class, lcz_name, count(*) AS grid_cells
FROM lcz.lcz_map
GROUP BY lcz_class, lcz_name
ORDER BY lcz_class;
```

Inspect the result of the latest run:

```sql
SELECT run_id, start_time, end_time, status
FROM lcz.lcz_run_metadata
ORDER BY run_id DESC;

SELECT step_name, status, rows_affected, duration_seconds
FROM lcz.lcz_run_steps
WHERE run_id = (SELECT max(run_id) FROM lcz.lcz_run_metadata)
ORDER BY start_time;
```

## Troubleshooting

### `citydb` repeatedly restarts

Inspect the database log:

```powershell
docker compose logs --tail=200 citydb
```

The original PostgreSQL data mount must be compatible with the installed PostgreSQL image. This Compose file mounts the persistent volume at `/var/lib/postgresql`, which is the PostgreSQL 18-compatible location.

Do not change this mount if the existing database volume contains data. Do not use `docker compose down -v` unless you intentionally want to delete the database.

### `No active Building features found`

This means that CityGML input was not imported or contains no active Building features.

Check:

```powershell
Get-ChildItem -Recurse .\input_data
docker compose logs --tail=100 lcz-import
```

Place valid CityGML files in `input_data`, then reimport the data and rerun the pipeline.

### LCZ setup is skipped

`lcz-init` skips setup when the `lcz` schema already exists and `LCZ_FORCE_REINIT=false`.

Set `LCZ_FORCE_REINIT=true`, recreate `lcz-init`, and set it back to `false` after setup:

```powershell
docker compose up -d --force-recreate lcz-init
docker compose logs -f lcz-init
```

### Port 5432 is already occupied

Change `CITYDB_PORT` in `.env`, for example:

```dotenv
CITYDB_PORT=55432
```

Then recreate the containers:

```powershell
docker compose down
docker compose up -d
```

### A service has exited

Inspect the status and exact error:

```powershell
docker compose ps -a
docker compose logs --tail=200 <service-name>
```

Typical service names are `lcz-import`, `lcz-run`, `lcz-export`, `lcz-init`, and `citydb`.

### Calculation fails because of missing properties or geometries

Run `CALL lcz.check_input_data();` to validate the input data. The check validates object classes, properties, geometries, and land-use mappings. Input data must contain the properties and active features expected by the LCZ procedures.

## Resetting the installation

To stop the stack while preserving the database:

```powershell
docker compose down
```

To delete the database and start with an empty 3DCityDB installation:

```powershell
docker compose down -v
docker compose up -d
```

Using `down -v` permanently removes imported CityGML data and the generated LCZ database contents. Create backups before resetting.

## Citation

A paper describing the method is in preparation. Until it is published, please cite this repository.

## Contributors

- [Dr.-Ing. Andreas Donaubauer](https://github.com/AndreasDonaubauer) - supervision of the research
- [@samaneh1948ux](https://github.com/samaneh1948ux) - major code contributions

[^1]: <https://3dcitydb.net>
[^2]: <https://doi.org/10.1175/BAMS-D-11-00019.1>
[^3]: <https://geodaten.bayern.de/opengeodata/OpenDataDetail.html?pn=lod2>
[^4]: <https://geodaten.bayern.de/opengeodata/OpenDataDetail.html?pn=tatsaechlichenutzung>
[^5]: <https://geodaten.bayern.de/opengeodata/OpenDataDetail.html?pn=einzelbaeume>
[^6]: <https://geodaten.bayern.de/opengeodata/OpenDataDetail.html?pn=dgm1>
