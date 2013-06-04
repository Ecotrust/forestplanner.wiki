This app relies on a lot of pre-loaded data, much of it required for basic operation.

### Models with fixtures installed with import_data command:
  * RasterDataset 
  * IdbSummary
  * County
  * FVSSpecies
  * TreeliveSummary
 
### Models with fixtures installed with initial_data.json [1]:
  * FVSVariant
  * Rx

### Models with fixtures installed manually:

##### SpatialConstraint (not currently required in Alpha)

##### FVSAggregate and ConditionVariantLookup
* Run fvsbatch

IF schema / parsing has changed

```
1. manually run extract.py on a single untarred .bz directory.
2. copy model defn 
3. schemamigration 
4. migrate 
5. alter postgres COPY in import_data to match schema
```

ELSE

* sed merge csvs (see below)

```
cd /usr/local/data/out
# copy header
sed -n 1p `ls var*csv | head -n 1` > merged.csv
#copy all but the first line from all other files
for i in var*.csv; do sed 1d $i >> merged.csv ; done
```

* make sure number of rows matches expected

```
ls -1 var*csv | wc -l  # 402
cat `ls var*csv | head -n 1` | wc -l # expect 127; minus header => 126 data rows
cat merged.csv | wc -l # 402 * 126 + 1 = 50653
```

* make sure number of columns matches expected

```
# find number of commas
fgrep -o , merged.csv | wc -l  # 3241792
# should be exactly divisible by number of rows (eg. 3241792 %  50653 == 0)
# 3241792/ 50653.0 == 64.0 == (number of expected columns - 1)
```

* TODO inspect & QC pre DB

* copy csv to `lot/fixtures/downloads/fvsaggregate.csv`

* delete old records

```
sudo su postgres
psql -d forestplanner
    
DELETE FROM trees_fvsaggregate;
DELETE FROM trees_conditionvariantlookup;
```

* run `manage.py import_data`

* after data is imported, datamigration is likely necessary:

```
    whenever fake_scenariostands changes:
      from trees.models import Scenario
      from trees.utils import fake_scenariostands
      for scenario in Scenario.objects.all():
        try:
          fake_scenariostands(scenario)
        except:
          pass
    when conditionvariantlookup changes (ie when fvsaggregate is updated):
        rerun impute_nearest_neighbor task on all existing stands
        python manage.py clear_cache
        (i.e. for stand in stands: stand.cond_id = None; stand.save())
```

* TODO 
inspect & QC after loading in database
TODO create/backup/distribute fixtures & move fvsaggregate.csv up to ninkasi (zipped?)
profile queries and optimize indices

7. Current indicies
```
        -- not sure which of thse are helpful or not, need to do some EXPLAIN ANALYZEs on real data
        CREATE INDEX idx_trees_fvsaggregate_cond ON trees_fvsaggregate (cond);
        CREATE INDEX idx_trees_fvsaggregate_rx ON trees_fvsaggregate (rx);
        CREATE INDEX idx_trees_fvsaggregate_"offset" ON trees_fvsaggregate ("offset");
        CREATE INDEX idx_trees_fvsaggregate_site ON trees_fvsaggregate (site);
        CREATE INDEX idx_trees_fvsaggregate_var ON trees_fvsaggregate (var);
        CREATE INDEX idx_trees_fvsaggregate_year ON trees_fvsaggregate (year);
        CREATE INDEX idx_trees_fvsaggregate_site_var ON trees_fvsaggregate (site, var);
```

## Notes

[1] To create trees initial_data fixture:
    ```python manage.py dumpdata --indent=2 trees.fvsvariant trees.rx > trees/fixtures/initial_data.json```