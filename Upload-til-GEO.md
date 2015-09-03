_**OBS!** Jeg har oprettet denne side med nogle eksempler og noter omkring upload af data til GEO. Jeg har haft noterne liggende i forskellige mails. De er IKKE prøvet af hos mig selv og jeg kan derfor ikke garantere rigtigheden, men det er da et udgangpunkt._

# Upload til GEO vha. curl
Der skal bruges curl til følgende. Dette installeres først. curl er blot en ud af mange muligheder for at sende et POST request.

Kommando til opdatering af geojson overlay ved brug af curl:

curl -H "Accept: application/json" -H "Content-Type: application/json; charset=UTF-8" -X POST -u {brugernavn}:{password}  http://geo.os2geo.dk/api/geojson/{konfiguration}/{lag} -d @{fil} 

der skal angives følgende parametre:
brugernavn
password
konfiguration: id på brugerflade konfiguration
lag: id på geojson overlay
fil: navn på geojson fil som skal uploades

konfigurations id kan ses i url på brugerflade opsætning, f.eks.:
http://geo.os2geo.dk/couchdb/app-d2121ee08caf832b73a160f9ea022ad9/_design/config/index.html#/d2121ee08caf832b73a160f9ea08f0bb/configuration/84e198050ac593522a52016516b1e01b/wizard

lag id står under det enkelte geojson overlay

f.eks.

curl -H "Accept: application/json" -H "Content-Type: application/json; charset=UTF-8" -X POST -u rune@addin.dk:1234  http://geo.os2geo.dk/api/geojson/84e198050ac593522a52016516b1e01b/7c6147a8a35f6df3a4f594ca28697760 -d @byudviklingsområder.geojson

Det skulle hermed være muligt automatisk at opdatere geojson overlays. 

