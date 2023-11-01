# Wat is de opdracht?
In deze deeltaak onderzoek je een nieuwe tech-stack en presenteer je het onderzoek.

# Wat is het doel van de opdracht?
Je leert hoe je systematisch onderzoek doet naar een passende tech-stack voor een opdracht én hoe je deze keuze kunt onderbouwen en presenteren.

In eigen woorden: Als student ga je stapsgewijs zoals uitgelegd in de les, dieper in op een tech-stack die je zelf uitkiest. Daarnaast kun je je keuze goed onderbouwen en je bevindingen delen met de rest.

# Hoe ga ik te werk?
Voor deze leertaak zal ik een grondig onderzoek voeren voor de gekozen framework en headless cms die ik gekozen heb om te kijken hoe bruikbaar zijn op 3 verschillende vlakken:
- User eXperience
- Developer eXperience
- Content Management eXperience

# Welke framework heb ik gekozen?
Ik heb gekozen voor de framework Gatsby en Contentful als headless cms. Dit heb ik gedaan doormiddel van de aanbevolen website ([Jamstack](https://jamstack.com/generators/)) die we tijdens de les kregen. Dit heb ik in overleg gedaan met mijn oba team zodat ik niet dezelfde technieken gebruik en wij van elkaars bevindingen kunnen leren.

<img src="https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/03cb35af-62ec-468f-8848-d6db1cced7c2" width="75%">


## Waarom heb ik voor gatsby en contentful gekozen?
### Mijn eerste keuze (React)
Tijdens de start van deze sprint kon ik geen keuze maken in framework. Ik wilde eerst voor React gaan maar ik kreeg van Justus en Cyd te horen gekregen dat zij React persoonlijk geen goede framework vinden. Daarnaast vroeg ik een goede vriend van me die zelf ook developer is wat hij van react vond en uit zijn reactie was te lezen dat react niet makkelijk te leren is in een periode van 3 weken. 

<img src="https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/f7b1979a-5d65-4261-9746-c7251a389b44" width=80%>

### Mijn 2de keuze (Gatsby)
Als 2de koos ik Gatsby. De reden dat ik voor Gatsby koos is omdat ik een framework wou die geschreven was in javascript. De eerste die opkwam was next.js maar die was toen destijds al gekozen door een teamlid van oba dus koos ik voor Gatsby die als 2de stond. Daarna probeerde ik Gatsby uit samen met contentful. Ik had gatsby wel lokaal draaien maar ik kon hem niet conecten met contentful. Ik probeerde daarna de documentatie te lezen en had toen een minor breakdown en koos ervoor om alsnog een andere framework te gebruiken.

### Mijn 3de keuze (Gridsome)
Ik had hoge verwachtingen met gridsome maar helaas kon ik hem maar niet werkend krijgen bij de installatie. Ik besloot dus deze ook achter wegen te laten
![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/00462559-10cb-4f78-ad4a-17583f108ea4)

Fixes
- https://stackoverflow.com/questions/4492979/error-git-is-not-recognized-as-an-internal-or-external-command
- https://www.sharepointdiary.com/2014/03/fix-for-powershell-script-cannot-be-loaded-because-running-scripts-is-disabled-on-this-system.html


### Mijn 4de/uiteindelijke keuze (Gatsby)
Ik besloot terug te gaan naar gatsby omdat ik een bij het installeren van Gridsome een error kreeg bij de `npm install` fase. Het kwam erop neer dat ik python moest downloaden en uiteindelijk gaf hij weer een error aan dat hij python niet kon vinden. Echter lukte het me nu wel om Gatsby op te zetten met contentful. Ik heb [de documentatie](https://www.gatsbyjs.com/docs/quick-start/) gelezen en rustig door genomen om het dit keer wel werkend te krijgen. Ik heb wel de bovenstaande fixes moeten uitvoeren om de install van gatsby werkend te krijgen.

***

# Gatsby
Voor Gatsby heb ik een onderzoek gedaan om een inzicht te krijgen op waarom dit een framework is die bij mij past en waarom ik mij hierin zal verdiepen.

## Waar ga ik tegen aanlopen bij het leren/gebruiken van Gatsby?
Om met een nieuwe framework te moeten werken en deze te moeten leren zal een hoop met zich meebrengen. Zelf ben ik niet goed in het in mijn eentje uitvogelen van zulke technieken.

Het geen wat ik super uitdagend vind is dat ik voor het eerst met react zal werken. Gatsby is een framework gemaakt in de library van react. Het word dus heel wat documentatie bestuderen. Ook is react heel erg javascript oriented en dat vind ik nog steeds een lastige taal in de frontend omdat het bijna lijkt op backend.

## Voordelen van Gatsby
Gatsby is een populaire webontwikkelingsframework en statische site-generator die wordt gebruikt om snelle, efficiënte, en hoogwaardige websites en webtoepassingen te bouwen. Hier zijn een aantal voordelen van Gatsby:

1. Snelheid en Prestaties: Gatsby genereert statische HTML-bestanden die kunnen worden geleverd via een Content Delivery Network (CDN). Dit resulteert in extreem snelle laadtijden en een soepele gebruikerservaring.

2. SEO-vriendelijkheid: Gatsby is geoptimaliseerd voor zoekmachines (SEO). De statische aard van de sites, gecombineerd met de mogelijkheid om metadata en SEO-tags te beheren, helpt bij het bereiken van een betere rangschikking in zoekmachines.

3. Veiligheid: Gatsby is inherent veilig omdat het geen serverlogica bevat. Dit vermindert het risico van beveiligingsproblemen en kwetsbaarheden.

4. Makkelijk in Gebruik: Gatsby is toegankelijk voor ontwikkelaars van verschillende niveaus. Het maakt gebruik van moderne webtechnologieën zoals React en GraphQL, en het heeft een vriendelijke en actieve community.

5. Statische Site-generator: Gatsby maakt het eenvoudig om statische websites te genereren, maar het kan ook worden uitgebreid om dynamische functies toe te voegen wanneer dat nodig is.

6. Flexibiliteit en Modulariteit: Gatsby maakt gebruik van een plugin-systeem waarmee je functies en bronnen kunt toevoegen, zoals afbeeldingen, content management systemen (CMS), e-commerce, en meer. Hierdoor kun je je website aanpassen aan je behoeften.

7. Offline-ondersteuning (PWA): Gatsby genereert Progressive Web Apps (PWAs) die offline kunnen werken en een app-achtige ervaring bieden voor gebruikers.

8. Grote Gemeenschap en Ecosysteem: Gatsby heeft een actieve gemeenschap en een uitgebreid ecosysteem van plugins en starters die de ontwikkeling versnellen.

9. Automatische Code-splitting: Gatsby kan je website automatisch opsplitsen in kleine, geoptimaliseerde JavaScript-bestanden, wat de laadtijd van je site verder verbetert.

10. Uitstekende Documentatie: Gatsby wordt ondersteund door uitgebreide documentatie en tutorials, waardoor het gemakkelijk is om aan de slag te gaan en te leren.

11. Schaalbaarheid: Gatsby is geschikt voor zowel kleine blogs als grote e-commerce websites en kan goed omgaan met hoge verkeersbelasting.

12. Hostingopties: Je kunt Gatsby-sites hosten op verschillende platforms, waaronder Netlify, Vercel, GitHub Pages, AWS, en meer.

bron: chatgpt

## Developer eXperience
Ik heb een zelf onderzoek gedaan naar de voordelen als developer zijnde met het gebruik van Gatsby. Dit zijn mijn bevindingen.

1. Gatsby Cloud - dit is aangepaste cloud-infrastructuur voor het bouwen van Gatsby-sites die vier handige dingen biedt:
- Incrementele Builds - 1000 keer snellere builds.
Dit betekent dat het proces van het bouwen van je website veel sneller is.
- Real-time Voorbeelden van een CMS - je kunt wijzigingen vanuit je CMS in real-time bekijken. Hierdoor maak je geen fouten bij het publiceren van inhoudsupdates.
Dit betekent dat je wijzigingen in de inhoud meteen kunt zien terwijl je eraan werkt, zodat je zeker weet hoe je website eruit zal zien.
- Voorbeelden van Implementatie - ontwikkelaars kunnen updates bekijken in de context van de hele website voordat ze de code samenvoegen.
Dit betekent dat je kunt zien hoe je updates eruit zullen zien op je live website voordat je ze daadwerkelijk publiceert.
- Lighthouse Rapporten - je kunt automatisch gegenereerde rapporten bekijken over de prestaties van de site, de beste praktijken en de toegankelijkheid.
Dit betekent dat je inzicht krijgt in hoe goed je website presteert en waar er verbeteringen nodig zijn.

2. Moderne workflow - GatsbyJS volgt de nieuwste webstandaarden en technologieën, waaronder React, GraphQL en Webpack. Daarom zijn de beste functies van React en GraphQL beschikbaar voor GatsbyJS-ontwikkelaars.
Dit betekent dat je kunt profiteren van moderne webtechnologieën om je website te bouwen.

3. Out-of-the-box-prestaties - websites en apps gebouwd op Gatsby zijn standaard goed presterend, dus ontwikkelaars hoeven geen extra plugins of extensies te installeren.
Dit betekent dat je website snel zal laden en soepel zal werken zonder veel extra werk.

4. Makkelijk te leren - vooral voor degenen die een goede kennis hebben van JavaScript.
Dit betekent dat als je JavaScript begrijpt, je Gatsby vrij snel kunt oppakken.

5. Uitstekende documentatie - de documentatie is goed gestructureerd en gemakkelijk te gebruiken, zoals je zelf kunt zien op de officiële website van Gatsby. Dit helpt veel bij het leren van Gatsby en het benutten van zijn volledige potentieel.
Dit betekent dat je gedetailleerde instructies en informatie kunt vinden om je te helpen bij het gebruik van Gatsby.

6. Actieve community - de populariteit van Gatsby groeit, en daarmee ook de community. Als je een probleem hebt, is er een kans dat iemand het al heeft opgelost of je ermee zal helpen.
Dit betekent dat je ondersteuning kunt vinden en vragen kunt stellen aan andere Gatsby-gebruikers.

7. Toegang tot het Gatsby-ecosysteem - plugins, starters, boilerplates en React-pakketten versnellen de ontwikkeling.
Dit betekent dat je extra functionaliteit kunt toevoegen aan je website met bestaande uitbreidingen.

8. Geweldige ontwikkelaarservaring - Gatsby geeft je een ultieme webontwikkelingservaring vanwege al deze genoemde voordelen.
Dit betekent dat je efficiënt en met plezier aan je website kunt werken.

9. Meerdere gegevensbronnen - Gatsby maakt het mogelijk om een willekeurig aantal verschillende gegevensbestanden lokaal te gebruiken en gegevens uit externe bronnen te halen, zoals WordPress, Medium, enzovoort. Met andere woorden, vanuit elke bron met een beschikbare API.
Dit betekent dat je gegevens van verschillende bronnen kunt combineren en gebruiken op je website.

#### Conclusie
In het kort, Gatsby biedt een reeks voordelen waardoor het gemakkelijk is om snelle, goed presterende websites te bouwen met een uitstekende ontwikkelaarservaring.

bron: [pagepro](https://pagepro.co/blog/gatsby-pros-and-cons/#pros-of-gatsby-for-developers)

### Eigen ervaring


## User eXperience
1. Toegankelijkheid - iedereen, vooral mensen met tijdelijke of blijvende handicaps, moet in staat zijn om websites, tools en technologieën te gebruiken, en daar draait webtoegankelijkheid allemaal om. WebAIM (Web Accessibility in Mind), een non-profitorganisatie, noemde Gatsby als het meest toegankelijke webframework dat er is.

Gatsby maakt gebruik van enkele praktijken om zijn websites zo toegankelijk mogelijk te maken:

- Toegankelijke routing - dankzij toegankelijke routing is het mogelijk om met een toetsenbord door de website te navigeren. Maar Gatsby biedt meer dan dat - je kunt bijvoorbeeld aangepaste paginameldingen instellen bij een paginawisseling.

- HTML-pagina's standaard genereren - Gatsby compileert pagina's met behulp van de Node.js-omgeving, dus je hoeft je geen zorgen te maken over progressieve verbetering (wat betekent dat de kerninhoud van de pagina wordt geladen voordat iets anders).

- Linten met behulp van een plug-in - Gatsby maakt gebruik van een speciaal pakket (genaamd eslint-plugin-jsx-a11y) dat de tijd die nodig is om toegankelijkheidsfouten te vinden vermindert. Deze plug-in moedigt je onder andere aan alternatieve tekst toe te voegen aan alle afbeeldingen.

2. Paginametadata - als je volledige controle wilt hebben over de inhoud en structuur van de website, biedt Gatsby je dat. De mogelijkheid om metadata toe te voegen, zoals paginatitels, metadescripties en alternatieve teksten, helpt een website hoger te scoren in de Google-zoekresultaten. Dit komt doordat al deze elementen zoekmachines helpen de inhoud op je website te begrijpen en wanneer je site in zoekresultaten moet worden weergegeven.

Gebruik react-helmet-componenten om metadata voor je website in te stellen, en vergeet niet om een plug-in toe te voegen genaamd Gatsby React Helmet om server-side rendering (SSR) te ondersteunen.

3. Prestaties en snelheid - websites gebouwd op Gatsby zijn synoniem voor snelheid en prestaties. Ingebouwde functies zoals het renderen van statische bestanden of progressieve afbeeldingslading zijn daar verantwoordelijk voor. Maar waarom is dit zo cruciaal? Sinds de update van Google in 2018 werd de snelheid van een site een nieuwe rangschikkingsfactor. Met andere woorden, hoe sneller de website is, hoe hoger deze zal rangschikken in vergelijking met langzamere websites. Het is ook belangrijk vanuit het perspectief van de gebruikers, omdat ze willen dat websites snel laden.

4. Gestructureerde gegevens - dergelijke gegevens helpen Google-robots om de inhoud van de website te begrijpen. Google heeft deze informatie nodig om de meest relevante websites in de zoekresultaten weer te geven. Met andere woorden, als je gestructureerde gegevens op je website gebruikt, kan dit je helpen hoger te rangschikken.

Met Gatsby is het eenvoudig om dergelijke gegevens toe te voegen - je kunt react-helmet gebruiken, die is ingebed in de paginakop of paginabody.

#### Conclusie
Al deze genoemde punten maken Gatsby-websites zorgen voor een betere gebruikerservaring. En een geweldige UX gaat niet alleen over prestaties of snelheid. Het gaat over het creëren van websites die toegankelijk zijn voor iedereen, gemakkelijk te navigeren zijn en visueel aantrekkelijk zijn

bron: [pagepro](https://pagepro.co/blog/gatsby-pros-and-cons/#pros-of-gatsby-for-marketers)

### Eigen testen

***

# Contentful (headless cms)
Contentful is de headless cms waar ik voor gekozen heb. De reden van mijn keuze van contentful is dat ik vroeg aan chatgpt wat een goede headless cms is om te combineren met Gatsby. Hij beveelde er een aantal en op nummer 1 stond Contentful. De keuze was snel gemaakt want Contentful is een redelijk grote headless cms met een goede documentatie die beschikbaar is.

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/80db5cb7-a3c6-4486-9249-8397e051d9de)

## Waar ga ik tegen aanlopen bij contentful?
Van wat ik als eerst heb gezien van contentful is dat het dus heel erg op hygraph lijkt. Het lijkt mij voornamelijk een uitdaging om opnieuw een cms omgeving te moeten verkennen en eigen te maken net nadat ik hygraph een beetje onder de knie krijg. Daarnaast weet ik nog niet hoe het koppelen van contentful met gatsby werkt.

## Voordelen van Contentful
1. API-Gerichte Benadering: Contentful is ontworpen met de nadruk op eenvoudige toegang tot content voor allerlei apparaten of platformen. Hiermee kun je websites, mobiele apps en andere digitale ervaringen bouwen die content van Contentful kunnen gebruiken via hun toegankelijke systeem.

2. Content Modellering: Contentful biedt een flexibel systeem om de structuur van je content aan te passen. Dit maakt het mogelijk om contenttypes te maken met velden die aansluiten bij de behoeften van je project.

3. Taal en Regio: Het ondersteunt content in verschillende talen en voor verschillende regio's. Dit is handig als je content moet beheren voor meertalige of geografische doeleinden.

4. Realtime Samenwerking: Contentful maakt realtime samenwerking aan content mogelijk. Verschillende gebruikers kunnen gelijktijdig aan content werken, en wijzigingen worden direct opgeslagen, wat het creatieproces vereenvoudigt.

5. Versiebeheer en Concepten: Contentful biedt versiebeheer en concepten om het mogelijk te maken aan nieuwe content of updates te werken zonder de live content te beïnvloeden totdat de wijzigingen klaar zijn om te publiceren.

6. Gebruiksvriendelijk Contentbeheer: De interface voor contentbeheer is gebruiksvriendelijk, waardoor niet-technische gebruikers gemakkelijk content kunnen beheren en bijwerken zonder uitgebreide training.

7. Vriendelijk voor Ontwikkelaars: Contentful biedt uitstekende tools en bibliotheken voor ontwikkelaars, waaronder JavaScript, Python en meer. Dit maakt integratie en maatwerk eenvoudig.

8. Webhooks en Uitbreidbaarheid: Je kunt webhooks in Contentful instellen om aangepaste acties te activeren wanneer content wijzigt, wat de flexibiliteit van het systeem vergroot en integratie met andere services mogelijk maakt.

9. Staging Omgevingen: Contentful biedt de mogelijkheid om staging-omgevingen voor content in te stellen, wat waardevol is voor kwaliteitsborging en testen voordat content live gaat.

10. Schaalbaarheid: Contentful is een cloudgebaseerde dienst, wat betekent dat het eenvoudig kan worden opgeschaald om aan je behoeften te voldoen, of je nu een kleine website hebt of een grootschalige applicatie.

11. Beschikbaarheid en Beveiliging: Contentful biedt een hoog niveau van beschikbaarheid en beveiliging, inclusief contentlevering via een Content Delivery Network (CDN) en automatische gegevensback-ups.

12. Analyse: Het biedt inzicht in hoe je content presteert, waardoor je beslissingen kunt nemen op basis van gegevens.

13. Loskoppeling van Content en Presentatie: Als een echte headless CMS scheidt Contentful content van presentatie, waardoor je content kunt leveren aan meerdere front-end platforms en technologieën.

14. Gemeenschap en Ecosysteem: Contentful heeft een actieve gemeenschap en een ecosysteem van plugins en extensies, waardoor het eenvoudiger is om de mogelijkheden van het platform uit te breiden.

15. Kosteneffectief: Contentful biedt verschillende prijsplannen voor diverse behoeften en budgetten, inclusief een gratis niveau voor kleine projecten en startups.

bron: chatgpt

## Developer eXperience

### Eigen ervaring
Het koppelen van Contentful met Gatsby was vrij eenvoudig. Bij het opzetten van een Gatsby project werd er me gevraagd of ik een cms gebruik en dan kon ik kiezen welke ik gebruikte.

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/dc13d7f4-bc6a-4403-a9d0-d8f44bdf3c84)

Even later werd er gevraagd om de spaceId en accessToken. Deze waren simpel te vinden op Contentful als je een space had aangemaakt en een token hebt gecreëerd.

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/dc1620c7-d5e8-4203-bdcf-b8cc549fc2c9)

Na het configureren van Gatsby met Contentful runde ik `npm run develop` in de terminal en daarbij kreeg ik 2 linkjes.
- `http://localhost:8000/`
- `http://localhost:8000/___graphql`

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/7b6a5d51-cc00-47d2-a889-1463a8090319)

Nadat je de url met "___graphql" opent krijg je een soortgelijke api playground zoals in hygraph te zien waarbij je queries kan genereren.

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/c4d73246-c304-4dd8-a9be-583844d3e6e3)

Deze query neem je vervolgens mee in je code en zet het in een variabele

![image](https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/50db7598-5aa4-4d2f-9099-6397b56fe11c)

Ik vind dit best gemakkelijk om te gebruiken want het lijkt net als hoe we het deden bij sveltekit alleen zet je de query in het zelfde bestand en niet in een bestand die server side is.

#### Conclusie
Het is makkelijk te installeren en op te zetten. Daarnaast is het makkelijk om met data uit de cms te werken en heeft het een user friendly interface voor developers. Ik raad deze headless cms zeker aan als bedrijven nog op zoek zijn naar een nieuwe headless cms.


## Content Management eXperience

### Eigen ervaring
De content management experience was naar mijn mening niet super ingewikkeld en simpel. Het is een normale headless cms met een logische opbouw van een data model in de praktijk. Zelf heb ik eerder met hygraph en prismic gewerkt en het leek naar mijn mening het meeste op hygpraph en zelf vond ik hygraph ook simpel te gebruiken.

Alles lijkt op elkaar behalve dat ze soms andere namen gebruiken voor bepaalde items in de cms. In hygraph moest je een soort repo aanmaken en in contentful noemen ze dat een space

#### Conclusie
Ik raad het zeker aan om contentful als headless cms te gebruiken. Als je zo'n omgeving nog niet kent zal dan heeft het wel een learning curve. Anders

***

# Code/design review 20-10
## Content management eXperience
Arexan:

`Ik vond het overzichtelijk. Ik vond het eerst lastig maar nadat ik er dieper in dook begon het allemaal te klikken. Ook is er genoeg documentatie.`

Yousra:

`Het is erg overzichtelijk en je kan een ai vragen om je datamodel te ontwerpen voor je. Daarnaast is alles ook makkelijk te vinden.`

### Developer eXperience
Arexan: 

`Het heeft een learning curve. Maar daarnaast is het makkelijk om te leren`

Yousra:

``

# Presenteer je bevindingen
Op de dag van 1 November heb ik mijn techstack mogen presenteren aan de squad. Hierbij heb ik mijn bevindingen laten zien en verteld aan mijn mede studenten. Het was een spannende en leerzame ervaring.

<img src="https://github.com/Trisjan/choices-choices-justify-your-tech-stack/assets/74552944/47d63c11-6a28-4e93-8a98-3ff7fb0e3888" width="50%">

