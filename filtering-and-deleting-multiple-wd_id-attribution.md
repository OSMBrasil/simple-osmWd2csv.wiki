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

wd_id   | n  | n_rs | n_ws |  types  |               geohashes               |        features         
--------|----|------|------|---------|---------------------------------------|-------------------------
8210330 | 52 |    0 |   52 | {w}     |                                       | {primary}
  8210223 | 49 |    0 |   49 | {w}     |                                       | {trunk}
  9636692 | 29 |    0 |    0 | {n}     | {6g4f9,6g4fc,6g4fd,6g4fe,6g4ff,6g4fg} | 
  6110511 | 25 |    1 |   24 | {r,w}   |                                       | {multipolygon}
  9639950 | 22 |    0 |   22 | {w}     |                                       | {trunk}
 16496840 | 20 |    0 |   20 | {w}     |                                       | 
  5430612 | 19 |    3 |   16 | {r,w}   |                                       | {route,route_master}
  3432482 | 18 |    0 |   18 | {w}     |                                       | 
   386331 | 17 |    2 |   15 | {r,w}   |                                       | {waterway}
  5377591 | 17 |    0 |   17 | {w}     |                                       | {primary}
  3062301 | 17 |    4 |   13 | {r,w}   |                                       | {route,service}
 15708500 | 16 |    0 |   16 | {w}     |                                       | {primary}
 29960068 | 16 |    3 |   13 | {r,w}   |                                       | {route,route_master}
 16928354 | 15 |    2 |   13 | {r,w}   |                                       | {waterway}
  1878476 | 11 |    1 |    9 | {n,r,w} | {6gke6}                               | {boundary}
  3308465 | 10 |    2 |    8 | {r,w}   |                                       | {route}
  2382586 |  9 |    0 |    9 | {w}     |                                       | 
   191635 |  9 |    1 |    8 | {r,w}   |                                       | {waterway}
  5430578 |  9 |    0 |    9 | {w}     |                                       | 
   615486 |  8 |    2 |    6 | {r,w}   |                                       | {multipolygon,waterway}
 10390134 |  8 |    0 |    8 | {w}     |                                       | 
 10362727 |  7 |    3 |    4 | {r,w}   |                                       | {multipolygon,waterway}
  6553067 |  7 |    3 |    4 | {r,w}   |                                       | {route,route_master}
   806181 |  6 |    0 |    0 | {n}     | {6gxp9,6yjtu,6yjwh,7pjj0,7pkj6}       | 
  5613950 |  6 |    0 |    6 | {w}     |                                       | 
   610817 |  6 |    0 |    0 | {n}     | {6yjtu,6yjw5,6yjwh,7pkj6}             | 
  1132936 |  6 |    0 |    6 | {w}     |                                       | {trunk}
  1482729 |  6 |    1 |    5 | {r,w}   |                                       | {waterway}
  3375901 |  5 |    0 |    5 | {w}     |                                       | {trunk}

