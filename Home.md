# Techtrack

# ✈️ Vliegtuigen

## 💡 Project Samenvatting

Dit is een interactieve webapplicatie ontwikkeld voor de minor Information Design. Het doel is om **real-time vluchtdata** te visualiseren met behulp van de AviationStack API. [cite_start]ik focus op het inzichtelijk maken van wereldwijde luchtbewegingen, drukke luchtcorridors, en de 'ademhaling van de wereld' via vliegtuigen[cite: 1, 3, 5, 16].

[cite_start]Gebruikte technologieën zijn **Svelte** voor de structuur en **D3.js** voor de dynamische datavisualisatie[cite: 4, 15].

---

## 🗺 Navigatie & Volledige Documentatie
| Document | Focus | Status |
| :--- | :--- | :--- |
| **[01_Inleiding.md](docs/01_Inleiding.md)** | Doel, tools en projectbeschrijving | **Definitief** |
| **[02_Onderzoek.md](docs/02_Onderzoek.md)** | De centrale onderzoeksvragen en bevindingen | To Do |
| **[03_API_en_Data.md](docs/03_API_en_Data.md)** | API-verkenning en datastructuur | To Do |
| **[04_Visualisatie.md](docs/04_Visualisatie.md)** | Keuzes voor D3.js en interactie | To Do |
| **[05_Ontwikkeling.md](docs/05_Stappenplan.md)** | Voortgangsstatus van de ontwikkeling | To Do |
| **[06_Reflectie.md](docs/06_Reflectie.md)** | Conclusies en leermomenten | To Do |

**Voortgang Tracking:**
Bekijk de **[GitHub Projects Tab](https://github.com/TanPham0000/FlightTracker)** voor de actuele planning, taken en status.
https://www.library.fridoverweij.com/docs/d3tutorial/maps_interaction.html 


Inspiratie en oplossing voor D3 globe functie https://github.com/ben-tiki/d3-globe 
https://svelte.dev/playground/33d086ab38fb42c48c39bd5f191fb890?version=3.46.6

Inspiratie voor project MUST SEE: https://objectiveunclear.com/airloom.html


# 01 Inleiding: Project Vliegtuigen

## 🎯 Doelstelling

[cite_start]Het hoofddoel is het ontwikkelen van een **dynamische webapplicatie** die visueel laat zien hoe de lucht zich constant vult en leegloopt[cite: 5]. [cite_start]Het moet de **'ademhaling van de wereld'** via vliegtuigen inzichtelijk maken[cite: 5, 16].

[cite_start]De focus ligt op het visualiseren van real-time vluchtdata om patronen, drukke corridors en actieve luchthavens inzichtelijk te maken[cite: 3, 6].

## 🛠 Gebruikte Technologieën

| Component | Tool / API | Doel |
| :--- | :--- | :--- |
| **Framework** | Svelte | [cite_start]Voor een component-based en lichtgewicht structuur [cite: 4] |
| **Datavisualisatie** | D3.js | [cite_start]Voor het maken van kaarten, vluchtroutes, en animaties [cite: 4, 15] |
| **Real-time Data** | AviationStack API | Airlabs API | [cite_start]Levert actuele vluchtinformatie (locatie, snelheid, etc.) [cite: 2, 4, 57] |
| **Styling & Structuur** | HTML, CSS, JavaScript | [cite_start]Basisbouwstenen van de webapp [cite: 4] |

## 🔍 Onderzoeksvragen (Leidend voor de Data-Analyse)

[cite_start]De visualisatie zal antwoord moeten geven op de volgende vragen[cite: 7, 8, 9, 10, 11]:

* [cite_start]Welke regio’s hebben op een bepaald moment de meeste vluchten in de lucht? [cite: 7]
* [cite_start]Zijn er patronen te herkennen in drukte per tijdstip of dag? [cite: 8]
* [cite_start]Welke luchthavens hebben de meeste vertrekkende en aankomende vluchten? [cite: 9]
* [cite_start]Hoe snel verandert de luchtactiviteit in een bepaald gebied (real-time)? [cite: 10]
* [cite_start]Welke soorten vliegtuigen komen het meeste voor? [cite: 11]


# 02 Onderzoek
# API zoektocht
Eerste gedachtes en bekeken API's
Noorderlicht:
API: https://openweathermap.org/api 
Een van mijn eerste ideeën was om iets te doen met het noorderlicht: een kaart die laat zien waar en wanneer je het kunt zien, gekoppeld aan weer- en lichtomstandigheden.
De documentatie van OpenWeatherMap is superduidelijk, en je kunt makkelijk data binnenhalen over bewolking, windrichting, temperatuur en zonactiviteit. 
Het leek me tof om een visuele kaart te maken waar je realtime ziet of het "noorderlicht-potentieel" hoog is. Uiteindelijk heb ik dit concept even geparkeerd, omdat ik meer richting nieuws en wereldwijde data wilde.

NS 
API: https://apiportal.ns.nl/ 
Een ander idee was om te kijken naar reistijd, vertragingen of het gebruik van OV-fietsen tussen Amsterdam en Haarlem.
De NS heeft echt fantastische documentatie, overzichtelijk, goed beschreven en makkelijk te gebruiken. Hiermee zou ik bijvoorbeeld kunnen visualiseren hoeveel vertragingen er op een specifieke route zijn, of hoe vaak een trein uitvalt per dag.

# Wereld nieuws
Ik vind het interessant om te onderzoeken waar het meeste nieuws vandaan komt. Wordt er bijvoorbeeld meer geschreven over de VS dan over Afrika of Zuid-Amerika? En welke landen krijgen het minst aandacht?
Het probleem is dat veel van deze API’s duur zijn of beperkte locatie-informatie geven.
Een mogelijke oplossing is om headlines te filteren op keywords of landnamen dat kan bijvoorbeeld met de World News API of NewsAPI.
Wereld nieuws api:
https://newsapi.org/docs/get-started https://countrylayer.com/?utm_source=APILayerProductPage&utm_medium=Referral https://developer.ap.org/ap-metadata-services/ https://github.com/TheAssociatedPress/APISamples/blob/master/APMS/annotations.md
https://worldnewsapi.com/ te duur, 50 api calls per dag
https://pudding.cool/2018/12/countries/ 
https://developer.nytimes.com/ 
https://mediastack.com/documentation 

Nederlands nieuws:
https://newsapi.org/s/netherlands-news-api 
https://docs.gnews.io/ 

# Post gedrag op Reddit
API: https://www.reddit.com/dev/api 
Een iets andere invalshoek was om te kijken naar postgedrag op Reddit.
Bijvoorbeeld: over welke landen of onderwerpen wordt het meest gepost, of welke thema’s wereldwijd trending zijn. De Reddit API is gratis en redelijk uitgebreid, dus het zou leuk zijn om te combineren met sentimentanalyse of geografische data.

Concept
Techtrack concept – Flight Tracker API

Projecttitel: "Vliegtuigen in Beweging – Een visuele blik op de lucht"
	
Beschrijving:
Voor mijn minor Information Design wil ik een interactieve webapp maken die real-time data van vliegtuigen visualiseert. Het idee is om met behulp van de AviationStack API te laten zien wat oor vliegtuigen rond vliegen en het aantal toestellen en ook waar vliegtuigen zich op dat moment bevinden, hoeveel er onderweg zijn, en welke routes het meest worden gevlogen. De focus ligt dus niet alleen op cijfers, maar vooral op het inzichtelijk maken van wereldwijde luchtbewegingen.

Tools:
- HTML, CSS, JavaScript
- Svelte voor component-based structuur
- D3.js voor datavisualisatie (zoals kaarten, vluchtroutes, animaties)
- AviationStack API (real-time flight data)
- potentieel nog een weather API voor extra data

Scaffold Svelte:
MY-APP/
├── .svelte-kit/
│   └── generated/
│       ├── ambient.d.ts
│       └── non-ambient.d.ts
├── node_modules/
├── src/
│   ├── components/
│   │   ├── Header.svelte
│   │   └── Lineplot.svelte
│   ├── lib/
│   │   ├── assets/
│   │   │   └── favicon.svg
│   │   └── index.js
│   ├── routes/
│   │   ├── +layout.svelte
│   │   ├── +page.svelte
│   │   └── app.html
│   └── app.html (appears twice?)
├── static/
│   └── robots.txt
├── .gitignore
├── .npmrc
├── package-lock.json
├── package.json
├── README.md
├── svelte.config.js
├── tsconfig.json
└── vite.config.js

Doel:
Een dynamische webapplicatie die visueel laat zien hoe de lucht zich constant vult en leegloopt — een soort ‘ademhaling van de wereld’ via vliegtuigen. Daarnaast wil ik onderzoeken wat we kunnen leren van deze data: waar zijn de drukste luchtcorridors, welke luchthavens zijn het actiefst, en hoe ziet dat eruit in real time?

Onderzoeksvragen:
- Welke regio’s hebben op een bepaald moment de meeste vluchten in de lucht?
- Kun je patronen herkennen in drukte per tijdstip of dag?
- Hoeveel vliegtuigen zijn er gemiddeld tegelijk onderweg?
- Welke luchthavens hebben de meeste vertrekkende en aankomende vluchten?
- Zijn er verschillen tussen continenten in vluchtactiviteit?
- Hoe snel verandert de luchtactiviteit in een bepaald gebied?
- Welke soorten vliegtuigen komen het meeste voor
- Welke vliegvelden land de Airbus A300-600ST Beluga het meest

Stappenplan:
1. **Oriëntatie en API-verkenning**
   - Verdiepen in de documentatie van de AviationStack API
   - Testen van endpoints met fetch() in JavaScript
   - Kijken welke data beschikbaar is (bijv. locatie, altitude, snelheid, richting)
   - Eenvoudige console output genereren met actuele vluchtdata

2. **Datavisualisatie opzetten**
   - Basiskaart maken met D3 (wereldkaart als SVG)
   - Vliegtuig-iconen plotten op basis van latitude/longitude
   - Animaties toevoegen voor beweging (richting, snelheid)

3. **Interactie toevoegen**
   - Hover-info over een vliegtuig (luchtvaartmaatschappij, vluchtcode, bestemming)
   - Filters maken: bijv. filter op continent of maatschappij
   - Live updates laten refreshen om de illusie van ‘real-time’ te versterken

4. **Ontwerp en stijl**
   - Rustig, informatief ontwerp in Svelte
   - Gebruik van zachte kleuren en subtiele animaties
   - Eventueel dark mode met dynamische kleur op basis van tijdstip

5. **Reflectie en analyse**
   - Kijken wat de visualisatie laat zien: drukte, trends, patronen
   - Conclusies trekken over wereldwijde luchtbeweging
   - Documenteren wat werkte en wat verbeterd kan worden

Extra ideeën:
- Een "heatmap" van luchtdrukte over tijd
- Realtime vluchtroutes die over de kaart bewegen
- Vergelijking tussen continenten (Europa vs. Azië)
- Animatie van “één dag in de lucht”

Samenvatting:
Dit project combineert design, data en technologie op een visuele manier. Met D3 en Svelte wil ik data tot leven brengen — niet in cijfers, maar in beweging. Vliegtuigen vormen hier een symbool voor onze verbonden wereld.


