
# ✈️ Techtrack 2025 - Tân Pham - Flight Tracker

## 💡 Project Samenvatting

Dit is een interactieve webapplicatie ontwikkeld voor de minor Information Design. Het doel is om **real-time vluchtdata** te visualiseren met behulp van de AviationStack API.ik focus op het inzichtelijk maken van wereldwijde luchtbewegingen, drukke luchtcorridors via vliegtuigen.

Gebruikte technologieën zijn **Svelte** voor de structuur en **D3.js** voor de dynamische datavisualisatie.

---

**Voortgang Tracking:**
Bekijk de **[GitHub Projects Tab](https://github.com/TanPham0000/FlightTracker)** voor de actuele planning, taken en status.
# 01 Inleiding: Project Vliegtuigen

## 🎯 Doelstelling

Het hoofddoel is het ontwikkelen van een **dynamische webapplicatie** die visueel laat zien hoe de lucht zich constant vult en leegloopt
De focus ligt op het visualiseren van real-time vluchtdata om patronen, drukke corridors en actieve luchthavens inzichtelijk te maken.

## 🛠 Gebruikte Technologieën

| Component | Tool / API | Doel |
| :--- | :--- | :--- |
| **Framework** | Svelte |Voor een component-based en lichtgewicht structuur |
| **Datavisualisatie** | D3.js | Voor het maken van kaarten, vluchtroutes, en animaties |
| **Real-time Data** | AviationStack API | Airlabs API | Levert actuele vluchtinfo matie (locatie, snelheid, etc.) |
| **Styling & Structuur** | HTML, CSS, JavaScript | Basisbouwstenen van de webapp|

## 🔍 Onderzoeksvragen (Leidend voor de Data-Analyse)

De visualisatie zal antwoord moeten geven op de volgende vragen:

* Welke regio’s hebben op een bepaald moment de meeste vluchten in de lucht? 
* Zijn er patronen te herkennen in drukte per tijdstip of dag? 
* Welke luchthavens hebben de meeste vertrekkende en aankomende vluchten? 
* Hoe snel verandert de luchtactiviteit in een bepaald gebied (real-time)?
* Welke soorten vliegtuigen komen het meeste voor? 


## 02 Onderzoek
### API zoektocht
Eerste gedachtes en bekeken API's
Noorderlicht:
API: https://openweathermap.org/api 
Een van mijn eerste ideeën was om iets te doen met het noorderlicht: een kaart die laat zien waar en wanneer je het kunt zien, gekoppeld aan weer- en lichtomstandigheden.
De documentatie van OpenWeatherMap is superduidelijk, en je kunt makkelijk data binnenhalen over bewolking, windrichting, temperatuur en zonactiviteit. 
Het leek me tof om een visuele kaart te maken waar je realtime ziet of het "noorderlicht-potentieel" hoog is. Uiteindelijk heb ik dit concept even geparkeerd, omdat ik meer richting nieuws en wereldwijde data wilde.

### NS 
API: https://apiportal.ns.nl/ 
Een ander idee was om te kijken naar reistijd, vertragingen of het gebruik van OV-fietsen tussen Amsterdam en Haarlem.
De NS heeft echt fantastische documentatie, overzichtelijk, goed beschreven en makkelijk te gebruiken. Hiermee zou ik bijvoorbeeld kunnen visualiseren hoeveel vertragingen er op een specifieke route zijn, of hoe vaak een trein uitvalt per dag.

### Wereld nieuws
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

### Post gedrag op Reddit
API: https://www.reddit.com/dev/api 
Een iets andere invalshoek was om te kijken naar postgedrag op Reddit.
Bijvoorbeeld: over welke landen of onderwerpen wordt het meest gepost, of welke thema’s wereldwijd trending zijn. De Reddit API is gratis en redelijk uitgebreid, dus het zou leuk zijn om te combineren met sentimentanalyse of geografische data.

## Uiteindelijke keuze
Aviation Stack:https://aviationstack.com/
de API heeft veel voordelen waaronder het gratis gebruik en kwaliteit van de data die je terug krijgt met goeie documentatie is het erg makkelijk te volgen. Enige grote limitatie is dat je maar 100 calls kan maken in een maand, dat is afschuwlijk weinig en daardoor moet ik mijn plan een stukje aanpassen.
