# geopandas-consistency

[![skills.sh](https://skills.sh/b/guidogl/geopandas-consistency)](https://skills.sh/guidogl/geopandas-consistency)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](./LICENSE.txt)
[![Agent Skills Spec](https://img.shields.io/badge/Agent%20Skills-Specification-blue)](https://agentskills.io)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-1.x-139C5A)](https://geopandas.org)

An agent skill that makes generated geopandas code consistent: one canonical, modern idiom set
instead of a mix of legacy and current APIs.

## What it does

GeoPandas is stable, but generated code confuses declaring a CRS with reprojecting, computes areas and buffers in degrees, and loops with `.apply` over geometries that GeoSeries handles natively. This skill pins the canonical idioms — CRS checks before measurement, modern `sjoin` predicates, Shapely 2.x vectorization — and catalogs the silently-wrong-numbers traps.

## Install

**skills.sh**

```bash
npx skills add guidogl/geopandas-consistency
```

**Claude Code plugin marketplace**

```
/plugin marketplace add guidogl/geopandas-consistency
```

## Contents

- `SKILL.md` — the skill instructions: canonical idioms, pitfalls, version notes, workflow.
- `references/geopandas-patterns.md` — deep reference: legacy→modern migration map and
  expanded per-topic patterns, gotchas, and code examples.

## License

Apache-2.0 — see [`LICENSE.txt`](./LICENSE.txt).
