Beyond what django does automatically, we create these indexes:


# Metrics queries
#### For where clauses
``` 
        CREATE INDEX idx_trees_fvsaggregate_var ON trees_fvsaggregate (var);
        CREATE INDEX idx_trees_fvsaggregate_year ON trees_fvsaggregate (year);
```

#### For the join queries
```
        CREATE INDEX idx_trees_fvsaggregate_cond ON trees_fvsaggregate (cond);
        CREATE INDEX idx_trees_fvsaggregate_rx ON trees_fvsaggregate (rx);
        CREATE INDEX idx_trees_fvsaggregate_offset ON trees_fvsaggregate ("offset");

        CREATE INDEX idx_trees_scenariostand_cond_id ON trees_scenariostand (cond_id);
        CREATE INDEX idx_trees_scenariostand_rx_internal_num ON trees_scenariostand (rx_internal_num);
        CREATE INDEX idx_trees_scenariostand_offset ON trees_scenariostand ("offset");
```

This really doesnt seem to improve anything on the medium-sized table, so lets just drop the indexes. Revisit this when we load the full dataset.
```
DROP INDEX idx_trees_scenariostand_cond_id;
DROP INDEX idx_trees_scenariostand_rx_internal_num;
DROP INDEX idx_trees_scenariostand_offset;
DROP INDEX idx_trees_fvsaggregate_cond;
DROP INDEX idx_trees_fvsaggregate_rx ;
DROP INDEX idx_trees_fvsaggregate_offset;

```