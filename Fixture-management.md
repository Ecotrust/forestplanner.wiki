This app relies on a lot of pre-loaded data, much of it required for basic operation.

### Models with fixtures installed with import_data command:
  * RasterDataset 
  * IdbSummary
  * County
  * FVSSpecies
  * ConditionVariantLookup
  * TreeliveSummary
 
### Models with fixtures installed with initial_data.json [1]:
  * FVSVariant
  * Rx

### Models with fixtures installed manually:
  * SpatialConstraint (not currently required in Alpha)
  * FVSAggregate (documented in models.py)


[1] To create trees initial_data fixture:
    ```python manage.py dumpdata --indent=2 trees.fvsvariant trees.rx > trees/fixtures/initial_data.json```