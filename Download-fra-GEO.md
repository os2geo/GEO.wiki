Du kan hente eller vise data fra GEO.os2geo.dk som GeoJSON fra QGIS

### Dan det rigtige link:
1. Log ind din organisation på geo.os2geo.dk
1. Vælg den database du ønsker at få vist i QGIS
1. Tryk på den knap der hedder GeoJSON, dermed åbnes en ny fane i browseren
1. Kopier URL strengen - den ser fx sådan ud: http://geo.os2geo.dk/api/export/db-9e9b674ee499b4ff06bfe3cbef2df726
1. Tilføj login og password, så den kommer til at se ud som følger: http://rune%40addin.dk:1234@geo.os2geo.dk/api/export/db-9e9b674ee499b4ff06bfe3cbef2df726
Husk at @ i mailadressen skal erstattes med %40

### Indlæs i QGIS
* Ovenstående link indsættes i QGIS under Add vector layer -> Protocol