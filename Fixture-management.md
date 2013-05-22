This app relies on a lot of pre-loaded data, much of it required for basic operation.

### Fixtures installed with import_data command:
  * RasterDataset 
  * IdbSummary
  * County
  * FVSSpecies
  * ConditionVariantLookup
  * TreeliveSummary
 
### Fixtures installed with initial_data.json [1]:
  * FVSVariant
  * Rx

### Fixtures installed manually:
  * SpatialConstraint (not required)
  * FVSAggregate (documented in models.py)


[1] To create trees initial_data fixture:
    ```python manage.py dumpdata --indent=2 trees.fvsvariant trees.rx > trees/fixtures/initial_data.json```