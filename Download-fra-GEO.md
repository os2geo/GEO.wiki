## Download til fra en geo.os2geo.dk database til PostGIS
Eksempel: hvis database navnet er db-ac3d5b62ebb8d7ce847c60971109cd56

```CMD
ogr2ogr -f PostgreSQL PG:"dbname=kort host=localhost" http://rune%40addin.dk:1234@geo.os2geo.dk/api/export/db-ac3d5b62ebb8d7ce847c60971109cd56 -nln db-ac3d5b62ebb8d7ce847c60971109cd56
```
husk også lige –t_srs "EPSG:25832"  hvis det skal transformeres til det ”normale” koordinatsystem.

se i øvrigt ogr2ogr dokumentation
http://www.gdal.org/drv_pg.html

## Download til fra en geo.os2geo.dk database til MSSQL
Eksempel: hvis database navnet er db-ac3d5b62ebb8d7ce847c60971109cd56

```CMD
ogr2ogr -f MSSQLSpatial "MSSQL:server=.\SQLEXPRESS;database=gis;trusted_connection=yes" http://rune%40addin.dk:1234@geo.os2geo.dk/api/export/db-ac3d5b62ebb8d7ce847c60971109cd56 -nln db-ac3d5b62ebb8d7ce847c60971109cd56
```

## Hent data direkte ind i QGIS
Du kan hente eller vise data fra GEO.os2geo.dk som GeoJSON fra QGIS

### Dan det rigtige link:
1. Log ind din organisation på geo.os2geo.dk
1. Vælg den database du ønsker at få vist i QGIS
1. Tryk på den knap der hedder GeoJSON, dermed åbnes en ny fane i browseren
1. Kopier URL strengen - den ser fx sådan ud: http://geo.os2geo.dk/api/export/db-9e9b674ee499b4ff06bfe3cbef2df726
1. Tilføj login og password, så den kommer til at se ud som følger: http://rune%40addin.dk:1234@geo.os2geo.dk/api/export/db-9e9b674ee499b4ff06bfe3cbef2df726
Husk at @ i mailadressen skal erstattes med %40 (hvis i en bat fil, så skal der evt. anvender %%40)

### Indlæs i QGIS
* Ovenstående link indsættes i QGIS under Add vector layer -> Protocol

## Eksempel på bat-fil til indlæsning i MSSQL server vha. ogr2ogr
Tilret følgende, indsæt i en simpel tekst fil og gem den med efternavnet .bat

```CMD
REM @echo off
REM Grundindstillinger
REM Root OSGEO4W home dir to the same directory this script exists in

REM Kan variere. Hvis man har 64-bit er standard-mappen anderledes. 
REM set OSGEO4W_ROOT=C:\OSGeo4w64 
set OSGEO4W_ROOT=C:\OSGeo4w

echo. & echo OSGEO4W home is %OSGEO4W_ROOT% & echo.

set PATH=%OSGEO4W_ROOT%\bin;%PATH%
for %%f in ("%OSGEO4W_ROOT%\etc\ini\*.bat") do call "%%f"

REM Databaseforbindelse
SET db_connection=MSSQL:server=minservernavn;database=mindatabasenavn;trusted_connection=yes

REM Login-oplysninger (%%40 betyder @)
SET brugernavn=min%%40emailadresse.dk
SET password=mithemmeligepassword

REM Lagoplysninger (database id er uden 'db-'-præfixet)
SET db_id=[database ID]
SET tabelnavn=[Navn på tabellen]

REM ogr
ogr2ogr -overwrite -lco "OVERWRITE=YES" -f MSSQLSpatial "%db_connection%" "http://%brugernavn%:%password%@geo.os2geo.dk/api/export/db-%db_id%" OGRGeoJSON -t_srs "EPSG:25832" -nln %tabelnavn%
```