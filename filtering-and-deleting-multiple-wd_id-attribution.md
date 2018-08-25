The geneneral "spectrum" of duplicated wd_id is
```sql
SELECT wd_id, count(*) as n, 
  count(*) FILTER (WHERE osm_type='r') n_rs, 
  count(*) FILTER (WHERE osm_type='w') n_ws, 
  array_distinct_sort(array_agg(osm_type)) as types, 
  array_distinct_sort(array_agg(substr(centroid,1,5))) geohashes, 
  array_distinct_sort(array_agg(feature_type)) as features 
FROM wdosm.main 
WHERE wd_id is not null group by 1 
HAVING count(*)>2 order by 2 desc;
```

Example in BR:

wd_id   | n  | n_rs |  types  |         geohashes          |        features         
--------|----|------|---------|----------------------------|-------------------------
8210330 | 52 |    0 | {w}     |                            | {primary}
  8210223 | 49 |    0 | {w}     |                            | {trunk}
  9636692 | 29 |    0 | {n}     | {6g4f}                     | 
  6110511 | 25 |    1 | {r,w}   |                            | {multipolygon}
  9639950 | 22 |    0 | {w}     |                            | {trunk}
 16496840 | 20 |    0 | {w}     |                            | 
  5430612 | 19 |    3 | {r,w}   |                            | {route,route_master}
  3432482 | 18 |    0 | {w}     |                            | 
   386331 | 17 |    2 | {r,w}   |                            | {waterway}
  5377591 | 17 |    0 | {w}     |                            | {primary}
  3062301 | 17 |    4 | {r,w}   |                            | {route,service}
 15708500 | 16 |    0 | {w}     |                            | {primary}
 29960068 | 16 |    3 | {r,w}   |                            | {route,route_master}
 16928354 | 15 |    2 | {r,w}   |                            | {waterway}
  1878476 | 11 |    1 | {n,r,w} | {6gke}                     | {boundary}
  3308465 | 10 |    2 | {r,w}   |                            | {route}
  2382586 |  9 |    0 | {w}     |                            | 
   191635 |  9 |    1 | {r,w}   |                            | {waterway}
  5430578 |  9 |    0 | {w}     |                            | 
   615486 |  8 |    2 | {r,w}   |                            | {multipolygon,waterway}
 10390134 |  8 |    0 | {w}     |                            | 
 10362727 |  7 |    3 | {r,w}   |                            | {multipolygon,waterway}
  6553067 |  7 |    3 | {r,w}   |                            | {route,route_master}
   806181 |  6 |    0 | {n}     | {6gxp,6yjt,6yjw,7pjj,7pkj} | 
  5613950 |  6 |    0 | {w}     |                            | 
   610817 |  6 |    0 | {n}     | {6yjt,6yjw,7pkj}           | 
  1132936 |  6 |    0 | {w}     |                            | {trunk}
  1482729 |  6 |    1 | {r,w}   |                            | {waterway}
  3375901 |  5 |    0 | {w}     |                            | {trunk}
  3565396 |  5 |    0 | {w}     |                            | {trunk}
 10351316 |  5 |    0 | {w}     |                            | {primary}
 10351363 |  5 |    0 | {w}     |                            | {primary}
  4944343 |  5 |    2 | {n,r}   | {6gyc}                     | {public_transport}
 10362420 |  5 |    0 | {w}     |                            | 
 10362845 |  5 |    0 | {w}     |                            | 
  8779002 |  5 |    1 | {n,r}   | {6gyf}                     | {public_transport}
 25431490 |  5 |    0 | {w}     |                            | {service}

## Grouping and making error 

```sql
select * 
from (
  select wd_id, count(*) as n, 
     count(*) FILTER (WHERE osm_type='r') n_rs,
     max(osm_id) FILTER (WHERE osm_type='r') osm_id 
  from wdosm.main 
  where wd_id is not null 
  group by 1 having count(*)>1
) t where n_rs=1 order by 2 desc;
```

wd_id   | n  | n_rs | osm_id  
----------|----|------|---------
  6110511 | 25 |    1 | 7902731
  1878476 | 11 |    1 |  297643
   191635 |  9 |    1 | 2394867
  1482729 |  6 |    1 | 5122661
  8779002 |  5 |    1 | 7927736
  2883491 |  4 |    1 | 7579804
   703126 |  4 |    1 | 2604158
  6890218 |  4 |    1 | 8192044
  7419392 |  4 |    1 | 7634747
