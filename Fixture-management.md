This app relies on a lot of pre-loaded data, much of it required for basic operation.

### Models with fixtures installed with import_data command:
  * RasterDataset 
  * IdbSummary
  * County
  * FVSSpecies
  * TreeliveSummary
  * FVSAggregate [1]
  * ConditionVariantLookup [1]

1. [Procedures for updating these from new GYBatch runs](https://github.com/Ecotrust/land_owner_tools/wiki/Fixture-management#fvsaggregate-and-conditionvariantlookup-the-multi-csv-way-for-production-machines)

2. All of these data are downloaded from `http://labs.ecotrust.org/forestplanner/data/*` if they are not already on your local drive. The `labs` url should be considered the authoritative source for this info. 
 
### Models with fixtures installed with initial_data.json (happens automatically on migrate):
  * FVSVariant
  * Rx
  * TimberPrice

If the data get updated, re-create the initial_data fixture and commit it:
    ```python manage.py dumpdata --indent=2 trees.fvsvariant trees.rx trees.timberprice > trees/fixtures/initial_data.json```

### Models with fixtures that you MAY want to install manually:

##### SpatialConstraint (not currently required in Alpha)

##### FVSAggregate and ConditionVariantLookup (THE MULTI-CSV WAY for production machines)
* Run fvsbatch

* Copy over csvs to production machine (all in a single directory so xfs filesystem is recomended)

* create files.txt, a list of all growth-yield-batch csvs to load.
```
ls -1 /mnt/ebsFINAL/*.csv > files.txt
```

* COPY csvs into postgres. See [copy.sh](https://github.com/Ecotrust/growth-yield-batch/blob/master/scripts/copy.sh)

* `VACUUM ANALYZE trees_fvsaggregate` ... if a huge chunk of the table has been deleted/updated, might look into running `VACUUM FULL`.
  
* Populate conditionvariantlookup table based on fvsaggregate table
```
INSERT INTO trees_conditionvariantlookup(cond_id, variant_code)
  SELECT cond as cond_id, var as variant_code
  FROM trees_fvsaggregate
  GROUP BY cond, var
```

* Create indicies; see [Indexing Postgres Tables](Indexing Postgres Tables) . If indexes already exist, you should probably reindex them by 
```
-- Don't blindly run these! Use your judgement as to whether these are necessary
CLUSTER trees_fvsaggregate USING idx_trees_fvsaggregate_cond;
REINDEX TABLE trees_fvsaggregate;
REINDEX TABLE trees_conditionvariantlookup;
VACUUM ANALYZE;
```

* after data is imported, datamigration *may* be necessary. If the new fvsaggregate data can and should impact a stand's nearest neighbor match, it might be necessary to rerun the nearest neighbor process on those stands:
```
python manage.py clear_cache
python manage.py shell

from trees.models import Scenario, Stand, ScenarioNotRunnable
from trees.utils import fake_scenariostands

# how many don't currently have cond_ids
Stand.objects.filter(cond_id=None).count()

# Rerun impute_nearest_neighbor task on all existing stands
for stand in Stand.objects.all():   #  or filter(...):
    stand.cond_id = None
    stand.save()

# Wait for all stand.cond_id to be reimputed. 
Stand.objects.filter(cond_id=None).count()  # should match before count

# Rerun scenarios IF necessary
for scenario in Scenario.objects.all():
    print "-" * 80
    print scenario, scenario.user, scenario.name
    try:
        fake_scenariostands(scenario)
        scenario.run()
    except ScenarioNotRunnable:
        pass
```

For dev machines where you want a smaller chunk of test data, use the `import_data` management command then follow the appropriate migration procedures.