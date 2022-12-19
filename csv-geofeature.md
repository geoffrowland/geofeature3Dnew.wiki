##  csv-geofeature 0.1

**csv-geofeature** is a specification for publishing **point** geospatial data in CSV format to open data portals. Datasets in this format are supported by [TerriaJS](https://github.com/terriajs/terriajs) (and hence the [GeoFeature](http://nationalmap.gov.au/)) and are intended to be as reusable as possible.

Datasets with line feature or explicit polygons (instead of references to standard polygon boundaries) are not covered by this standard, and should be provided as GeoJSON.

**Document Status: initial use. This document will evolve, but it is unlikely that field names currently recommended will become deprecated.**

### Terminology

* **Recommended**: The best field name for maximum reusability. High priority for support in TerriaJS (the software that runs GeoFeature). Sometimes several options are recommended, depending on your need for precision.
* **Accepted**: A field name which is reasonably reusable. Generally supported by TerriaJS.
* **Discouraged**: A field name which is ambiguous or not intuitive to a wide audience, but may be commonly used due to existing software. Possibly supported by TerriaJS but may be discontinued.

It is generally acceptable to include "discouraged" fields if there are also recommended or accepted fields as the recommended or accepted fields will be used.


### Goals

In designing this specification, we have tried to balance these goals:

* Maximising the chance that existing CSV files may accidentally conform, correctly.
* Allowing motivated dataset publishers to be very precise about the exact boundaries their data relates to.
* Making column names guessable without consulting the specification.
* Encouraging the production of datasets which are easy to use by consumers who are unaware of this specification.
* Aligning with attribute names already used by authorities.

### General recommendations

The CSV format MUST:

* Consist only of one header row followed by data rows (no other metadata within the file)
* Use `,` as field delimiter
* Use `\r\n` (Windows) or `\n` (Linux, OSX) as end of line character
* Use double quotes around any value containing a comma, and double-double quotes to represent double quotes: `"like ""this"""`
* MUST NOT contain a column with header name: `id`. Note: uppercase `ID` column is allowed.

It SHOULD be encoded in UTF-8. Headers are not considered to be case-sensitive.

### Quick summary

Tables should look like this:

    ID,Name,Lat,Lon
    1,Bacchus Marsh Airport,-37.7313,144.4212

A latitude/longitude pair should be provided.

## Point data (latitude & longitude)

To encode individual points with a latitude and longitude, two fields are required. Each MUST be a number in decimal degrees. Numbers SHOULD NOT be enclosed in double quotes.

##### Recommended field names
* `Lat`, `Lon`

##### Accepted field names
* `Latitude`, `Longitude`;
* `Lat`, `Lng`, `Long`

##### Discouraged
* `x`, `y`; 
* `WKT` (single column with data in `POINT(-37.8 144.9)` format); 
* `easting`, `northing`; 
* combined format: `(-37.8, 144.9)`; 
* GeoJSON

Locations SHOULD be given in the WGS84 datum ([EPSG:4326](http://spatialreference.org/ref/epsg/4326/)). The datum chosen SHOULD be indicated in the metadata for the dataset. (There is currently no standard for this.)

## Dates and times

An optional `date` field MAY be used to indicate a date (and, optionally) time associated with a row. 
These formats of ISO8601 are acceptable:

Format|Example|Description
------|-------|-----------
`yyyy`|2004   |
`yyyy-mm`|2004-05
`yyyy-mm-dd`|2004-05-01
`yyyy-mm-ddThh:mm:ss`|2004-05-01T19:43:16|recommended format without timezone (literal "T")
`yyyy-mm-dd hh:mm:ss`|2004-05-01T19:43:16|alternative format without timezone
`yyyy-mm-ddThh:mm:ssZ`|2004-05-01T19:43:16Z|with UTC timezone (literal "Z")
`yyyy-mm-ddThh:mm:ss+zz`|2004-05-01T19:43:16+11|with timezone specified as + or -
