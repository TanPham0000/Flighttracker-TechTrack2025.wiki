# Bouwen

Sinds het begin van dit project heb ik ontzettend veel problemen gehad met het vinden van een API die:
Eisen aan de API:
- Gratis toegang
- Betrouwbare en actuele data
- Makkelijk gebruik
- Duidelijke documentatie
- Veel informatie per object
- Live is (optioneel)

Begonnen met Aviationstack. Die was goed, met data van hoge kwaliteit, alleen had je maar 100 API‑calls per maand. Daarna ben ik overgestapt naar Airlabs, ook hoge kwaliteit. Alleen had ik zelf een functie gemaakt die elke 5 seconden de API aanriep. Niet heel slim, want er zit een limiet van 2000 calls per maand op, en ik ging er ruim overheen met 6000 calls op één dag. Voor de herkansing was Airlabs daardoor geen optie meer, omdat de subscription niet langer geldig was.

Ik heb ook een poging gewaagd met https://airplanes.live/api-guide/. . Deze API werkte een beetje vreemd en ik snap nog steeds niet helemaal wat er precies wordt teruggestuurd. Ik had deze gevonden via https://objectiveunclear.com/airloom.html..

Uiteindelijk ben ik gaan zoeken naar een API zonder limiet en kwam ik uit bij https://api.adsb.lol/docs. . Deze kon ik gebruiken, met een fijn JSON‑bestand dat duidelijk te lezen is.

<img width="1454" height="894" alt="{FC6A6551-063A-47DB-8B71-75446B1CE947}" src="https://github.com/user-attachments/assets/46eb330e-71ec-4582-b685-b8933c972ff9" />
