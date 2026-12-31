# Chicago Population Choropleth Map

An interactive MapLibre GL JS choropleth that joins Chicago community-area boundaries with ACS 2023 population records from the City of Chicago Data Portal.

- **Live application:** https://janah-source.github.io/neighborhood-choropleth-etl-map/
- **Portfolio:** https://janah-source.github.io/geospatial-etl-portfolio/

## Technologies
JavaScript (ES6+), Fetch API, City of Chicago Data Portal, GeoJSON, MapLibre GL JS 4.7.1, HTML, and CSS.

## Data workflow

### Extract
The application retrieves two public datasets in parallel:
- Community-area boundary GeoJSON from the City of Chicago Data Portal (`igwz-8jzy`).
- ACS 2023 population records from the City of Chicago Data Portal (`t68z-cikk`, filtered to `acs_year=2023`).

### Transform and match
The JavaScript:
- Normalizes community-area names to lowercase alphabetic keys.
- Builds a lookup from the population records.
- Assigns each boundary feature its community name and matched population value.
- Counts the number of boundary features with a matched population value.
- Assigns a null value when a boundary name has no matching population value.

The current implementation does not claim duplicate-area removal or a Raw/Loaded/Dropped record-count pipeline. It reports the matched-area count and throws an error if no areas match.

### Visualize
MapLibre GL JS renders community-area polygons with a four-color graduated fill based on population values. The application also:
- Adds community boundary outlines.
- Calculates map bounds from the returned geographic features.
- Builds a population legend from the observed minimum and maximum values.
- Displays a popup with the community-area name and population value when a polygon is clicked.

## Hosting
The application is published as a static site on GitHub Pages. The repository currently has no custom `.github/workflows` deployment file.

## Source
See [index.html](./index.html) for the complete implementation.
