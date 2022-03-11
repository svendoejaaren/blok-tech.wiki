In week 3 leer ik meer over hoe ik beter zou kunnen coderen door middel van linters, formatters en build tools. Daarnaast komt er een begin met HTTP requests en de connectie met de database.

## Onderzoek Visual Studio Code

Deze week ben ik begonnen met onderzoeken hoe ik Visual Studio Code, de IDE die ik gebruik, 'beter, zou kunnen maken voor mijn eigen programmeerervaring.

### Themes

Om te beginnen kan ik kijken naar thema's die Visual Studio Code te bieden heeft, haar eigen en door andere mensen gemaakte thema's. Ik gebruik al een tijdje de **One Dark Pro** thema, die via 'Extensies' te installeren is.

Ik vind dit een heel fijn thema omdat het een donker thema is (dus beter voor de ogen) en omdat de verschillende kleuren die alle tags en onderdelen krijgen niet te fel zijn.

Daarnaast heb ik nog gekeken of ik Arial kan instellen als mijn standaard font voor VScode, maar ik vond de letters te dun. Toen heb ik op internet gekeken naar mogelijke andere fonts, zoals te zien is op:

- https://www.sitepoint.com/best-monospace-fonts-for-developers/
- https://hadrysmateusz.medium.com/best-free-programming-fonts-2020-f243a6b4749a
- https://draculatheme.com/blog/best-free-fonts-for-programming

Ik vond alleen dat, net als bij Arial, de fonts die hier worden aanbevolen te dun overkomen in VScode. Dat komt waarschijnlijk ook omdat ik de standaard font family, Menlo, Monaco, 'Courier New', monospace, gewend ben. Daarom heb ik besloten om dat zo te houden.

### Extensies

Voordat ik aan blok tech begon maakte ik al gebruik van VScode en heb daarbij ook een aantal extensies geïnstalleerd. Naast 'One Dark Pro' maak ik ook gebruik van een paar andere extensies, die voor mij goed werken. Ik noem er een paar op:

1. vscode-icons
1. colorize
1. Auto Close Tag
1. Auto Rename Tag

Hierdoor heb ik momenteel geen behoefte om andere extensies te testen, al heb ik hier wel naar gezocht in de extensiebibliotheek van VScode.

### De command line

Blijkbaar zijn er ook instellingen en programma's die de command line 'beter' kunnen maken. Persoonlijk heb ik daar nu geen interesse in omdat ik de command line prima te lezen vind. Misschien dat dit nog veranderd in de toekomst.

## Linting en formatting

Linters en formatters kunnen helpen bij het duidelijker maken van je code, door het netjes te maken en duidelijk aan te geven waar de fouten zitten.

### Linter

Om te beslissen welke linter het beste voor mij is heb ik online gekeken naar welke linters er allemaal zijn en wat een linter eigenlijk is. Ik ben op de volgende artikelen gekomen:

- https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
- https://standardjs.com/#why-should-i-use-javascript-standard-style
- https://marketplace.visualstudio.com/items?itemName=fnando.linter
- https://marketplace.visualstudio.com/items?itemName=travisthetechie.write-good-linter
- https://marketplace.visualstudio.com/items?itemName=hchiam.custom-vscode-linter

Voor een linter heb ik voor **ESLint** gekozen omdat daar het meest over gesproken is tijdens de les. ESLint is een programma dat Javascript code controleert en aangeeft of er fouten zijn in je code. Het doel van deze fouten is om te voorkomen dat je code niet consistent is.

### Formatting

Daarna heb ik gekeken naar een aantal formatters:

- https://www.ilovefreesoftware.com/16/programming/free-code-formatter-software-windows.html
- https://docs.flutter.dev/development/tools/formatting

Tijdens de les kwam ik er alleen achter dat ik al een tijdje gebruik maak van een formatter, namelijk **Prettier**. Deze formatter vind ik goed werken en omdat ik er al een tijdje mee werk ben ik er ook aan gewend geraakt. Daarom blijf ik gebruik maken van Prettier.

## Build Tools

Verder moet ik kijken naar build tools. Dit zijn tools die gebruikt kunnen worden om bijvoorbeeld code 'om te bouwen'. 1 van deze tools is **Scss** (ook wel sass genoemd), een manier om css code op een andere manier te schrijven. Dit wordt vervolgens weer omgezet in CSS omdat de browser geen Scss kan lezen maar CSS wel. Dit ga ik vanaf nu gebruiken voor mijn project. Dit is een goede manier om scss te leren.

## Back-end

Bij back-end heb ik een begin gemaakt met een verbinding maken tussen de client en de server. Dit moeten we doen door middel van HTTP request methods op een formulier. Een gebruiker moet data kunnen invoeren, uit een database/server kunnen halen en updaten voor dit project. Dit is een beetje nadelig voor mij omdat mijn feature momenteel geen functie heeft om de gebruiker data te kunnen laten invoeren. Hier kan ik wel iets op verzinnen.

Tot slot heb ik een account aangemaakt op MongoDB Atlas. Hierop maak ik een database aan die gebruikt wordt voor dit project. Hier komt dus de connectie met de feature om data in te kunnen voeren en uit te kunnen lezen. Dit gebeurd in samenwerking met de body-parser package, die ik geïnstalleerd heb.

## Front-end

Voor front-end ben ik deze week vooral aan de slag gegaan met het kijken en eventueel toepassen van coding principes, scope, context, hoisting en closures. Ik hoef dit alleen toe te passen als ik dat nog niet gedaan heb, wat voor zover ik nu kan zien wel al heb gedaan.
