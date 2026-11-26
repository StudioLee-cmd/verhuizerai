---
title: "Schema markup verhuisbedrijf: werkgebied en openingstijden"
slug: schema-markup-verhuisbedrijf-werkgebied-openingstijden
date: "2026-11-26"
excerpt: "Schema markup voor je verhuisbedrijf: zo leg je werkgebied en openingstijden vast in de code van je site, met het type MovingCompany en een test in 6 stappen."
image: "/images/blog/schema-markup-verhuisbedrijf-werkgebied-openingstijden.jpg"
authorSlug: "tim-van-der-lee"
tags: ["Lokale SEO", "Website"]
cluster: "vindbaarheid"
---

Een klant zoekt op maandagavond "verhuizer Zwolle" en ziet 6 bedrijven onder elkaar. Bij het ene staat dat het nu gesloten is en morgen om 8.00 uur opengaat, bij het andere niets. Bij het ene is duidelijk dat het in de hele regio werkt, bij het andere moet de klant raden of zijn dorp erbij hoort. Een deel van die informatie haalt Google uit je Bedrijfsprofiel, maar een deel haalt het van je eigen website. Daar komt schema markup om de hoek kijken.

Schema markup is een stukje gestructureerde tekst in de code van je site dat zoekmachines in hun eigen taal vertelt wie je bent, waar je zit, wanneer je bereikbaar bent en in welk gebied je werkt. De bezoeker ziet het niet, maar zoekmachines zoals Google en Bing lezen het wel. Voor een verhuisbedrijf zijn 2 onderdelen het belangrijkst: je werkgebied en je openingstijden. Precies de 2 dingen waar een klant over twijfelt voordat hij belt.

Dit artikel is voor jou als eigenaar van een verhuisbedrijf die zijn website technisch op orde wil hebben voor lokale zoekopdrachten. Het gaat alleen over schema markup op je eigen site: welk type je kiest, welke eigenschappen je invult, hoe je werkgebied en openingstijden vastlegt en hoe je test of het klopt. Het Google Bedrijfsprofiel zelf laten we hier buiten beschouwing; schema markup is het stuk dat je website daaraan toevoegt, als onderdeel van je [seo voor verhuisbedrijven](/seo).

**In het kort:**

- Schema markup vertelt zoekmachines in een vaste taal wat je bedrijf is, waar je werkt en wanneer je bereikbaar bent.
- Voor een verhuisbedrijf bestaat een eigen type: MovingCompany, een onderdeel van LocalBusiness.
- Google noemt 2 eigenschappen verplicht: naam en adres. Openingstijden zijn aanbevolen en voor jou de belangrijkste extra.
- Je werkgebied leg je vast met areaServed: een lijst van steden of een regio.
- Na het plaatsen test je de code in 2 stappen: de Rich Results Test en daarna Search Console.

## Wat schema markup wel en niet doet

Eerst de verwachtingen goed zetten, want hier wordt veel te veel beloofd. Schema markup is geen knop waarmee je hoger komt in Google. Het is een vertaling: je zet informatie die al op je site staat in een vorm die een machine zonder twijfel kan lezen. Google schrijft er zelf bij dat de uiteindelijke weergave in de zoekresultaten kan afwijken van wat je opgeeft.

Wat het wel doet, in 3 punten:

1. **Het haalt twijfel weg.** Staat je adres in de footer als losse tekst, dan moet Google raden of dat je vestiging is of een postadres. Met schema markup staat het er letterlijk bij.
2. **Het maakt je gegevens consistent.** Naam, adres en telefoonnummer op je site en in je Bedrijfsprofiel moeten overeenkomen. Schema markup legt de versie op je site vast op één plek.
3. **Het kan AI-zoekmachines helpen.** Een assistent die antwoord geeft op "welke verhuizer in Deventer is zaterdag open?" heeft baat bij gegevens die ondubbelzinnig op je site staan. Gestructureerde gegevens zijn dat.

Wat het niet doet: slechte reviews compenseren, een trage site snel maken of een ontbrekende pagina per werkgebied vervangen. Het is een fundament, geen gebouw.

Stel dat 2 verhuizers in dezelfde stad allebei 4,6 sterren hebben en 1 van de 2 een website met schema markup heeft. Dan wint die verhuizer niet automatisch, maar zijn openingstijden, werkgebied en telefoonnummer staan wel op 1 plek die geen enkele machine verkeerd kan lezen. Denk aan het verschil tussen een offerte met losse notities en een offerte met 3 vaste kopjes: allebei bruikbaar, maar 1 ervan is in 10 seconden te lezen.

## Het juiste type: MovingCompany

Schema.org, de gezamenlijke woordenlijst van de grote zoekmachines, heeft een apart type voor verhuisbedrijven: MovingCompany. Het hangt in een vaste boom: Thing, dan Organization, dan LocalBusiness, dan HomeAndConstructionBusiness en tot slot MovingCompany. Dat betekent dat alles wat voor een lokaal bedrijf geldt, ook voor jou geldt, plus het signaal dat je specifiek een verhuizer bent.

Veel websitebouwers zetten standaard "Organization" of "LocalBusiness" in de code. Dat is niet fout, maar het is vager dan nodig. Kies het meest specifieke type dat klopt. Doe je naast verhuizingen ook opslag, dan blijft MovingCompany het hoofdtype; opslag noem je in je diensten op de site zelf.

Een tweede keuze: één blok voor het hele bedrijf of één per vestiging. Heb je 1 vestiging, dan plaats je één blok op je homepage en eventueel dezelfde op je contactpagina. Heb je 2 of 3 vestigingen met elk een eigen adres en telefoonnummer, dan krijgt elke vestigingspagina een eigen blok met de gegevens van die vestiging.

## De eigenschappen die je invult

Google noemt voor lokale bedrijven 2 verplichte eigenschappen: name en address. De rest is aanbevolen. Voor een verhuisbedrijf is dit de lijst die ertoe doet, in volgorde van belang:

- **name:** je bedrijfsnaam, precies zoals in je Bedrijfsprofiel en bij de KvK.
- **address:** straat, postcode, plaats en land. Hetzelfde adres als in je Bedrijfsprofiel.
- **telephone:** het nummer waarop klanten je echt bereiken, met landcode.
- **url:** het adres van je homepage.
- **openingHoursSpecification:** je openingstijden per dag. Hierover verderop meer.
- **areaServed:** je werkgebied. Ook hierover verderop meer.
- **image:** een foto van je bus of je pand, geen logo alleen.
- **priceRange:** een indicatie in euroteken-vorm, bijvoorbeeld €€.
- **geo:** de coördinaten van je vestiging, handig bij een adres dat Google slecht plaatst.

Vul niet meer in dan je kunt onderbouwen. Een eigenschap met verkeerde gegevens is erger dan een lege, omdat Google dan 2 versies van de waarheid ziet.

Een paar praktische details die vaak misgaan. Schrijf je telefoonnummer met landcode en zonder de eerste 0, bijvoorbeeld +31 55 123 4567 voor een nummer in Apeldoorn. Gebruik bij image een scherpe foto van je bus of pand. En zet bij geo 2 getallen met minstens 5 cijfers achter de komma, want dat vraagt Google; die vind je door in Google Maps met de rechtermuisknop op je pand te klikken.

## Werkgebied vastleggen met areaServed

Een verhuizer werkt zelden alleen in zijn eigen postcode. Je rijdt naar de buurgemeenten, misschien de hele provincie. Dat werkgebied leg je vast met de eigenschap areaServed. Volgens Schema.org vervangt die de oudere eigenschap serviceArea, dus gebruik je areaServed.

### Steden als lijst

De meest heldere vorm is een lijst van plaatsen. Neem de plaatsen waar je echt regelmatig werkt, niet elke plaats binnen 100 kilometer. Een richtlijn: de 8 tot 15 plaatsen waar de meeste van je klussen van de afgelopen 12 maanden begonnen of eindigden. Kijk daarvoor in je planning of je administratie.

### Een regio of provincie

Werk je echt overal in een provincie, dan kun je de provincie als gebied opgeven. Dat is korter, maar ook vager. Een combinatie werkt goed: de provincie plus de 5 tot 8 grootste plaatsen waar je het vaakst komt.

### Voorbeeld van een werkgebied

Neem een fictief verhuisbedrijf in Apeldoorn dat vooral in Gelderland werkt. Het werkgebied in de code wordt dan bijvoorbeeld: Apeldoorn, Deventer, Zutphen, Epe, Voorst en de provincie Gelderland. Zes regels, allemaal plaatsen waar het bedrijf aantoonbaar komt. Zelfde regel als bij stadspagina's: noem alleen wat je waarmaakt. Hoe je per stad een eigen pagina laat ranken, staat in [ons stuk over stadspagina's voor verhuizers](/blog/verhuisbedrijf-per-stad-stadspaginas-ranken).

Eerlijk is eerlijk: areaServed staat niet in de lijst van eigenschappen die Google voor lokale bedrijven noemt. Het is een eigenschap van Schema.org die zoekmachines en AI-assistenten helpt je werkgebied te begrijpen, geen belofte van een vermelding. Vul hem in omdat het klopt en weinig moeite kost, niet omdat er een direct zichtbaar effect tegenover staat.

## Openingstijden en bereikbaarheid

![Openingstijden en bereikbaarheid](/images/blog/schema-markup-verhuisbedrijf-werkgebied-openingstijden-2.jpg)

Openingstijden zijn voor een verhuizer lastiger dan voor een winkel. Je kantoor is misschien van 8.00 tot 17.00 uur bereikbaar, maar je verhuist ook op zaterdag en je bus rijdt om 6.30 uur weg. Wat zet je erin?

### Kantoortijden, niet verhuistijden

Openingstijden in schema markup betekenen: wanneer kan een klant contact met je krijgen. Zet dus de tijden waarop je de telefoon opneemt of iemand terugbelt, niet de tijden waarop je bus rijdt. Een klant die om 17.30 uur belt en geen gehoor krijgt terwijl Google zei dat je open was, belt de volgende verhuizer.

Stel dat je kantoor van maandag tot en met vrijdag van 8.00 tot 17.30 uur bezet is, je op zaterdag van 9.00 tot 13.00 uur opneemt en zondag dicht bent. Dan heb je 3 regels nodig: 1 voor de 5 werkdagen, 1 voor zaterdag en 1 voor zondag. Voor de gesloten zondag zet je opens en closes allebei op 00:00, zoals Google het voorschrijft.

### Per dag invullen

Google laat zien hoe je per dag of per groep dagen een openings- en sluitingstijd opgeeft. Een gangbare opzet voor een verhuizer met 5 werkdagen en een korte zaterdag:

```
"openingHoursSpecification": [
 {"@type": "OpeningHoursSpecification",
  "dayOfWeek": ["Monday","Tuesday",
   "Wednesday","Thursday","Friday"],
  "opens": "08:00", "closes": "17:30"},
 {"@type": "OpeningHoursSpecification",
  "dayOfWeek": "Saturday",
  "opens": "09:00", "closes": "13:00"}
]
```

Is je bedrijf een hele dag dicht, dan zet je volgens Google zowel de openings- als de sluitingstijd op 00:00. Ben je een hele dag bereikbaar, dan opent het om 00:00 en sluit het om 23:59.

### Seizoenstijden

In juni, juli en augustus ligt de vraag hoger en werken veel verhuizers langer. Met de eigenschappen validFrom en validThrough geef je tijden op die alleen in een bepaalde periode gelden. Bijvoorbeeld: van 1 juni tot 31 augustus ook bereikbaar tot 20.00 uur. Vergeet niet dezelfde tijden in je Bedrijfsprofiel aan te passen, anders spreken je 2 bronnen elkaar tegen.

### Buiten de openingstijden

Hier zit een praktisch punt. Als je openingstijden eerlijk zijn, staat je bedrijf 's avonds als gesloten in Google. Juist dan zoeken veel mensen een verhuizer. Wil je die bellers toch helpen, dan kan een [ai telefonist voor verhuisbedrijven](/voice-ai) buiten kantoortijd opnemen, de vraag noteren en een terugbelafspraak maken. Je openingstijden in de code blijven dan kloppen, en je mist het gesprek toch niet.

## Zo zet je het op je site en test je het

Het plaatsen van schema markup kost een ervaren websitebouwer 30 tot 60 minuten. Doe je het zelf, reken dan op een middag inclusief testen. De volgorde in 6 stappen:

1. **Verzamel je gegevens** uit je Bedrijfsprofiel: naam, adres, telefoon, openingstijden. Die zijn leidend.
2. **Schrijf het blok in JSON-LD**, het formaat dat Google aanraadt. Het komt in een blok van het type application/ld+json in de head van je pagina.
3. **Plaats het op je homepage** en, als je die hebt, op je contactpagina. Eén blok per vestiging.
4. **Test met de Rich Results Test** van Google. Die laat zien of de code leesbaar is en welke fouten of waarschuwingen er zijn.
5. **Controleer in Search Console** na 1 tot 2 weken of Google de gegevens heeft opgepikt.
6. **Zet een herinnering** om het blok elk half jaar en bij elke wijziging van tijden of adres na te lopen.

Denk bij stap 4 aan een controle van 5 minuten: plak de url van je homepage in de test, wacht 20 tot 30 seconden en kijk of er 1 lokaal bedrijf wordt gevonden met 0 fouten. Waarschuwingen over ontbrekende aanbevolen velden zijn geen ramp; fouten wel.

Werk je met een site waar je niet bij de code kunt, of moet je voor elke wijziging je bouwer bellen, dan is dat een signaal. Een [gratis website voor verhuisbedrijven](/gratis-website) is een SEO-geoptimaliseerd ontwerp op maat, zodat je niet zelf in de code hoeft te werken.

## Vijf fouten die vaak voorkomen

1. **Een ander adres dan in het Bedrijfsprofiel.** Bijvoorbeeld "Industrieweg 4" op de site en "Industrieweg 4a" in Google. Voor een mens hetzelfde, voor een machine 2 adressen. Lees ook [hoe consistente bedrijfsgegevens je lokaal helpen](/blog/verhuizer-lokaal-gevonden-seo-basics).
2. **Openingstijden die niet kloppen.** Op de site staat 8.00 tot 18.00 uur, maar na 17.00 uur neemt niemand op.
3. **Reviews in de code die je zelf verzamelt.** Google raadt de eigenschap aggregateRating alleen aan voor sites die reviews over andere bedrijven verzamelen. Je eigen sterren horen in je Bedrijfsprofiel, waar je ze met [review management voor verhuisbedrijven](/reviews) laat groeien.
4. **Een werkgebied van 40 plaatsen.** Meer plaatsen is niet beter. Het maakt je werkgebied ongeloofwaardig.
5. **Eenmalig plaatsen en vergeten.** Na een verhuizing van je kantoor of een nieuw telefoonnummer klopt het blok niet meer, en niemand ziet het.

## Veelgestelde vragen

### Moet ik mijn huisadres in de code zetten als ik vanuit huis werk?

Google noemt het adres verplicht voor de weergave van een lokaal bedrijf. Gebruik het adres dat ook in je Bedrijfsprofiel en bij de KvK staat. Wil je dat adres liever niet publiek tonen, overleg dan met je websitebouwer welke gegevens je wel opneemt; laat in elk geval geen ander adres staan dan in je profiel.

### Komen mijn openingstijden dan zeker in Google?

Nee. Google bepaalt zelf wat het toont. Schema markup maakt de gegevens zeker leesbaar, maar de weergave kan afwijken.

### Hoe vaak moet ik het blok controleren?

Elk half jaar, en direct na elke wijziging van adres, telefoonnummer of openingstijden. Zet het in je agenda naast je seizoensplanning.

### Heb ik schema markup nodig als ik al een Bedrijfsprofiel heb?

Het zijn 2 bronnen die elkaar versterken. Het profiel is wat Google over je bijhoudt; schema markup is wat je eigen site zegt. Kloppen ze allebei en zijn ze gelijk, dan heeft een zoekmachine geen reden tot twijfel.

## Conclusie: 30 regels code, minder twijfel

Schema markup is een klein stuk werk met een duidelijk doel: zoekmachines exact vertellen wie je bent, in welk gebied je verhuist en wanneer klanten je bereiken. Kies het type MovingCompany, vul naam en adres in zoals in je Bedrijfsprofiel, voeg je echte openingstijden en een eerlijk werkgebied van 8 tot 15 plaatsen toe, test het met de Rich Results Test en loop het elk half jaar na.

Wil je een SEO-geoptimaliseerde site, zonder dat je zelf in de code hoeft? Bekijk wat een [professionele website voor verhuisbedrijven](/gratis-website) je oplevert.

<div class="lees-ook" style="background-color: rgba(37, 99, 235, 0.10); border-radius: 12px; padding: 16px 20px; margin: 32px 0;"><strong>Lees ook:</strong> <a href="/blog/verhuisbedrijf-vindbaar-chatgpt-ai-search">Verhuisbedrijf vindbaar in ChatGPT en AI search</a> →</div>
