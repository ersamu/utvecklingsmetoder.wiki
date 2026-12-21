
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
User story: Som ägaren eller frisör, vill jag kunna boka in en kund på en ledig tid hos en vald frisör, utan att en frisör blir dubbelbokad. 

* Acceptance criteria
  * Man kan inte spara en bokning om vald frisör redan är bokad den tiden
  * Ett tydligt felmeddelande visas vid försök till dubbelbokning.
  * Om bokningen går igenom syns den i bokningslistan (med kund, frisör, behandling och tid).
  * Tiden markeras som upptagen för den frisören.

* Tasks
  * Skapa formulär med val av kund, frisör, behandling och tid.
  * Lägg in kontroll av lediga tider (inkl. att behandlingens längd inte krockar med nästa bokning).
  * Visa felmeddelande vid dubbelbokning.
  * Uppdatera bokningslistan direkt efter sparad bokning.

MVP 2:
User story: Som ägare vill jag hålla reda på behandlingar, som klippning, färgning, slingor, permanent och skäggtrimning, med olika pris och tid.

* Acceptance criteria
  * Det går att lägga till, ändra och ta bort en behandling
  * Varje behandling har namn, pris och tidsåtgång (t.ex. 30 eller 60 min)..
  * Behandlingarna går att välja direkt i bokningsformuläret.

* Tasks
  * Skapa lista/vy för behandlingar.
  * Skapa formulär för att lägga till/redigera behandling.
  * Koppla behandlingarnas tidslängd till bokningen i MVP 1.


MVP 3: 
User story: Som ägare vill jag registrera kunder (namn, telefon, e-post) och hitta dem igen

* Acceptance criteria
  * Det går att spara en ny kund med namn, telefon och e-post.
  * Det går att söka efter en kund (på namn eller telefonnummer).
  * Registrerade kunder går att välja när man gör en bokning.

* Tasks
  * Skapa formulär för att registrera kund.
  * Skapa sökbar kundlista.
  * Koppla kundlistan till bokningsformuläret.


MVP 4:
User story: Som ägare eller frisör vill jag registrera betalning med kort eller swish och se vem som inte har betalat.'

* Acceptance criteria
  * En bokning kan markeras som betald med vald betalmetod (Kort eller Swish).
  * Det syns tydligt vilka bokningar som är betalda och vilka som är obetalda.
  * Det går att filtrera eller lista alla obetalda bokningar.

* Tasks
  * Lägg till betalningsstatus och betalmetod på varje bokning.
  * Skapa knapp/modal för att registrera betalning.
  * Lägg till filter för "Obetalda".

MVP 5:
User story: Som ägare vill jag se dagens bokningar med kund, frisör, behandling och om betalningen är klar.


* Acceptance criteria
  * Dagens datum visas som standard i en egen översiktsvy.
  * Varje rad visar tid, kund, frisör, behandling, pris och betalningsstatus.
  * Listan är sorterad i tidsordning (tidigast först).

* Tasks
  * Skapa en vy för "Dagens bokningar".
  * Filtrera bokningar på dagens datum.
  * Sortera listan efter starttid och visa status.

MVP 6:
User story: Som ägare vill jag på sikt att kunder ska boka in själva.

* Acceptance criteria
  * Kunden kan välja behandling, frisör och ledig tid utan att behöva ringa.
  * Kunden anger namn, telefon och e-post och får en bekräftelse.

* Tasks  
  * Skapa en publik bokningssida skild från admin-vyn.
  * Lägg in automatisk bekräftelse (t.ex. e-post eller SMS).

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