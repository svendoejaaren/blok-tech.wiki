De bedoeling van blok tech is om een feature van een matching applicatie te maken. Eerst moet ik bedenken wat ik wil gaan maken. Ik kwam al snel op het idee om een applicatie te maken voor gitaristen maar wat precies wist ik nog niet. Dat is waar de eerste opdracht bij help: het maken van **Job Stories**.

## Job Stories

Job Stories worden gebruikt om ideeën te bedenken, in dit geval voor een feature voor een matching applicatie. De job stories worden geschreven in de vorm van een 'Wanneer ik ..., wil ik ..., zodat ik...' verhaaltje. Hier moest ik een aantal van maken

Dit zijn de job stories die ik verzonnen heb op basis een feature voor mijn matching applicatie voor gitaristen:

1. Wanneer ik een nummer op gitaar wil leren, wil ik kunnen filteren op soort gitaar, genre en niveau, zodat ik een lijst met suggesties krijg die bij mij past waar ik een nummer uit kan kiezen.

2. Wanneer ik een lijst met suggesties krijg, wil ik kunnen aangeven of ik een nummer in die lijst wel of niet leuk vind, zodat ik een lijst overhoud van nummers die ik zou willen leren.

3. Wanneer ik een specifiek nummer op gitaar wil leren, wil ik deze kunnen zoeken en vinden, zodat ik dit nummer kan leren.

4. Wanneer ik een nummer heb opgezocht om te leren, wil ik kunnen kiezen tussen een tabs versie en een akkoorden versie, zodat ik het nummer kan leren op een manier die ik leuk vind.

Vervolgens moet ik 1 job story uitkiezen om deze verder uit te werken tot een feature. Ik heb gekozen om met de eerste job story verder te gaan omdat ik al een beetje een idee had van hoe dit eruit kan zien.

### Dus...

Mijn feature is dus een applicatie die gitaristen koppelt met nummers die zij kunnen leren. Door middel van filters kunnen de gitaristen aangeven wat zij willen leren.

## Requirements list

Vervolgens moet ik een lijst met eisen maken waaraan mijn feature moet voldoen. Hierdoor weet ik waar ik mij op moet focussen. De eisen zijn:

- Lijst met suggesties krijgen
- Filteren op soort gitaar
- Filteren op genre
- Filteren op niveau
- Filteren op manier van leren
- Nummers kunnen 'weghalen/dislikes'

Sinds ik alleen aan een feature hoef te werken, hoef ik een gekozen nummer uit de lijst met suggesties niet weer te geven. Daarom staat dit ook niet in mijn lijst met eisen.

## Onderzoek

Daarna moet ik onderzoek doen naar de doelgroep, gitaristen, en naar hoe filteren en een lijst met suggesties laten zien op schermen eruit zien.

### Doelgroep

Door onderzoek te doen naar de doelgroep ben ik erachter gekomen wat de meest voorkomende vaardigheden/kwaliteiten zijn van een gitarist. Sinds ik zelf ook gitaar speel herken ik mijzelf hier ook in. Alle artikelen zeggen vrijwel hetzelfde, zoals deze: https://orangeamps.com/articles/opinion/5-essential-traits-every-guitarist-needs/

Ik ben er alleen wel achter gekomen dat deze kwaliteiten niks te maken hebben met hoe mijn feature eruit zal zien. Dat is te lezen in het kopje **Design**.

### Design

Het ontwerp van je applicatie is belangrijk. Hoewel wij vooral bezig zijn met coderen wordt hier niet erg veel op gelet maar het moet wel duidelijk en makkelijk te gebruiken zijn.

Eerst wilde ik mijn feature voor desktop maken, maar nadat ik gekeken had naar verschillende voorbeelden online van hoe filteren daar eruit ziet kwam ik er al snel achter dat dit niks is van hoe ik mijn feature wil maken. Daarom heb ik besloten om mijn feature te maken voor een mobiel scherm.

Dit zijn de wireframes die ik heb gemaakt voor mijn feature:

Het begin scherm:<br>
![Begin scherm van filters kiezen](./images/Feature-filters.png "De soorten filters")

De opties voor een filter:<br>
![Opties van de filter 'Soort gitaar'](./images/Feature-filters-keuzes.png "Opties voor soort gitaar")

Opties aanvinken:<br>
![Opties van verschillende filters aangevinkt](./images/Feature-filters-keuzes-aangevinkt.png "Opties van verschillende filters aangevinkt")

Resultaten scherm:<br>
![Resultaten na het kiezen van filters en daarop zoeken](./images/Feature-resultaten.png "Resultaten")

Zoals te zien is het ik al kleuren gebruikt in mijn wireframes. Ik heb hiervoor gezocht naar een gitaar kleurenpalet. De kleuren die ik heb gebruikt zijn;

- #d4a853 (lichtbruin)
- 8d600a (bruin)
- #ffffff (wit)
- #362904 (zwart)
- #ae882d (groenachtig bruin)

## Back-end

Voor Back-end ga ik aan de serverkant programmeren om te zorgen dat mijn feature werkt (en om back-end programmeren te oefenen). Dit doe ik met Node.js, aangezien we aan de front-end kant vooral met Javascript aan de gang gaan. Voor de server gebruik ik Express.

Als eerst moet ik bedenken wat voor npm package ik voor mijn feature kan gebruiken. Toen ik zelf door de NPM registry zocht heb ik niks kunnen vinden maar via een klasgenoot kwam ik uit op 'match-sorter'. Hiermee kan ik door middel van een array opties filteren.

Daarna moest ik naar developer dependencies gaan zoeken om mijn eigen programmeerervaring te verbeteren. Ik heb gekozen voor 'nodemon' omdat die de server herstart elke keer als ik een verandering in mijn code heb gemaakt. Dit is ideaal omdat ik niet constant de browser hoef te verversen voor hetzelfde resultaat.

Vervolgens heb ik een 'run' script aangemaakt die nodemon start via een commando in de terminal. Dit is een makkelijke manier om de server aan te zetten.

Tot slot heb ik een .gitignore bestand aangemaakt om onderdelen in te zetten die niet op github moeten komen. Dit is om overzicht te behouden en omdat sommige onderdelen te groot zijn en dat vind github niet leuk.

## Front-end

Tot slot is er nog front-end. Hierbij ligt de focus op 2 onderdelen:

- ES6 Javascript
- Progressive enhancement

ES6 Javascript betekent de huidige versie van Javascript en de nieuwe notaties en componenten die hierin worden gebruikt. Progressive enhancement houdt in dat we een mooie ervaring moeten maken voor de gebruiker. Dit zijn voornamelijk dingen die mooi zijn voor gebruikers van de huidige versie van alle browsers, maar de feature moet ook nog steeds werkend zijn op oudere browsers.

Om uit te zoeken hoe ik progressive enhancement in mijn feature kan verwerken heb ik de volgende vragen beantwoord:

- **What will be done server-side, what will be done client-side?**
  - Server side: Het zoeken en filteren van nummers aan de hand van de keuzes van de gebruiker
  - Client side: het laten zien van het filterscherm en het laten zien van de resultaten.
- **Are you going to use web API's on the client to enhance the user experience?**
  - Individueel niet, misschien wel als groep maar dat is nu nog niet te zeggen.
- **What will happen if JavaScript is disabled? Will it degrade gracefully to HTML & CSS?**
  - Dat is wel de bedoeling maar daar kom ik pas achter zodra ik meer in dit blok aan mijn feature werk en hoeveel tijd ik heb om dit uit te werken.
