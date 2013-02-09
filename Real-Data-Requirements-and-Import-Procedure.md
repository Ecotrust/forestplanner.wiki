Four main considerations
# How to preprocess data
# How to import from the original data sources
# How to create fixtures
# How to load fixtures onto instances
`python manage.py import_data` OR `fab dev install_data` 

## Rasters
TODO

## Models

### County
Shapefile backed, use load_shp

###FVSVariant
Shapefile backed, use load_shp

### FVSSpecies
?

### IdbSummary
load from tsv, `/idb_import/treelive_summary/unpivoted/Tbl...csv`

### TreeliveSummary
load from tsv, `/idb_import`