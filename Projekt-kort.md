
|**Start datumen**|2026-12-17| 

|**Prestation datumen**|2026-12-22|

|**Slut datumen**|2026-12-27|


---
# Projekt kort

## Mål

Britt-Mari vill ha en sida där man kan lätt registerna kunder, lättare att boka utan att tider krockar, kunna har koll på behandling och deras tid och priser. Ett sätt att man kan betala med kort eller swish och att man kan se vilka som inte har betalat. Man ska också kunna se dagens bokningar med kund, frisör, behandling och om betalningen är klar

---

## Syfte

Syften är att effektivisera arbetet med att göra det lättare att registrera kunder så att man kan ha mer koll om de betalade eller inte, har det lättare att sätta upp tider och lättare se bokade tider. Man ska göra det lättare för arbetarna med att ha koll på allt.
   
---

## Målgrupper 

**Britt-Mari:** Vill har en ögonblick behandlingar, tider, priser, betalning och bokning för dagen 

**Personal:** Behöver se bokning, registerna kunder, se bokade tider så de inte krockar  och se vilka som har betalat.

**Kunder:** Boka behandlingen  och betalning kommer vara lättare med att det händer via lösningen eller i samband med besökte 

---
## MVP

MVP 1:
User story: Som ägaren eller frisör, vill jag kunna boka in en kund på en ledig tid hos en vald frisör, utan att en frisör blir dubbelbokad. Acceptance criteria: * Jag kan inte spara en bokning om vald frisör är redan bokad den tiden * ett felmeddelande visas vid försök till dubbelbokning * om bokning går igenom, ser jag den i bokningslistan (med kund, frisör och tid). * jag ser att tiden är upptagen för den frisören
Tasks: * formulär med val av kund, frisör och tid * kontroll av lediga tider * visar ett felmeddelande vid försök till dubbelbokning * uppdaterad bokningslista

MVP 2:
User story: Som ägare vill jag hålla reda på behandlingar, som klippning, färgning, slingor, permanent och skäggtrimning, med olika pris och tid.

MVP 3: 
User story: Som ägare vill jag registrera kunder (namn, telefon, e-post) och hitta dem igen

MVP 4:
User story: Som ägare eller frisör vill jag registrera betalning med kort eller swish och se vem som inte har betalat.

MVP 5:
User story: Som ägare vill jag se dagens bokningar med kund, frisör, behandling och om betalningen är klar.

MVP 6:
User story: Som ägare vill jag på sikt att kunder ska boka in själva.

---

## Metod

Vi använder HTML, CSS och JS för att alla i gruppen kan använda dem. Det gör så att ingen hamnar utanför när det gäller hur koden ser ut och hur den fungerar. Vi kommer att använda Copilot AI som stöd eftersom den finns i GitHub och då kan se hela koden direkt, vilket gör det bättre när vi behöver hjälp med koden. Vi använder Kanban i stället för Scrum eftersom Britt-Maries krav är otydliga och kan ändras efterhand. Scrum-möten tar mycket tid som vi kan lägga på projektet, när vi egentligen mest behöver små teammöten och korta diskussioner. Tiden för projektet är begränsat.

---

## Roller

**Utvecklare:** Alla

**Product Owner:** Erik J

**Flödesansvarig:** Eric S

---

## Definition of Done

* Det går att registerna en ny kund och koppla kunden till bokning  

* Det går att boka tider och systemet förhindrar eller varar om det är redan bokat på den tiden

* Behandling med tid och pris finns uppsatta när man boka sin tid

* Det 'går' att betala med kort eller swish och visar för arbeta vilka som har eller inte har betalat 

* Grundläggande felhantering och testning är utförd utan blockeringar

* mergad via pull request, pipelinen är grön och acceptansen criteria är uppfyllda 

---

## Avgränsning
Vi kommer inte använda databas, göra riktiga betalningar, inga riktiga SMS eller mail och vi kommer inte låta AI göra allt utan att vi förstå vad den gör. 

---

## Arbetes planering
* Kanban 
* Skydda Main med **Require approvals** från någon annan 
* Kanban pull: Vi drar nya kort uppifrån toppen av Backlog -> Att göra -> Pågår först när det finns ledig plats.
* WIP-limit: Max 2 kort får ligga i Pågår samtidigt (och max 1 kort per person) för att minska flaskhalsar och se till att uppgifter blir helt klara.
* Mobb- och granskningsregel: Koden skrivs i mobb/gemensamt och flyttas till Test/Granskning när en Pull Request öppnas.