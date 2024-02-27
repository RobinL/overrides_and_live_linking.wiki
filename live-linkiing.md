Assume we do not have a table of all edges

The clusters potentially affected by a record update are:
- Cluster existing record belongs to
- Any clusters that the new record now links to

- Collect all nodes from all those cluster
- Re-run linkage model on those nodes only, and re-cluster
- Update table of clusters accordingly
