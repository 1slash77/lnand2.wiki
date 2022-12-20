<details><summary>table</summary>

|id|name|city|area_acres|park_visitors|established|type|
|-|-|-|-|-|-|-|
|1|Cabrillo|San Diego|144||-101433600|monument|
|2|Castle Mountains|Barstow|209200||1455235200|monument|
|3|Channel Islands|Ventura|249561|366250|321062400|national_park|
|4|Death Valley|Death Valley|3373063|1678660|783561600|national_park|
|5|Devils Postpile|Sierra Nevada|7980||-1845849600|monument|
|6|Eugene O'Neill|Danville|1590||42336000|historical_site|
|7|Fort Point|San Francisco|29||24883200|historical_site|
|8|Golden Gate|San Francisco|10170||-3147638400|recreation_area|
|9|John Muir|Martinez|3450||-101433600|historical_site|
|10|Joshua Tree|Palms|790636|2942381|783561600|national_park|
|11|Lassen Volcanic|Mineral|106452|499435|-1685059200|national_park|
|12|Lava Beds|Tulelake|466920||-1392076800|monument|
|13|Manzanar|Independence|814||207532800|historical_site|
|14|Muir Woods|Mill Valley|554||-1955923200|monument|
|15|Pinnacles|Piacines|26606|222152|1357776000|national_park|
|16|Redwood|Crescent City|138999|482536|-39398400|national_park|
|17|Rosie the Riveter WWII Home Front|Richmond|145||980899200|historical_site|
|18|San Francisco Maritime|San Francisco|50|4223542|583372800|national_park|
|19|Santa Monica Mountains|Thousand Oaks|156671||279504000|recreation_area|
|20|Sequoia & Kings Canyon|Fresno|461901|415077|-250093440|national_park|
|21|Tule Lake|Tule Lake|1391||1140134400|monument|
|22|Whiskeytown|Whiskeytown|203587||-130896000|recreation_area|
|23|Yosemite|Yosemite|748436|4161087|-2500934400|national_park|

</details>


### SELECT
```
SELECT * FROM park

SELECT city FROM park

SELECT name FROM park
LIMIT 5

SELECT name FROM park
WHERE type = "national_park"

```
