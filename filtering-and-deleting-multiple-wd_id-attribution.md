The geneneral "spectrum" of duplicated wd_id is
```sql
SELECT wd_id, 
  count(*) as n, count(*) FILTER (WHERE osm_type='r') n_rs, 
  count(*) FILTER (WHERE osm_type='w') n_ws, 
  array_distinct_sort(array_agg(osm_type)) as types, 
  array_distinct_sort(array_agg(substr(centroid,1,5))) geohashes, 
  array_distinct_sort(array_agg(feature_type)) as features 
FROM wdosm.main 
WHERE wd_id is not null group by 1 
HAVING count(*)>2 order by 2 desc;
```