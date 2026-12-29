# edu.umass
This is the canonical and most up-to-date source for geospatial metadata for [UMAP GeoData](https://geodata.library.umass.edu/), the UMass Amherst Portal for Geospatial Data.

## File Structure
We use folders to group metadata records by resource class (Collections, Datasets, etc.).

## Our Metadata
Metadata is provided in the [OGM Aardvark](https://opengeometadata.org/ogm-aardvark/) format and validated against [`geoblacklight-schema-aardvark.json`](https://github.com/geoblacklight/geoblacklight/blob/main/schema/geoblacklight-schema-aardvark.json). Updates are made whenever new items are added to UMAP GeoData, or when we make corrections.

Custom fields:
* `umass_geonameID_s`: [GeoNames](https://www.geonames.org/) ID; used to describe the spatial coverage.
* `umass_annotated_s`: specific to historical aerial photographs; describes the extent of markings on the photos.

## How We Handle Withdrawn Records
Withdrawn records are listed in `withdrawn.json`. See below for contact information if you'd like to request a record be taken down.

## How to Contribute
If you find any issues, feel free to create an issue in this repository or contact us at librarydataservices@umass.edu.