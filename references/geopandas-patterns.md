# GeoPandas patterns — deep reference

Target: GeoPandas 1.x, Shapely 2.x, pyogrio I/O. Read this when a SKILL.md rule needs
justification or a spatial operation behaves oddly.

## 1. Migration map: legacy → modern

| Legacy (do not write) | Modern replacement | Changed |
| --- | --- | --- |
| `gpd.sjoin(a, b, op="intersects")` | `predicate="intersects"` | removed |
| `shapely.ops.cascaded_union(geoms)` | `gs.union_all()` / `shapely.union_all` | Shapely 2 |
| `gs.unary_union` | `gs.union_all()` | deprecated 1.0 |
| `df.geometry.apply(lambda g: g.buffer(x))` | `df.geometry.buffer(x)` | Shapely 2 vectorization |
| fiona-era `gpd.read_file(..., driver=)` habits | pyogrio default; `engine="fiona"` only when needed | 1.0 default |
| `crs={"init": "epsg:4326"}` | `crs=4326` / `"EPSG:4326"` | pyproj 2+ |
| `gdf.to_crs(epsg=3857)` (still works) | `gdf.to_crs(3857)` | style |
| shapefile as default output | GeoPackage `.gpkg` | practice |
| `geom.almost_equals(other)` | `shapely.equals_exact(g, other, tolerance)` | Shapely 2 |

## 2. CRS, precisely

- A CRS answers "what do these numbers mean": geographic (lon/lat degrees on an
  ellipsoid — EPSG:4326) vs projected (x/y in meters/feet on a flat map — UTM zones,
  national grids, EPSG:3857 web mercator).
- `set_crs(crs, allow_override=False)`: sets the label. Use when data arrived unlabeled
  but documented. Overriding an existing (wrong) label needs `allow_override=True` —
  a deliberate act.
- `to_crs(crs)`: transforms coordinates. Requires an existing CRS (raises otherwise —
  good; if it's missing, you must find out what the data is, not guess).
- `estimate_utm_crs()` picks the UTM zone from the layer's extent — ideal for local
  metric work; for layers spanning zones/continents, pick an equal-area CRS
  (EPSG:6933 cylindrical equal-area) for areas, or compute geodesically.
- Geodesic alternative without reprojection: `pyproj.Geod` (`geod.geometry_area_perimeter`)
  — mention when datasets are global and precision matters.
- Web mercator (3857) is for *tiles/display*; its areas/distances are badly distorted at
  high latitudes — never measure in it.

### Distance/area unit sanity table

| CRS | `.area` unit | `.buffer(1)` means |
| --- | --- | --- |
| EPSG:4326 | square degrees (garbage) | 1 degree ≈ 111 km at equator |
| UTM zone (e.g. 32633) | m² | 1 meter |
| EPSG:3857 | m² *nominally*, distorted | 1 "meter", inflated by 1/cos(lat) |
| EPSG:6933 | m², equal-area | not for buffers (shape distortion) |

## 3. Construction and I/O

```python
import geopandas as gpd
import pandas as pd

# From CSV with lon/lat columns
df = pd.read_csv("sites.csv")
gdf = gpd.GeoDataFrame(
    df, geometry=gpd.points_from_xy(df["lon"], df["lat"]), crs=4326
)

# Files (pyogrio engine by default — fast)
gdf = gpd.read_file("data.gpkg", layer="parcels")
gdf = gpd.read_file("data.gpkg", columns=["id", "use"], bbox=(11.3, 47.2, 11.5, 47.4))
gdf.to_file("out.gpkg", layer="result")           # GeoPackage: house format
gdf.to_crs(4326).to_file("out.geojson")           # GeoJSON: spec says WGS84
gdf.to_parquet("out.parquet")                     # GeoParquet: analytics pipelines
```

- `bbox=`/`mask=`/`columns=` filters at read time — far cheaper than load-then-filter
  for big sources.
- Shapefile limits, for when you must: 10-char field names (silent truncation), no
  null vs empty distinction, dbf dtype coarseness, 2 GB caps, encoding via `.cpg` guess.
- `gpd.list_layers("multi.gpkg")` to inspect; GPKG holds many layers in one file.

## 4. Joins and overlays — the decision matrix

| Need | Operation | Geometry result |
| --- | --- | --- |
| attach attributes of polygons containing points | `sjoin(points, polys, predicate="within", how="left")` | unchanged (left's) |
| count points per polygon | `sjoin` then `groupby(index_right shape)` or `polys.join(counts)` | unchanged |
| nearest neighbor + distance | `sjoin_nearest(a, b, distance_col="d", max_distance=...)` | unchanged |
| cut polygons by polygons | `overlay(a, b, how="intersection"/"union"/"difference"/"symmetric_difference"/"identity")` | **clipped** |
| crop layer to an area | `gdf.clip(boundary)` | clipped |
| merge group geometries + aggregate columns | `dissolve(by=..., aggfunc={"pop": "sum"})` | unioned |
| plain attribute join | `gdf.merge(df, on=...)` | unchanged |

Predicates: `intersects` (any touch), `within`/`contains` (direction matters!),
`overlaps`, `crosses`, `touches`, `covers`/`covered_by` (like contains/within but
boundary-tolerant — often what you actually want), `dwithin` (within distance, projected
CRS required to mean meters).

`sjoin` mechanics to remember: result keeps the **left** geometry; right attributes come
along; `index_right` (or `index_right0`…) column appears — drop it before chaining
another sjoin; unmatched-left rows survive only with `how="left"`.

## 5. Geometry hygiene

```python
gdf["geometry"] = gdf.geometry.make_valid()        # fix self-intersections
gdf = gdf[~gdf.geometry.is_empty & gdf.geometry.notna()]
gdf.geom_type.value_counts()                       # mixed types audit
gdf = gdf.explode(index_parts=False)               # Multi* → singles when needed
```

- `buffer(0)` was the old validity hack; `make_valid()` is the modern, safer one.
- `simplify(tolerance, preserve_topology=True)` before web export; tolerance in CRS units.
- Precision/robustness: `shapely.set_precision(geom, grid_size)` for overlay stability on
  noisy data.
- `representative_point()` vs `centroid`: the former is guaranteed inside; centroids of
  concave/multi shapes are not.

## 6. Performance

1. Vectorized GeoSeries calls (Shapely 2 ufuncs) — never per-row `.apply` for geometry.
2. Spatial index is automatic in `sjoin`/`clip`; for custom logic use
   `gdf.sindex.query(geom, predicate=...)` (bulk: `query` with arrays).
3. Filter early at read (`bbox`, `columns`), project once, not per loop.
4. GeoParquet for intermediate storage (dtypes + CRS preserved, fast).
5. For million-row point-in-polygon, `sjoin` with points as the **left** (indexed right
   polygons) and only needed columns.

## 7. Plotting (quick reference)

```python
ax = regions.plot(column="density", legend=True, cmap="viridis", figsize=(8, 8))
stores.plot(ax=ax, color="red", markersize=4)
ax.set_axis_off()
# interactive: gdf.explore(column="density")  # folium map in notebooks
```

Layers must share a CRS before overplotting — same rule as joins. For basemaps
(contextily), data goes to 3857 *for display only*.

## 8. Review checklist

1. `.area`/`.buffer`/`.distance`/`max_distance` while CRS is geographic.
2. `set_crs` used to "fix" coordinates (or `to_crs` on unlabeled data).
3. `Point(lat, lon)` / `points_from_xy(lat, lon)` argument order.
4. `op=` keyword; `cascaded_union`; geometry `.apply` loops.
5. sjoin row multiplication unhandled; stale `index_right` columns.
6. sjoin where overlay/clip was meant (uncut geometries, inflated areas).
7. Shapefile outputs with >10-char columns; GeoJSON written in projected CRS.
8. Validity never checked before overlay; centroid-for-labeling on multipolygons.
