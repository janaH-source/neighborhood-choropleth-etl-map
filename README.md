# neighborhood-choropleth-etl-map
• Interactive map that fetches, joins, and shades neighborhood indicators in the browser
Interactive map that fetches, joins, and shades neighborhood indicators in the browser Neighborhood Choropleth ETL & Map
A lightweight web project that pulls neighborhood boundary polygons and numeric indicator records from public open-data feeds, cleans and joins them in the browser, and plots them on an interactive map.
What It Does
• Extract: Fetches public neighborhood boundary GeoJSON feeds and indicator summary tables directly in the browser with no API key or backend server. • Transform: Filters out non-neighborhood zones, drops records with missing values or unmatched boundary IDs, removes duplicate area keys, and flips GeoJSON's [longitude, latitude] order into [latitude, longitude] for mapping. • Load: Plots boundary polygons shaded by value bracket (low, moderate, high) and tracks Raw, Loaded, and Dropped counts to surface data-quality filtering.
Design Trade-Off
Running the ETL pipeline client-side keeps hosting free and setup simple via GitHub Pages, at the cost of not storing historical snapshots unless paired with a scheduled workflow later.
Status
Repository and GitHub Pages deployment are configured under janah-source/neighborhood-choropleth-etl-map. Final map file upload is queued for desktop polish.
