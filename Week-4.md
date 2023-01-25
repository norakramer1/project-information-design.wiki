In week 4 ben ik begonnen met het maken van de stacked barchart. Hiervoor moest ik eerste de verzamelde data opschonen en klaar maken om te gebruiken in d3.js. 

## Jaren
Eerst heb ik alle `unitdate` tags verzameld en doormiddel van een regular expression het jaar geprobeerd te extracten. Ik heb dit gedaan door over de data heen te mappen en een nieuwe array te maken die alleen 4 letters achter elkaar returned. Dit moest zo omdat datums op heel veel verschillende manieren zijn weergegeven en dit de enige manier leek om een jaartal te vinden. 

## Online of offline tellen
Daarna wilde ik van elke tag weten of het online beschikbaar was of niet. Hier had ik al voor gezorgd door de links te tellen maar ik wist alleen het aantal links en niet waar deze bij hoorde. Uiteindelijk heb ik een nieuw object gemaakt dat de hoeveelheid keren dat een jaartal (bijv. 1801) voorkomt telt en daarvan telt of het online of offline is. 

Uiteindelijk kreeg ik een array van objecten die er zo uitziet:
`total` heeft te maken met hoe d3.js de data moet indelen om een stacked barchart te maken.

```javascript

[
    {
        "year": "1800",
        "online": 72,
        "offline": 20,
        "total": [
            {
                "year": "online",
                "totalCount": 72
            },
            {
                "year": "offline",
                "totalCount": 20
            }
        ],
        "allTotal": 92
]


```

## D3.js
Ik wilde een stacked bartchart laten zien die dynamisch de jaren laat zien en hoeveel in dat jaar online beschikbaar is. Hiervoor moet de data anders opgemaakt worden. Stacked barcharts werken in lagen. Online is 1 laag en offline is 1 laag. Om de "stack" te maken moet iedere laag weten waar de vorige is geëindigd. hiervoor kun je met `d3.stack()` een x,y en y0 key/value pair genereren. y0 gaat over welke positie het blok eronder eindigt zodat de volgende laag daar kan beginnen. Toen dit eindelijk doordrong was de barchart snel gemaakt.