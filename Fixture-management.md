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
0. Run fvsbatch

IF schema / parsing has changed

```
1. manually run extract.py on a single untarred .bz directory.
2. copy model defn 
3. schemamigration 
4. migrate 
```

ELSE

5. sed merge csvs (see below)

```
    cd /usr/local/data/out
    # copy header
    sed -n 1p `ls var*csv | head -n 1` > merged.csv
    #copy all but the first line from all other files
    for i in var*.csv; do sed 1d $i >> merged.csv ; done
``` 

5b. make sure number of rows matches expected

```
    ls -1 var*csv | wc -l  # 402
    cat `ls var*csv | head -n 1` | wc -l # expect 127; minus header => 126 data rows
    cat merged.csv | wc -l # 402 * 126 + 1 = 50653
```

5c. make sure number of columns matches expected

```
   # find number of commas
    fgrep -o , merged.csv | wc -l  # 3241792
    # should be exactly divisible by number of rows (eg. 3241792 %  50653 == 0)
    # 3241792/ 50653.0 == 64.0 == (number of expected columns - 1)
```

6a. TODO inspect & QC pre DB

6b. copy csv to `lot/fixtures/downloads/fvsaggregate.csv`

7. delete old records

    sudo su postgres
    psql -d forestplanner
    
    DELETE FROM trees_fvsaggregate;
    DELETE FROM trees_conditionvariantlookup;

8. `run manage.py import_data`


9. TODO 
inspect & QC after loading in database
move fvsaggregate.csv up to ninkasi (zipped?)
profile queries and optimize indices



## Notes

[1] To create trees initial_data fixture:
    ```python manage.py dumpdata --indent=2 trees.fvsvariant trees.rx > trees/fixtures/initial_data.json```