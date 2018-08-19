See also 
* geohexa project: https://github.com/Qarj/geohexa
* [discussion about formula of unique number](https://stackoverflow.com/questions/8285599/is-there-a-formula-to-change-a-latitude-and-longitude-into-a-single-number).

The quality control needs a spatial reference: any piece of information that identify the original spatial context or position of the Mao Feature.  The only aspect is that greater changes on position will affect this reference, and ... spatial neighbors have similar references.

Example of two "neighbors" _nodes_:

 osm_type |   osm_id   |  wd_id   |   centroid    
----------|------------|----------|---------------
 n        |  198397117 |  2423155 | 2076251592687 
 n        | 2639031029 |  6121911 | 2076252686300

* `<node id="198397117" lat="-27.2196443" lon="-65.5287478">` (wikidata Q2423155).  First  *lat* and *lon* are reduced to "27.2196" and "065.5287", them the two numbers are mixed as "20-76-25-15-92-68-07", that is, the centroid is `2076251592687`.

* `<node id="2639031029" lat="-27.2283033" lon="-65.6600865">` (tag Q6121911).  First  *lat* and *lon* are reduced to "27.2283" and "065.6601" (rounding), them the two numbers are mixed as "20-76-25-26-86-30-00", that is, the centroid is `2076252686300`.

As there are no remain lat-long, the value can be encoded into *base36* to be used as short reference.

##  Wikidata spatial duplication

Nodes, two-by-two neighbors can present the same position reference. Real case:

node id | Commom Wikidata ID | Commom position reference
--------|--------------------|--------
[3079105305](https://www.openstreetmap.org/node/3079105305), [679318536](https://www.openstreetmap.org/node/679318536)  |  Q5840797 | 12QPQAOTD
[3072668925](https://www.openstreetmap.org/node/3072668925), [429492560](https://www.openstreetmap.org/node/429492560)  |  Q737967 | 12W3HM03N
