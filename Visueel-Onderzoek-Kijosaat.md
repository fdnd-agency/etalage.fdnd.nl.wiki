# Visueel Onderzoek

## Stijlguide en Kleur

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

<br>

## Compositie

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

<br>

## Typografie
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

<br>

## Toegankelijkheid


<br>

## Compositie

<br>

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
 - ...
 - 

### ...
