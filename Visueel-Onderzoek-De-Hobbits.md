# Visueel Onderzoek

## Kleur
<details>
<summary>Stijlguide en Kleur</summary>

Als het gaat om coderen is HSL beter dan HEX.
HSL staat voor Hue, Saturation en Lightness.
HSL -> hsl (220, 95%, 34%)
HEX -> #03369e

### Verschillende kleuren:
Je hebt RGB en CMYK
RGB staat voor Red, Greenen Blue
CMYK staat voor Cyan, Magenta, Yellow en Key (zwart)
RGB word gebruikt voor schermen terwijl CYMK word gebruikt voor drukwerkt.

### Kleuren in CSS:
HWB -> Hue, Whiteness en Blackness
LAB -> Lightness, green to red en blue to yellow
LCH -> Lightness, Chroma en Hue
Display- p3 -> Bredere RGB display

LCH en LAB zijn ontworpen om ons toegang te geven tot het volledige spectrum van het menselijk zicht op schermen.

### Kleurenpalet:
Kleurenpaletten bestaan uit primaire, accent en neutrale kleuren.
Primaire kleuren:
Meeste websites gebruiken vaak twee kleuren als primaire kleuren. Ze worden gebruikt voor bijvoorbeeld primary actions of active nevigation elements
Deze kleuren bepalen de algemene look van een website.

### Accent kleuren:
Accent kleuren communiceren andere acties naar de gebruiker die de primaire kleuren niet doen. Ze worden bijvoorbeeld gebruikt voor highlights of verschillende semantische states.

### Neutrale kleuren:
Neutrale kleuren bestaan voornamelijk uit grijze kleuren. 
Neutrale kleuren worden het vaakst gebruikt voor teksten, achtergronden, panels en
formulierbesturingselement

### Flipping the contrast:
Inplaats van lichte teksten op een gesatureerde (donkere) achtergrond doen, het omgekeerde toepassen. Donkere kleuren als tekst en lichte kleuren als achtergrond.

### Don’t rely on colour alone:
Gebruik niet alleen kleuren op een verschil te laten zien. Contrasten kunnen hier heel handig in zijn. Dit maakt het ook meer toeganglijk voor mensen die kleurenblind zijn.

</details>

## Compositie
<details>
<summary>Compositie</summary>

### Visuele hiërarchie:
Grootte
Positie
Witruimte
Kleur/contrast
Animatie

The dominant element is seen first and sets the context for what’s seen next. het dominante element is het vocal point en heeft het meeste visuele gewricht, zou de belangrijkste informatie moeten bevatten (of er dichtbij staan) en dat gelijk naar gebruikers communiceren, omdat er een kans is dat dit het enige is wat ze van de website zien.

### Visual direction:
Gutenberg diagram
F-pattern layout
Z-pattern layout

Begin bij designen met te veel witruimte. Witruimte hoort weggehaald te worden, en niet toegevoegd te worden

Lang, complexe formulieren worden in kleinere stappen opgedeeld voor een lichtere cognitieve load

Haal onnodige styling weg

Containers kunnen als grouperingsmethode worden gebruikt

Gebruik spacing om dingen te groeperen en de interface simpel te houden

Soms is spacing genoeg om groepen te creëren, en is het beter om containers weg te halen


</details>

## Typografie
<details>
<summary>Typografie</summary>

De aanleiding voor dit onderzoek naar typografie is om te kijken welke mogelijkheden we hebben om met typografie te spelen en de FDND Etalage een eigen uitstraling te geven, zonder dat dit ten koste gaat van de toegankelijkheid of de herkenbaarheid van FDND.

FDND gebruikt **Open Sans**. Van de opdrachtgever hebben we redelijk wat vrijheid gekregen om af te wijken van de bestaande huisstijl, maar kleur en typografie blijven belangrijke uitgangspunten.

Daarom willen we onderzoeken hoe we typografie kunnen inzetten om de projecten en de verhalen erachter op een overzichtelijke en aantrekkelijke manier te presenteren.

### Typografie op het web

Volgens het artikel [*Web Design is 95% Typography*] kunnen we typografie opdelen in twee onderdelen:

- **Microtypografie:** de details van tekst, zoals letterafstand, woordafstand en de vorm van letters.
- **Macrotypografie:** de grotere opbouw, zoals tekstkolommen, witruimte en de hiërarchie tussen koppen en alinea's.

Beide vormen de basis voor een goed ontwerp. Een duidelijke typografische opbouw helpt gebruikers om zich sneller te oriënteren en door de website te navigeren. Goede leesbaarheid zorgt er daarnaast voor dat langere teksten prettig te lezen blijven.

### Leesbaarheid

Bij typografie is het belangrijk om een goede balans te vinden tussen uitstraling en leesbaarheid. Tekst is er namelijk ook om de gebruiker te informeren. De lettergrootte, regelafstand, regellengte en uitlijning spelen hierbij een belangrijke rol.

- **Lettergrootte:** 16px is een goed startpunt voor gewone leestekst.
- **Regelafstand:** een `line-height` rond 1.4 tot 1.6 kan helpen bij langere teksten.
- **Regellengte:** ongeveer 55 tot 75 tekens per regel is een veelgebruikte richtlijn.
- **Uitlijning:** langere teksten zijn meestal prettiger leesbaar als ze links uitgelijnd zijn.

Dit zijn richtlijnen waarvan je kunt afwijken als dat nodig is. Wat het beste werkt, hangt ook af van het lettertype, de inhoud en het schermformaat.

#### WCAG

Voor toegankelijkheid is WCAG een belangrijke bron met richtlijnen waar ontwerpers rekening mee kunnen houden. Voor typografie zijn vooral de volgende punten relevant:

- **Contrast:** gewone tekst moet in de meeste gevallen minimaal **4.5:1** contrast hebben met de achtergrond. Voor grote tekst geldt meestal **3:1**.
- **Tekst vergroten:** tekst moet tot **200%** vergroot kunnen worden zonder verlies van inhoud of functionaliteit.
- **Tekstafstand:** gebruikers moeten onder andere de regelafstand kunnen vergroten tot **1.5 keer de lettergrootte**, zonder dat tekst wordt afgesneden of onleesbaar wordt. WCAG schrijft die regelafstand dus **niet** voor als verplichte standaardinstelling.
- **Reflow:** tekst moet zich kunnen aanpassen aan een smalle weergave, zonder dat bezoekers voor elke regel horizontaal moeten scrollen.

Voor **FDND** is toegankelijkheid een belangrijk aandachtspunt. De projectdetailpagina's zullen ook verhalen en beschrijvingen bevatten. Deze moeten prettig leesbaar blijven, vooral op kleinere schermen.

### Visuele hiërarchie

Visuele hiërarchie bepaalt welke informatie als eerste opvalt. Dit kun je beïnvloeden met:

- Lettergrootte en `font-weight`
- Kleur en contrast
- Witruimte
- Positie van tekst

Een **modular scale** is een manier om tekstgroottes in een vaste verhouding op te bouwen, bijvoorbeeld met 1.125, 1.2 of 1.333. Zo ontstaat er samenhang tussen titels, tussenkoppen en gewone tekst.

###  Open Sans en variable fonts

Een **variable font** bevat meerdere variaties van een lettertype in één bestand. Open Sans ondersteunt onder andere:

- `wght` (300–800): de dikte van letters
- `wdth` (75–100): de breedte van letters

Hiermee kunnen we verschillende uitstralingen onderzoeken, terwijl we hetzelfde lettertype blijven gebruiken.

### Wakamai Fondue

Met [Wakamai Fondue] kun je een font bekijken en onderzoeken welke eigenschappen het heeft, zoals:

- Variabele assen en beschikbare lettergewichten
- Ondersteunde tekens en talen
- Bestandsformaat en bestandsgrootte

**Open Sans** heeft twee variabele assen,  `wght` en `wdth`.

### Animaties met variable fonts

In het artikel [Scroll-driven variable fonts] laat Carmen Ansio zien hoe letters tijdens het scrollen kunnen veranderen in gewicht of breedte.

Dit kan van interesse zijn voor het aantrekkelijk en dynamisch maken van bijvoorbeeld een grote projecttitel. Animaties zijn voor onze opdracht echter **geen vereiste**. Leesbaarheid en toegankelijkheid blijven belangrijker. Aan ons de taak om hier een balans in te vinden.

### Wat we hieruit meenemen

- **Open Sans behouden** als uitgangspunt, maar variëren met gewicht en breedte onderzoeken.
- **Duidelijke hiërarchie** aanbrengen tussen projecttitels, beschrijvingen en aanvullende informatie.
- **Leesbaarheid vooropstellen**, vooral bij langere verhalen en op mobiele schermen.
- **Modular scales vergelijken** tijdens de eerste ontwerpen in Figma.
- **Animaties als extra mogelijkheid** niet als uitgangspunt van het ontwerp maar kijken waar ze meerwaarde hebben.

**Conclusie:** typografie kan de etalage een sterkere uitstraling geven zonder direct van lettertype te wisselen. Dit kan door het combineren van leesbaarheid, visuele hiërarchie, animaties en de variaties van Open Sans. We gaan de mogelijkheden in de ontwerpfase vergelijken en testen.

</details>

## Toegankelijkheid
<details>
<summary>Toegankelijkheid</summary>
### Wat is toegankelijkheid?

Digitale toegankelijkheid betekent dat een website voor zoveel mogelijk mensen bruikbaar is, ook voor mensen met een visuele, motorische, auditieve of cognitieve beperking. Hierbij is het ontwerp erg van belang, zoals kleur, grootte, plaatsing en de hiërarchie. Daarom is het belangrijk om hier vanaf het begin naar te kijken.

#### POUR

WCAG is opgebouwd rond vier principes:

- **Perceivable:** iedereen kan de inhoud zien of horen.
- **Operable:** alles werkt ook met het toetsenbord of andere invoer.
- **Understandable:** tekst is leesbaar en de site werkt voorspelbaar.
- **Robust:** de site werkt met hulpmiddelen zoals schermlezers.

Voor ons als ontwerpers is het de taak om ook in andermans schoenen te staan. Vooral op Perceivable en Understandable moeten wij letten, omdat die over kleur, tekst en layout gaan.

### Toegankelijk ontwerpen

#### Kleur & contrast

WCAG gebruikt de volgende minimale contrastwaarden:

- **Gewone tekst:** 4.5:1
- **Grote tekst:** 3:1
- **Iconen, randen en focusstijlen:** 3:1 ten opzichte van de kleur ernaast

Deze waarden gelden ook voor tekst op afbeeldingen. Daarnaast mag kleur nooit de enige manier zijn om iets duidelijk te maken. Combineer kleur daarom altijd met tekst of een icoon.

#### Contrasttest FDND

Met [Colour Contrast Checker](https://colourcontrast.cc/) heb ik de FDND-kleuren getest tegen donkerblauw (`#050542`) en wit. Donkerblauw haalt op alle accentkleuren meer dan 4.5:1 en is dus geschikt voor gewone tekst. Witte tekst daarentegen haalt op mintgroen, lichtgeel en lichtgroen geen enkele grens (1.08 tot 1.55:1). Wit op paars (3.24:1) is alleen genoeg voor grote tekst.

<img width="700" alt="Contrasttest FDND-kleuren" src="https://github.com/user-attachments/assets/a63329fa-0530-4fcf-947e-ed6789be9cb1" />

#### Navigatie

Gebruikers moeten altijd zien waar ze kunnen klikken en waar ze zijn. Daarbij moet je letten op:

- **Herkenbare links en knoppen:** overal dezelfde stijl, ook bij hover, focus en aanraken.
- **Zichtbare focus:** belangrijk voor mensen die met het toetsenbord navigeren.
- **Vaste plek:** het menu en andere terugkerende onderdelen staan op elke pagina op dezelfde plek en in dezelfde volgorde.

#### Klikgebied

Knoppen en links moeten makkelijk aan te tikken zijn. WCAG 2.2 vraagt minimaal 24 × 24 CSS-pixels, of genoeg ruimte rond kleinere knoppen. Links midden in een zin vallen hier niet onder.

#### Structuur

Een goede structuur maakt een pagina sneller te scannen:

- **Koppen** maken duidelijk waar een pagina over gaat.
- **Witruimte** groepeert content die bij elkaar hoort.
- **Volgorde:** één hoofdtitel per pagina, met tussenkoppen in een logische volgorde.

#### Afbeeldingen

Niet iedereen kan beeld zien, daarom zijn er alternatieven nodig:

- **Tekstalternatief** bij afbeeldingen met betekenis.
- **Ondertiteling** bij video's.
- **Geen belangrijke informatie alleen in beeld.**

#### Beweging

Animaties die vanzelf starten moeten te pauzeren of te stoppen zijn. Daarnaast kunnen gebruikers in hun instellingen aangeven dat ze minder beweging willen zien. Een ontwerp moet daar rekening mee houden.

#### Responsive

Een toegankelijk ontwerp past zich aan het scherm aan. Het moet:

- werken op kleine schermen en bij inzoomen;
- tekstgrootte en regelbreedte leesbaar houden;
- een duidelijk herkenbaar menu-icoon gebruiken als de navigatie op mobiel wordt ingeklapt.

### Wat we meenemen

- Donkerblauw gebruiken als tekstkleur op de lichte accentkleuren.
- Geen witte tekst op lichte accentkleuren; wit op paars alleen testen bij grote koppen.
- Projectkaarten duidelijk klikbaar maken, met een zichtbare hover- en focusstaat.
- Knoppen en links op mobiel ruim genoeg maken, omdat knopgrootte ook in onze debrief als aandachtspunt staat.
- Informatie, zoals een projectcategorie, niet alleen met kleur onderscheiden.
- Ruimte houden voor tekstalternatieven en ondertiteling bij projectmedia, ook in de content die de opdrachtgever aanlevert.
- Animaties optioneel houden en, als we ze gebruiken, rekening houden met verminderde beweging.
- Mobile-first ontwerpen.
- Voor lettergrootte, regelafstand en regellengte ons typografieonderzoek volgen.

Toegankelijkheid hoeft onze ontwerpvrijheid niet te beperken. Het geeft vooral duidelijke grenzen voor kleurcombinaties en interactie, die we in Figma kunnen testen. Een idee voor later is een korte toegankelijkheidsverklaring op de site, zoals de Europese Commissie aanraadt in [Show the users you care](https://commission.europa.eu/resources/europa-web-guide/design-content-and-development/accessibility/accessibility-statement/show-users-you-care_en). Dat is voor ons niet verplicht, maar het past bij een opleiding die zelf toegankelijkheid onderwijst.

</details>

## Inspiratie Projectpagina's
<details>
<summary>Inspiratie</summary>

Als laatste onderzoek voor nu hebben we gekeken naar bestaande projectpagina's en of we daar inspiratie uit kunnen halen. Hiervoor hebben we onder andere op [Awwwards](https://www.awwwards.com/) gezocht naar websites die hun projecten op een opvallende manier laten zien. We hebben de sites op desktop en mobiel bekeken.

| Voorbeeld | Wat het doet | Wat valt op |
|---|---|---|
| [Studio Loum](https://www.studioloum.com/) | Oneindig raster met projecten waar je doorheen sleept. | **Goed:** de projecten staan echt centraal en het voelt speels. **Minder:** het is zwaar voor de browser en je hebt geen direct overzicht meer van alle projecten door het oneindige raster met herhalende projecten. |
| [FFForum](https://ffforum.site/projects) | Projectkaarten. Bij hover verschijnt een stapel beelden en verandert de titel in een korte beschrijving. | **Goed:** rustig en helder, op desktop en mobiel. |
| [Microdose](https://microdose.studio/) | Automatisch draaiende carrousel met projecten, waar je ook zelf doorheen kunt scrollen. | **Goed:** zonder moeite word je meegenomen. |
| [Oxnod](https://oxnod.webflow.io/) | Dienstenkaarten met titel, korte tekst en tags schuiven in beeld tijdens het scrollen. Projecten scrollen over elkaar als een stack. | **Goed:** elke kaart heeft dezelfde vaste info (dienst, sector, datum) en er is een pauzeknop voor de video. |
| [Bratiiev](https://www.bratiiev.com/work) | Items verschijnen en verdwijnen. Bij hover blijft een item staan, worden details uitgetypt en scrollt het beeld automatisch. | **Goed:** speels en verfrissend. De detailpagina's volgen *challenge, decisions, outcome*, en op mobiel staat het beeld er altijd bij. **Minder:** laadanimaties kunnen lang aanvoelen. |
| [MABA](https://estudiomaba.com/sector-eng/wine-spirits/) | Projecten bewegen horizontaal als flessen op een plank. Je kunt uitzoomen tot alle projecten in beeld zijn. | **Goed:** uitzoomen geeft snel overzicht, en je kunt filteren op sector. **Minder:** op mobiel werkt het uitzoomen minder goed. |
| [Griflan Labs](https://labs.griflan.com/projects/techspeed) | Projecten scrollen automatisch over een bol. Als je klikt, groeit een project uit naar de detailpagina. | **Goed:** mooie overgang, en elk project heeft een kort verhaal, quote en diensten. **Minder:** kan zwaar zijn voor de browser. |
| [Robin Noguier](https://robin-noguier.com/) | Projecten staan diagonaal met verticale scroll. Bij elk project is er een video die door de website van het project gaat. | **Goed:** op mobiel één project per scherm, met grote titel, duidelijke knop en horizontale scroll. |
| [Decoded Advertising](https://decodedadvertising.com/work) | Titel en afbeeldingen blijven staan terwijl je door projecten scrollt. Op de detailpagina kun je naar het volgende project. | **Goed:** handige "volgend project"-knop. |
| [The Shift](https://theshift.tokyo/en/project/) | Diagonale projectlijst. De titel verschijnt bij hover. | **Goed:** dynamisch, met een mooie scroll door de projectafbeeldingen. |
| [Fils de Graphiste](https://www.filsdegraphiste.fr/projects) | Projecten als mapjes die bij hover openklappen met een beeld. | **Goed:** compact overzicht met grote, duidelijke titels. **Minder:** op mobiel valt het beeld weg zonder hover. |
| [Chris Williams](https://www.chriswilliamsart.com/) | Oneindige galerij met allerlei werken waar je doorheen kunt scrollen en slepen. | **Goed:** je kunt wisselen naar een overzichtelijke lijst, en op mobiel is het een doorlopende scroll. **Minder:** in het vrije veld raak je snel het overzicht kwijt. |

<img width="500" alt="ffforum" src="https://github.com/user-attachments/assets/1230366c-6130-4081-8221-70839c648c2c" /><img width="500" alt="griflanlabs" src="https://github.com/user-attachments/assets/1ce1a03f-44bb-4a04-8803-9b2d04cff917" />


### Wat we meenemen

- **Vaste info per project** tonen, zoals opdrachtgever, team en jaar.
- **Detailpagina als verhaal opbouwen**: uitdaging, keuzes en resultaat.
- **Hover niet als enige manier** gebruiken, omdat die info op mobiel weg kan vallen.
- **Een rustige lijstweergave als alternatief** onderzoeken naast een speelsere weergave.
- **Opvallend, maar niet ten koste van toegankelijkheid**: leesbare tekst, goede alt-teksten en geen site die alleen werkt met zware techniek.

</details>

## Moodboard
<details>
<summary>Moodboard</summary>

<img width="1000" alt="Moodboard sprint 1" src="https://github.com/user-attachments/assets/9eb3bb9e-9c3d-4e9c-b295-7bc037319700" />

</details>

## Bronnen
### Typografie
- FDND *Typografie in Web Design* Workshop/powerpoint
- iA (2006) [*Web Design is 95% Typography*](https://ia.net/topics/the-web-is-all-about-typography-period)
- Tim Brown (2011) [*More Meaningful Typography*](https://alistapart.com/article/more-meaningful-typography/)
- Mandy Michael (2019) [*Interactivity and Animation with Variable Fonts*](https://24ways.org/2019/interactivity-and-animation-with-variable-fonts/)
- Carmen Ansio (2026) [*Scroll-driven variable fonts*](https://www.carmenansio.com/articles/variable-font-scroll/)
- [Google Fonts – Open Sans](https://fonts.google.com/specimen/Open+Sans)
- [Wakamai Fondue](https://wakamaifondue.com/)
- W3C. [WCAG 2.2: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html), [Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) en [Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)

### Toegankelijkheid
 - W3C. [WCAG 2 at a Glance](https://www.w3.org/WAI/standards-guidelines/wcag/glance/), [Designing for Web Accessibility](https://www.w3.org/WAI/tips/designing/) en [WCAG 2.2: Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum)
 - WCAG.nl [*Ontwerp*](https://wcag.nl/artikel/ontwerp/)
 - Europese Commissie [*Show the users you care*](https://commission.europa.eu/resources/europa-web-guide/design-content-and-development/accessibility/accessibility-statement/show-users-you-care_en)
 - [Colour Contrast Checker](https://colourcontrast.cc/)

### ...
