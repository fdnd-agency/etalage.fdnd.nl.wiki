# UX onderzoek
## Kleur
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


<img width="778" height="364" alt="image" src="https://github.com/user-attachments/assets/afd972a4-68f5-453e-a100-806b469d5311" />

<img width="848" height="660" alt="image" src="https://github.com/user-attachments/assets/262cab8d-e65d-4cec-9f1c-131660808d46" />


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