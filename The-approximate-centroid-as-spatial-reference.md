The quality control needs a spatial reference: any piece of information that identify the original spatial context or position of the Mao Feature.  The only aspect is that greater changes on position will affect this reference, and ... spatial neighbors have similar references.

Example of two "neighbors" _nodes_:

 osm_type |   osm_id   |  wd_id   |   centroid    
----------|------------|----------|---------------
 n        |  198397117 |  2423155 | 2076251592687 
 n        | 2639031029 |  6121911 | 2076252686300

* `<node id="198397117" lat="-27.2196443" lon="-65.5287478">` (wikidata Q2423155).  First  *lat* and *lon* are reduced to "27.2196" and "065.5287", them the two numbers are mixed as "20-76-25-15-92-68-07", that is, the centroid is `2076251592687`.

* `<node id="2639031029" lat="-27.2283033" lon="-65.6600865">` (tag Q6121911).  First  *lat* and *lon* are reduced to "27.2283" and "065.6601" (rounding), them the two numbers are mixed as "20-76-25-26-86-30-00", that is, the centroid is `2076252686300`.

