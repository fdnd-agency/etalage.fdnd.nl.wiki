# UX onderzoek
## Kleur
<details>
<summary><strong>Kleur</strong></summary>

## UX-research: kleur in UI-design

### 1. Wat is kleur?

Kleur is een visuele waarneming die ontstaat doordat licht wordt weerkaatst en door onze ogen wordt waargenomen. In UX/UI-design is kleur meer dan alleen een visueel element. Het kan informatie overbrengen, onderdelen van een interface herkenbaar maken en invloed hebben op hoe gebruikers een website ervaren.

Kleur kan bijvoorbeeld helpen om de aandacht naar belangrijke onderdelen te leiden, verschillende elementen van elkaar te onderscheiden en een bepaalde sfeer of uitstraling te creëren.

##### De drie eigenschappen van kleur

Een kleur kan worden beschreven aan de hand van drie belangrijke eigenschappen:

- **Hue (kleurtoon):** de kleurfamilie, zoals rood, blauw, groen of geel.
- **Saturation (verzadiging):** de intensiteit van een kleur. Een sterk verzadigde kleur is fel en opvallend, terwijl een laag verzadigde kleur zachter en neutraler oogt.
- **Lightness (lichtheid):** hoe licht of donker een kleur is.

Deze eigenschappen helpen bij het samenstellen van een kleurenpalet en het maken van verschillende kleurvariaties.

### 2. Kleur en toegankelijkheid

Bij het ontwerpen van een website is het belangrijk dat kleuren voor zoveel mogelijk mensen goed te onderscheiden en te lezen zijn. Vooral contrast speelt hierbij een belangrijke rol.

##### Contrast

Contrast is het verschil tussen twee kleuren. Dit wordt bij digitale interfaces vaak uitgedrukt in een contrastverhouding, bijvoorbeeld 1:1 tot 21:1. Hoe groter het verschil in helderheid tussen twee kleuren, hoe hoger de contrastverhouding.

<img width="344" height="204" alt="contrast" src="https://github.com/user-attachments/assets/c4bbcbf3-a2c0-4800-b45f-6b80f3be3222" />

Volgens de WCAG 2.2 AA-richtlijnen gelden de volgende minimale contrastverhoudingen:

- **4,5:1** voor normale tekst.
- **3:1** voor grote tekst (minimaal 18 pt of 14 pt bij vetgedrukte tekst).
- Voor belangrijke visuele onderdelen van de interface, zoals componenten en grafische elementen, geldt doorgaans een minimum van **3:1** ten opzichte van aangrenzende kleuren.

Een voldoende hoog contrast zorgt ervoor dat tekst en belangrijke onderdelen beter leesbaar en herkenbaar zijn, ook voor mensen met een visuele beperking.

##### Kleurenblindheid

Bij het samenstellen van een kleurenpalet is het belangrijk rekening te houden met verschillende vormen van kleurenblindheid. Sommige gebruikers kunnen bepaalde kleuren moeilijk van elkaar onderscheiden.

Gebruik daarom niet alleen kleur om informatie over te brengen. Wanneer een fout bijvoorbeeld alleen met rood wordt aangegeven, kan deze voor sommige gebruikers minder goed herkenbaar zijn.

Combineer kleur daarom met andere visuele aanwijzingen, zoals:

- Een tekstuele melding.
- Een icoon of symbool.
- Een duidelijke rand of onderstreping.
- Een herkenbare vorm of patroon.

Dit geldt ook voor links en interactieve elementen. Maak bijvoorbeeld duidelijk dat tekst klikbaar is door deze te onderstrepen of op een andere manier herkenbaar te maken.

##### WCAG en APCA
<img width="340" height="76" alt="APCAchecker" src="https://github.com/user-attachments/assets/06e62479-da2e-45c2-b374-2a9056a33283" />

Naast de traditionele WCAG-contrastverhouding bestaat er ook een methode genaamd **Accessible Perceptual Contrast Algorithm (APCA)**. Deze methode kijkt op een andere manier naar contrast en houdt onder andere rekening met de combinatie van tekst- en achtergrondkleur.

<img width="341" height="172" alt="contrastchecker" src="https://github.com/user-attachments/assets/bb8de39e-dc0b-4ec1-9574-4194d14647b9" />

APCA is een interessante ontwikkeling, maar is geen vervanging voor de huidige WCAG 2.2 AA-criteria. De contrastmethode voor WCAG 3.0 is bovendien nog in ontwikkeling. Voor dit project is het daarom verstandig om de bestaande WCAG 2.2 AA-richtlijnen als uitgangspunt te nemen.

### 3. Kleurgebruik in UI-design

Een goed kleurenpalet zorgt voor herkenbaarheid, structuur en samenhang binnen een interface. Het is daarom verstandig om vooraf een kleurensysteem op te stellen, in plaats van willekeurig kleuren toe te voegen.

##### Kleurgebruik bij interactieve elementen

Naast het gebruik van kleuren voor de algemene uitstraling van een website, spelen kleuren ook een rol bij interactieve elementen. Denk hierbij aan knoppen, links, formulieren en navigatie-elementen.

<img width="341" height="134" alt="forms" src="https://github.com/user-attachments/assets/b2de0d73-33e8-4f9c-9136-e3170b635c79" />

Bij interactieve elementen kunnen verschillende kleurvariaties worden gebruikt om de status van een element duidelijk te maken. Voorbeelden hiervan zijn:

- **Default:** de standaardweergave van een element.
- **Hover:** de weergave wanneer een gebruiker met de muis over een element beweegt.
- **Focus:** de weergave wanneer een element via het toetsenbord geselecteerd is.
- **Active:** de weergave wanneer een element wordt ingedrukt of geselecteerd.
- **Disabled:** de weergave wanneer een element tijdelijk niet beschikbaar is.

Door deze states consequent vorm te geven, wordt het gedrag van interactieve elementen herkenbaarder en voorspelbaarder.

##### Verschillende soorten kleuren

Een kleurenpalet voor een website kan worden opgebouwd uit verschillende categorieën:

- **Primaire kleuren:** de belangrijkste kleuren die de uitstraling van de website bepalen. Ze worden bijvoorbeeld gebruikt voor belangrijke onderdelen en interactieve elementen.
- **Secundaire kleuren:** aanvullende kleuren die de primaire kleuren ondersteunen en voor variatie zorgen.
- **Accentkleuren:** opvallende kleuren waarmee belangrijke informatie of onderdelen extra aandacht krijgen.
- **Neutrale kleuren:** kleuren zoals wit, grijs en zwart. Deze worden vaak gebruikt voor achtergronden, tekst en andere oppervlakken.
- **Feedbackkleuren:** kleuren die bepaalde statussen aangeven, zoals succes, fouten, waarschuwingen en informatieve meldingen.

Een consistente toepassing van deze kleuren helpt gebruikers om patronen te herkennen en de interface beter te begrijpen.

##### De 60-30-10-regel

Een bekende richtlijn bij het verdelen van kleuren is de 60-30-10-regel:

- **60%** bestaat uit de dominante kleur, bijvoorbeeld de achtergrond.
- **30%** bestaat uit een secundaire kleur, bijvoorbeeld grotere onderdelen of oppervlakken.
- **10%** bestaat uit een accentkleur, bijvoorbeeld voor highlights of belangrijke acties.

Dit is geen vaste regel die voor iedere website moet gelden, maar kan helpen bij het vinden van een goede balans tussen kleuren.

##### Consistent kleurgebruik

Het is belangrijk dat kleuren binnen een website steeds dezelfde betekenis hebben. Wanneer een bepaalde kleur bijvoorbeeld wordt gebruikt voor een foutmelding, moet deze betekenis op andere pagina's herkenbaar blijven.

Door kleuren consequent toe te passen, ontstaat een voorspelbare interface. Dit helpt gebruikers om sneller te begrijpen wat bepaalde elementen betekenen.

### 4. Kleurpsychologie en gebruikersgedrag

Kleur kan invloed hebben op de manier waarop mensen een website ervaren. Verschillende kleuren kunnen bepaalde associaties, gevoelens of verwachtingen oproepen.

##### Veelvoorkomende kleurassociaties

| Kleur | Mogelijke associaties |
|---|---|
| Rood | Energie, passie, urgentie, gevaar |
| Oranje | Vriendelijkheid, enthousiasme en creativiteit |
| Geel | Optimisme, vrolijkheid, aandacht |
| Groen | Natuur, groei, rust en succes |
| Blauw | Vertrouwen, stabiliteit en professionaliteit |
| Paars | Creativiteit, luxe en verbeelding |
| Zwart | Kracht, elegantie en exclusiviteit |
| Wit | Eenvoud, rust en ruimte |

Deze associaties zijn niet universeel. De betekenis van een kleur kan veranderen door de context, cultuur, persoonlijke ervaringen en de combinatie met andere kleuren.

##### Invloed op gebruikersgedrag

Kleur kan ook helpen om de aandacht van gebruikers te sturen. Een opvallende accentkleur kan bijvoorbeeld worden gebruikt om een belangrijke knop of actie te benadrukken.

Daarnaast kunnen kleuren helpen bij het creëren van een bepaalde sfeer. Een rustig kleurenpalet kan een interface overzichtelijk laten aanvoelen, terwijl felle en contrasterende kleuren juist een energieke en speelse uitstraling kunnen geven.

Het is belangrijk om kleur niet als enige middel te gebruiken om gedrag te sturen. De inhoud, vormgeving, plaatsing en duidelijkheid van een element spelen hierin ook een rol.

### 5. Een kleurenpalet samenstellen

Bij het samenstellen van een kleurenpalet is het handig om vanuit de identiteit en het doel van de website te werken.

##### Mogelijk stappenplan

1. **Bepaal de gewenste uitstraling:** welke sfeer en associaties moet de website overbrengen?
2. **Kies een primaire kleur:** sluit deze aan bij de bestaande merkidentiteit?
3. **Kies aanvullende kleuren:** bepaal welke secundaire en accentkleuren de primaire kleur ondersteunen.
4. **Voeg neutrale kleuren toe:** gebruik deze voor achtergronden, tekst en verschillende oppervlakken.
5. **Bepaal feedbackkleuren:** maak onderscheid tussen bijvoorbeeld succes, fouten en waarschuwingen.
6. **Controleer het contrast:** zorg dat tekst en belangrijke elementen voldoende contrast hebben.
7. **Test het kleurenpalet:** bekijk hoe de kleuren samen werken op verschillende pagina's en schermformaten.

##### Hoe kun je een kleurenpalet testen?

- Test de kleuren van de tekst en de achtergrond aan de hand van een contrastchecker.
- Test of UI-elementen zichtbaar zijn, vooral interactieve elementen zoals buttons en forms.
- Bekijk hoe het kleurenpalet werkt op verschillende pagina's en componenten.
- Test of het kleurenpalet ook werkt als iemand kleuren niet goed kan onderscheiden.

##### Kleuren in CSS

Bij het toepassen van kleuren in CSS zijn verschillende kleurmodellen beschikbaar, zoals HEX, RGB en HSL.

HSL staat voor **Hue, Saturation en Lightness**. Dit kleurmodel is handig bij het aanpassen van kleuren, omdat de verschillende eigenschappen afzonderlijk kunnen worden gewijzigd.

Voorbeeld:

```css
background: hsl(50 80% 40%);
```

Wanneer je de kleur lichter of donkerder wilt maken, kun je de Lightness-waarde aanpassen zonder de andere eigenschappen te veranderen.

### 6. Toepassing op de FDND-website

Voor de etalagewebsite van FDND is het belangrijk om een kleurenpalet te ontwikkelen dat aansluit bij de bestaande huisstijl, maar ook past bij de gewenste uitstraling van de nieuwe website.

Uit de briefing blijkt dat FDND een creatieve, dynamische en toegankelijke uitstraling belangrijk vindt. Het kleurenpalet kan deze eigenschappen ondersteunen, zonder dat de website onoverzichtelijk of onrustig wordt.

Bij het ontwikkelen van het kleurenpalet wordt rekening gehouden met de volgende punten:

- De bestaande FDND-huisstijl als uitgangspunt gebruiken.
- Kleur inzetten om belangrijke onderdelen en informatie te benadrukken.
- Voldoende contrast tussen tekst en achtergrond behouden.
- Kleuren consequent toepassen voor herkenbaarheid.
- Rekening houden met kleurenblindheid en andere visuele beperkingen.
- Een balans vinden tussen een opvallende uitstraling en goede leesbaarheid.

Om te bepalen hoe de huisstijl kan worden toegepast, wordt gekeken naar zowel de oude als de nieuwe visuele stijl van FDND.

#### 6.1 Analyse van de oude huisstijl

<img width="180" height="auto" alt="oude_huisstijl" src="https://github.com/user-attachments/assets/36d506ec-e792-42c5-8e36-0291e3559bdd" />

In de oude FDND-huisstijl wordt voornamelijk gebruikgemaakt van donkerblauw (#050542) als achtergrondkleur. Deze wordt gecombineerd met turquoise (#66E5BF), paars (#A675F5) en wit.

Het donkerblauw vormt de basis van het ontwerp. Turquoise wordt gebruikt voor opvallende teksten, iconen en interactieve elementen. Paars wordt onder andere ingezet voor knoppen en visuele accenten.

Door de combinatie van een donkere achtergrond met heldere accentkleuren ontstaat een krachtig en opvallend geheel.

Deze kleurcombinatie vormt de inspiratie voor de dark mode van de nieuwe etalagewebsite.

#### 6.2 Analyse van de nieuwe huisstijl
<img width="180" height="auto" alt="nieuwe website" src="https://github.com/user-attachments/assets/92f9dd04-cfff-4e99-ae9d-8ae79cc1b7b2" />

<img width="180" height="auto" alt="nieuwe huisstijl" src="https://github.com/user-attachments/assets/5dc5f8f5-73a1-491c-bb01-47ed86567e96" />

In de nieuwere FDND-huisstijl worden herkenbare kleuren op een andere manier toegepast. Er wordt meer gebruikgemaakt van lichte achtergronden, donkerblauwe teksten en outlines, gecombineerd met opvallende kleuren zoals limegeel, paars en turquoise.

Naast de kleuren valt ook de vormgeving op. Er wordt veel gebruikgemaakt van afgeronde labels, pill-vormen en donkere contouren. Door verschillende kleuren en vormen met elkaar te combineren, krijgt de huisstijl een speelse en dynamische uitstraling.

Op de huidige FDND-website is te zien hoe deze huisstijl in de praktijk wordt toegepast. Paars wordt gebruikt voor grote achtergrondvlakken, terwijl lichtgrijs zorgt voor rustige contentgebieden. Donkerblauw wordt toegepast voor teksten, koppen en iconen. Turquoise wordt voornamelijk gebruikt om interactieve elementen, zoals knoppen, te benadrukken.

Deze toepassing zorgt voor een duidelijke verdeling tussen de achtergrond, content en opvallende elementen.

#### 6.3 Vertaling naar het ontwerp

Voor de nieuwe etalagewebsite worden de oude en nieuwe FDND-huisstijl als uitgangspunt gebruikt.

De nieuwe huisstijl vormt de basis voor de algemene uitstraling van de website. Hierbij wordt gekeken naar het gebruik van lichte achtergronden, opvallende accentkleuren en herkenbare vormen.

De oude huisstijl wordt gebruikt als inspiratie voor de dark mode, waarbij donkerblauw en turquoise centraal staan.

Bij het verdere ontwerp wordt onderzocht hoe deze kleuren op een consistente manier kunnen worden toegepast en welke kleurcombinaties voldoende contrast bieden. Zo kan de etalagewebsite aansluiten bij de herkenbare FDND-identiteit, terwijl er ruimte blijft voor een eigen visuele uitwerking.

### Bronnen

- Interaction Design Foundation (IxDF). *Color in UX Design*. https://ixdf.org/literature/topics/color
- Barker, M. (2021, 18 november). *A Guide To Modern CSS Colors With RGB, HSL, HWB, LAB And LCH*. Smashing Magazine. https://www.smashingmagazine.com/2021/11/guide-modern-css-colors/
- Qamarjafari. (2025, 1 december). *The Ultimate Guide to Color and Color Psychology in UX/UI*. Medium. https://medium.com/@qamarjafari1717/the-ultimate-guide-to-color-and-color-psychology-in-ux-ui-2025-how-designers-use-color-to-5419f3283951
- FDND. Aangeleverde informatie en beeldmateriaal over de oude en nieuwe huisstijl en het kleurenpalet (Practical UI & Syleguide en kleur in websdesign).

</details>

## Compositie
## Responsive
## Doelgroep
## Portofolio/case studies

## Typografie
<img width="558" height="269" alt="image" src="https://github.com/user-attachments/assets/918eb8cf-b28d-4b57-ae61-52f163c62d07" />

### 9 vragen over Web Typografie

- Minimale letter-grootte: 16px
- Optimale regellengte: 10-12 woorden
- Line-height: min. 1.5x de font-size
- **Saccades** zijn oogsprongen voorwaarts over een aantal letters of woorden.
- **Regelsprongen**: sprongen van het eind van de regel naar het begin van de volgende.
- Leading (regelafstand) should be wider than word spacing.

### Groottes

| Element | Grootte | Line-height |
|---|---|---|
| H1 / titel | 52px | 1 |
| H2 | 40px | 1 |
| Paragraaf | 28.9px / 17px | 1.7 |

### Zwart-op-wit-effect: line-height

- Light mode: 12pt text / 14pt leading
- Dark mode: 12pt text / 18pt leading

### Types of web alignments

- Center is slecht voor de saccades.
- Center kan gebruikt worden voor korte sub headlines van 2 à 3 zinnen.
- Justify is een absolute nee voor de saccades.

**`text-wrap: balance`** zorgt ervoor dat er minder gesprongen wordt in de tekst doordat alles gebalanceerd wordt neergezet bij responsive.

**`text-wrap: pretty`** let automatisch op spacering, los van responsiveness.

### Font, text en fragmentation properties

#### Bekende properties

- **Font:** `font-family`, `font-size`, `font-weight`
- **Text:** `text-align`, `text-justify`, `text-transform`, `text-wrap`, `letter-spacing`, `line-break`, `word-spacing`, `overflow-wrap`, `tab-size`
- **Fragmentation:** geen

#### Onbekende font properties

- **`font-feature-settings`** controls advanced typographic features in OpenType fonts. Oftewel font-family aanpassen.
  - [css-tricks.com/almanac/properties/f/font-feature-settings](https://css-tricks.com/almanac/properties/f/font-feature-settings/)
  - Voorbeelden: ligatures (`liga`), small caps (`smcp`), swash (`swsh`)
- **`font-synthesis`**: hiermee specificeer je of een browser een font bold/italic/small-caps/subscript en superscript typefaces mag toevoegen wanneer ze missen in de gebruikte font-family.
- **`font-variant`** specificeert wat voor font de font-family is.

#### Onbekende text properties

- **`white-space`**: soort standaard padding-optie.
- **`word-break`**: voor wanneer een line uit de box gaat.
- **`hyphens`**: let erop dat wanneer woorden naar de volgende line gaan, er dan een hyphen tussen komt.

#### Onbekende fragmentation properties

Een module die definieert hoe content wordt weergegeven wanneer het gebroken is (fragmentation) en door meerdere pagina's, regio's en columns loopt.

- **`box-decoration-break`** specificeert hoe element fragments worden gerenderd tussen lines, columns of pages. Per page zie je pas als je het gaat printen.
- **`break-after`, `break-before` en `break-inside`**: een toevoeging op `box-decoration-break`.
- **Orphan:** first line of a paragraph that appears at the end of a new page.
- **Widow:** last line of a paragraph that appears at the start of a new page.

<img width="564" height="265" alt="image" src="https://github.com/user-attachments/assets/f1b61e73-9880-41b9-89c6-b39416b879ac" />


### Cursief, scheef/schreefloos, terminals

- Schreven zorgen ervoor dat letters beter van elkaar te onderscheiden zijn, dus ook beter leesbaar.
- **Monospaced** karakters hebben dezelfde width.
- **Proportional** karakters hebben dezelfde width.

### Variable fonts

Dankzij OpenType kunnen er meerdere verschillende variaties van een typeface in 1 file worden gestopt, in plaats van allemaal aparte files.

- [variablefonts.io](https://variablefonts.io/)

**Waar bestaat een font uit?** Welk font type? Grootte/kb? Hoeveel karakters? Taal support?

- [wakamaifondue.com](https://wakamaifondue.com)

Open Sans heeft 2 axes, waaronder weight en width.

Hieronder mijn opdracht voor de `font-variation-settings`-animatie.


<img width="389" height="182" alt="image" src="https://github.com/user-attachments/assets/afd972a4-68f5-453e-a100-806b469d5311" />

<img width="424" height="330" alt="image" src="https://github.com/user-attachments/assets/262cab8d-e65d-4cec-9f1c-131660808d46" />


### Modular Scale

Modular Scale geeft de verhouding weer van de typografische hiërarchie.

> "A modular scale is a sequence of numbers that relate to one another in a meaningful way. Using the golden ratio, for example, we can produce values for a modular scale by multiplying by 1.618 to arrive at the next highest number, or dividing by 1.618 to arrive at the next number down."
>
> Joshua Porter over visuele hierarchie.

- Visuele hierarchie kan je bereiken met grootte, positie, witruimte, kleur/contrast en animatie.
- Beperk het aantal font-sizes en zorg voor consistent gebruik van fonts, font-groottes en regelafstand.
- **Hoe toepassen:** pixel × 1.618

<img width="547" height="347" alt="image" src="https://github.com/user-attachments/assets/78470c25-5eb5-42fb-8cba-d9abba473183" />


### Overige begrippen

- **Font stack:** structuur van de `font-family` property.
- **Tracking:** ook wel letter spacing genoemd. De white space tussen letters. Een kunst voor ontwerpers om ervoor te zorgen dat de letters, woorden en zinnen de juiste afstand hebben zodat het makkelijk te lezen is.
- **Kerning:** de white space tussen twee specifieke letters.
- **Point size:** max width van een font.
- **Basislijn:** de lijn waarop letters staan.
- **x-hoogte:** de hoogte van de kleine letter x. Een grote x-hoogte maakt een font op kleine formaten beter leesbaar.
- **Bovenlengte (ascender) en onderlengte (descender):** de delen van letters die boven de x-hoogte uitsteken (b, d, l) of onder de basislijn komen (g, p, y).
- **Kapitaalhoogte:** de hoogte van hoofdletters.
- **Schreef (serif) en schreefloos (sans-serif):** met of zonder de kleine afsluitende streepjes aan de letterstokken.
- **Contrast (letter):** het verschil tussen dikke en dunne delen van een letter. Dit is iets anders dan kleurcontrast.
- **Anatomy of a font:** [visme.co/blog/type-anatomy](https://visme.co/blog/type-anatomy/)