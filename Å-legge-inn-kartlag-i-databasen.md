
## Konfigurasjon av kartlag

### Produktark

Statisk lenke (url) til ekstern "produktark" informasjonsside.

### Faktaark

Lenke til HTML faktaark (URL) for en geografisk lokasjon.  I URLen kan følgende variabler brukes:

 - {lat}: Lengdegrad (flyttall, geografisk EPSG:4326)
 - {lon}: Breddegrad (flyttall, geografisk EPSG:4326)
 - {bbox}: Axis-aligned bounding box i WMS-format, eks. 63,10,64,11 

### WmsUrl

URLen til selve karttjenesten. Kan enten angis bar, bare med rotkatalogen til tjenesten eller med fullstendig capabilities URL (`request=GetCapabilities` osv).

### Wms version

Angir om tjenesten støtter WMS 1.1.0 eller 1.3.0.  Avgjør hvordan parametre håndteres.  Feltet settes automatisk.

### Projeksjon

Angir i hvilken projeksjon 
### KlikkUrl

Lenke til en tjeneste som gir data om punktet brukeren klikker på. I URLen kan de samme variablene som for faktaark brukes. For WMS blir denne utledet fra de andre feltene.

### Klikktekst

Uttrykk som forteller hvordan felter fra svaret fra KlikkUrl skal presenteres i skjermbildet.  I strengen kan følgende typer variabler brukes:

 - <Image ..> - Viser en React komponent
 - {variabel} - Plukker ut en variabel fra dataene

I tillegg til tekst.

Eksempel:
```json
 { "navn": "Oslo", "areal": 22 }
``` 
- Klikktekst: **{navn} ({areal} km²)**
- Gir resultat: **Oslo (22 km²)**

### LegendeUrl 

Lenke til et statisk bilde som viser tegnforklaring for kartlaget
