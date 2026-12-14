# Discrete Global Grid System Attribute Convention for Zarr

- **UUID**: 7b255807-140c-42ca-97f6-7a1cfecdbc38
- **Name**: dggs
- **Schema URL**: https://raw.githubusercontent.com/zarr-conventions/dggs/refs/tags/v1/schema.json
- **Spec URL**: https://github.com/zarr-conventions/dggs/blob/v1/README.md
- **Extension Maturity Classification**: Pilot
- **Owner**: @keewis

## Description

This convention describes a JSON object that encodes the coordinate and grid parameters of a discrete global grid system (DGGS) under the `dggs` key in the attributes of zarr groups and arrays.

It is inspired by the CF conventions' `healpix` grid mapping (first included in version 1.13), but deliberately makes different choices in some cases to be more broadly useful in the zarr ecosystem.

## Inheritance Model

The `dggs` convention object follows a simple group-to-array inheritance model that should be understood first:

### Inheritance Rules

1. **Group-level definition** (recommended): When the `dggs` convention is defined at the group level, it applies to all arrays that are direct children of that group. It does not apply to groups or arrays deeper in the hierarchy (e.g., grandchildren).
2. **Array-level override**: An array can completely override the group's `dggs` convention with its own definition.
3. **Partial replacement**: Partial inheritance (overriding only some fields while inheriting others) is not allowed.

## Configuration

The configuration in the Zarr convention metadata can be used in these parts of the Zarr hierarchy:

- [x] Group
- [x] Array

|          | Type     | Description       | Required     | Reference     |
| -------- | -------- | ----------------- | ------------ | ------------- |
| **dggs** | `object` | The grid metadata | &#10003; Yes | [dggs](#dggs) |

### Field Details

#### dggs

Object representing the conrete instance of the discrete global grid system.

- **Type**: `object`
- **Required**: &#10003; Yes

This field MUST describe the concrete instance of the discrete global grid system. See the [DGGS Object](#dggs-object) section below for details.

### DGGS Object

|                       | Type      | Description                                  | Required     | Reference                               |
| --------------------- | --------- | -------------------------------------------- | ------------ | --------------------------------------- |
| **name**              | `string`  | The lower-cased name of the DGGS.            | &#10003; Yes | [name](#name)                           |
| **refinement_level**  | `integer` | The refinement level as an unsigned integer. | &#10003; Yes | [refinement_level](#refinement_level)   |
| **ellipsoid**         | `object`  | The ellipsoid used as a reference body.      | &#10005; No  | [ellipsoid](#ellipsoid)                 |
| **spatial_dimension** | `string`  | Name of the spatial dimension                | &#10003; Yes | [spatial_dimension](#spatial_dimension) |
| **coordinate**        | `string`  | Name of the coordinate                       | &#10005; No  | [coordinate](#coordinate)               |
| **compression**       | `string`  | Compression type of the coordinate           | Conditional  | [compression](#compression)             |

Additional DGGS-specific parameters are allowed (see [DGGS specific parameters](dggs-specific-parameters)).

#### name

The canonical name of the DGGS, normalized to a lower-cased string.

- **Type**: `string`
- **Required**: &#10003; Yes

#### refinement_level

Also called the "depth" or "order", this parameter describes the size of the DGGS cells.

- **Type**: `integer | null`
- **Required**: &#10003; Yes

It MUST NOT be `null` unless the associated coordinate describes variable-sized cells.

#### ellipsoid

The ellipsoid describes the reference system of the DGGS. See the [ellipsoid object](ellipsoid-object) for more information.

- **Type**: `object`
- **Required**: &#10005; No

If not given, a sphere with a radius of `6370997 m` MUST be assumed.

#### spatial_dimension

The name of the spatial dimension.

- **Type**: `string`
- **Required**: &#10003; Yes

#### coordinate

`coordinate` points to the array containing the cell ids. If not provided, the entire domain must be covered and the `refinement_level` MUST NOT be `null`.

- **Type**: `string`
- **Required**: &#10005; No

#### compression

`compression` describes the cell id compression method chosen. It MUST be provided when the `coordinate` was provided, and MUST be missing otherwise. If `refinement_level` is `null`, `compression` MUST be `"none"`.

Uncompressing the cell ids MUST result in an array of the same length as the `spatial_dimension`.

- **Type**: `string`
- **Required**: Conditional

The following values are supported:

- `"none"`: the array referenced by `coordinate` MUST be 1-dimensional and have the same size as the `spatial_dimension`.
- `"compacted"`: the array referenced by `coordinate` MUST be 1-dimensional.
- `"ranges"`: the array referenced by `coordinate` MUST have a shape of `(n_ranges, 2)` that describes the contiguous ranges covered.

### Ellipsoid object

The ellipsoid object is modelled after [`projjson`](https://proj.org/en/stable/specifications/projjson.html)'s definition. It can describe either a sphere or an ellipsoid.

Following `projjson` and WKT the **name** is required to help compare the values in the ellipsoid object against other sources, but should not be used to infer the values. For examples, look for the ellipsoid fields in these CRS definitions:

| Naming Authority                        | URL                                                    |
| --------------------------------------- | ------------------------------------------------------ |
| European Petroleum Survey Groups (EPSG) | http://www.opengis.net/def/crs/EPSG or http://epsg.org |
| International Astronomical Union (IAU)  | http://www.opengis.net/def/crs/IAU                     |
| Open Geospatial Consortium (OGC)        | http://www.opengis.net/def/crs/OGC                     |
| ESRI                                    | https://spatialreference.org/ref/esri/                 |

(taken from the `proj:code` documentation of the [`proj` convention](https://github.com/zarr-conventions/proj))

#### Sphere

|            | Type     | Description                       | Required     |
| ---------- | -------- | --------------------------------- | ------------ |
| **name**   | `string` | Human-readable name of the sphere | &#10003; Yes |
| **radius** | `number` | The radius of the sphere          | &#10003; Yes |

#### Ellipsoid

|                        | Type     | Description                             | Required     |
| ---------------------- | -------- | --------------------------------------- | ------------ |
| **name**               | `string` | Human-readable name of the ellipsoid    | &#10003; Yes |
| **semi_major_axis**    | `number` | The semimajor axis of the ellipsoid     | &#10003; Yes |
| **semi_minor_axis**    | `number` | The semiminor axis of the ellipsoid     | Conditional  |
| **inverse_flattening** | `number` | The inverse flattening of the ellipsoid | Conditional  |

`semi_minor_axis` and `inverse_flattening` are mutually exclusive.

### DGGS specific parameters

Some DGGS have parameters other than `refinement_level`, which can be added to the `dggs` object. This section contains standardized extensions for common DGGS.

#### HEALPix

The HEALPix DGGS (`"name": "healpix"`) has one additional required parameter:

|                     | Type     | Description             | Required     |
| ------------------- | -------- | ----------------------- | ------------ |
| **indexing_scheme** | `string` | HEALPix indexing scheme | &#10003; Yes |

The **indexing_scheme** parameter describes the space-filling curve used to index the cells.

Known values are:

- `nested` and `ring` (the base indexing schemes). `"refinement_level"` must be an integer between 0 and 29.
- indexing schemes that encode the refinement level in the cell ids: `zuniq`, `nuniq`, and many others ending with `uniq`). `"refinement_level"` MUST be an integer between 0 and 29 to indicate constant-sized cells, and MUST be `null` otherwise.

Additional indexing schemes are allowed, with no restrictions on the value of `"refinement_level"`.

Until specifying non-default schemes is possible, compressed coordinates must use the following indexing schemes:

| Compression   | Scheme   | Level |
| ------------- | -------- | ----- |
| **compacted** | `zuniq`  | null  |
| **ranges**    | `nested` | 29    |

#### IGEO7

IGEO7 (`"name": "igeo7"`) is an aperture 7 hexagonal equal-area DGGS on the ISEA projection (twelve pentagons) with hierarchical Z7 cell ids, as implemented in DGGRID version 8 (hierarchical index system `Z7`, integer form). It has these additional parameters:

|                        | Type     | Description                                      | Required    | Default                         |
| ---------------------- | -------- | ------------------------------------------------ | ----------- | ------------------------------- |
| **indexing_scheme**    | `string` | Cell id scheme                                   | &#10005; No | `"z7"`                          |
| **dggs_vert0_lon**     | `number` | Longitude of icosahedron vertex 0 in degrees     | &#10005; No | `11.2`                          |
| **dggs_vert0_lat**     | `number` | Latitude of icosahedron vertex 0 in degrees      | &#10005; No | `58.28252559`                   |
| **dggs_vert0_azimuth** | `number` | Azimuth from vertex 0 to the adjacent vertex     | &#10005; No | `0.0`                           |
| **rotation_pattern**   | `string` | Orientation of the aperture 7 sub-grids by level | &#10005; No | `"alternating_cw_odd_ccw_even"` |
| **ranges_count**       | `string` | How the intervals of a `ranges` coordinate count | Conditional | `"structural"`                  |

The **indexing_scheme** `z7` stores each cell as an unsigned 64-bit integer: the base cell (0–11) in the top 4 bits, followed by 20 base 7 digits of 3 bits each, from the coarsest level down. The digits below `refinement_level` are padded with `7`. `refinement_level` MUST be an integer between 0 and 20, or `null` for variable-sized cells. At a fixed level, the numeric order of the ids is the hierarchical order: the descendants of any cell form one contiguous block. Additional indexing schemes are allowed.

The orientation parameters use the names of the DGGRID parameters. Their defaults place vertex 0 at 11.2°E. DGGRID's default for ISEA grids is 11.25°E, which moves every cell by about 2.9 km at 58°N, so writers SHOULD always state the three values. `rotation_pattern` records how the aperture 7 sub-grids alternate between levels: clockwise at odd levels and counter-clockwise at even levels, which the Z7 neighbour arithmetic relies on. No other value is defined.

IGEO7 cells are defined on the WGS84 ellipsoid: geodetic latitudes are converted to authalic latitudes before the ISEA projection. Writers SHOULD therefore always include the WGS84 `ellipsoid` object.

A `ranges` coordinate holds `[first, last]` pairs of `z7` ids at `refinement_level`, with both ends **inclusive**. (HEALPix `ranges` are fixed to the `nested` scheme at level 29; IGEO7 ranges are given at the level of the data.) A `compacted` IGEO7 coordinate would hold `z7` ids of mixed levels, whose padding gives the level of each id; its parameters are left to the general discussion of compressed coordinates.

A row of a `ranges` coordinate covers the ids from `first` to `last` on the _structural line_ of the level: `base_cell × 7^L` plus the `L` digits read as a base 7 number, which has `12 × 7^L` positions. Each pentagon lacks one child digit: an id whose first non-zero digit is `2` (base cells 0–5) or `5` (base cells 6–11) names no cell. A level therefore holds `10 × 7^L + 2` cells, and the remaining positions are deleted slots. **ranges_count** states how a row maps to positions along `spatial_dimension`:

- `"structural"` (default): one position per structural slot from `first` to `last`.
- `"existence"`: one position per existing cell from `first` to `last`.

The two agree for rows that contain no deleted slot, which is the case when a writer ends a row wherever the next position is a missing cell or a deleted slot. Such writers SHOULD declare `"structural"`, the count that existing IGEO7 tools assume.

## Examples

### HEALPix

Uncompressed subdomain:

```json
{
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/dggs/refs/tags/v1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/dggs/blob/v1/README.md",
        "uuid": "7b255807-140c-42ca-97f6-7a1cfecdbc38",
        "name": "dggs",
        "description": "Discrete Global Grid Systems convention for zarr"
      }
    ],
    "dggs": {
      "name": "healpix",
      "refinement_level": 10,
      "indexing_scheme": "nested",
      "spatial_dimension": "cells",
      "ellipsoid": {
        "name": "WGS84",
        "semi_major_axis": 6378137.0,
        "inverse_flattening": 298.257223563
      },
      "coordinate": "cell_ids",
      "compression": "none"
    }
  }
}
```

Full domain, spherical, missing coordinate:

```json
{
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/dggs/refs/tags/v1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/dggs/blob/v1/README.md",
        "uuid": "7b255807-140c-42ca-97f6-7a1cfecdbc38",
        "name": "dggs",
        "description": "Discrete Global Grid Systems convention for zarr"
      }
    ],
    "dggs": {
      "name": "healpix",
      "refinement_level": 16,
      "indexing_scheme": "nested",
      "spatial_dimension": "cells"
    }
  }
}
```

### IGEO7

Level 10 subdomain (Estonia) with a `ranges` coordinate:

```json
{
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/dggs/refs/tags/v1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/dggs/blob/v1/README.md",
        "uuid": "7b255807-140c-42ca-97f6-7a1cfecdbc38",
        "name": "dggs",
        "description": "Discrete Global Grid Systems convention for zarr"
      }
    ],
    "dggs": {
      "name": "igeo7",
      "refinement_level": 10,
      "indexing_scheme": "z7",
      "dggs_vert0_lon": 11.2,
      "dggs_vert0_lat": 58.28252559,
      "dggs_vert0_azimuth": 0.0,
      "rotation_pattern": "alternating_cw_odd_ccw_even",
      "spatial_dimension": "cell_ids",
      "ellipsoid": {
        "name": "WGS84",
        "semi_major_axis": 6378137.0,
        "inverse_flattening": 298.257223563
      },
      "coordinate": "cell_id_ranges",
      "compression": "ranges",
      "ranges_count": "structural"
    }
  }
}
```

## Acknowledgements

This template is based on the [STAC extensions template](https://github.com/stac-extensions/template/blob/main/README.md).
