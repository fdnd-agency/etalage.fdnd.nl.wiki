# Styleguide

## Typografie

Sinds  juni 2025 geldt de European Accessibility Act (EAA): een Europese wet die bepaalt dat digitale diensten en producten voor iedereen toegankelijk moeten zijn. 

*  De website is niet schaalbaar op mobiel. 
*  De tekst is niet goed te lezen door de combinatie van tekst- en achtergrondkleur. 
*  Lettertype en regelafstand zijn niet geschikt voor bezoekers met dyslexie. 
* Je website zit technisch niet lekker in elkaar, waardoor screenreaders de tekst niet kunnen voorlezen. En mensen die geen muis kunnen bedienen, vertrekken zonder informatie of aankoop. 

_Bron:https://raadhuis.com/wcag/?gad_source=1&gad_campaignid=998923901&gbraid=0AAAAAD9QYeWauxiDArR-_S_CUn32vzoca&gclid=Cj0KCQiA2rTYBhDKARIsAG12UalsvPnKTw3wJ_029R4Kylnvxq_b0cE4RtZQyiAIOUn0sH-7R8K20WQaAvhnEALw_wcB_


## Typografie elementen
Belangrijke onderwerpen:

* Body size 
* Line-height
* Letter-spacing
* Font-choice
* Heading hiërarchie
* Contrast ( achtergrond) 
* Text align 
* Modulaire scale 
* Toegankelijkheid





## Basisregels voor goed leesbare teksten web

**Als je aan typografie denkt, denk je gelijk aan leesbaarheid, alleen heeft typografie meerdere functies dan alleen maar leesbaarheid. Leesbaarheid, toegankelijkheid en visuele hiërarchie kunnen de manier waarop bezoekers informatie opzoeken sterk beïnvloeden.**

###  1. Leesbaarheid 
* Lettergrootte
* Regellengte
* Contrast

* bodytekst wordt vaak 16px als uitgangspunt 
* Regelafstand (line-height)
* Een tekstregel moet niet te lang of te kort zijn. (denk aan lengte van ongeveer 55 tot 75 tekens, 10 woorden per regel geen vaste regel om dit meer afhankelijk is van de groote en lettertype van het scherm)   

* Er moet voldoende contrast zijn tussen de tekst en de achtergrond. Dit zorgt ervoor dat gebruikers de tekst gemakkelijker kunnen herkennen.
* Witruimte - info krijgt meer ruimten en wordt daardoor overzichtelijker





## Een font-code CSS op een rij
CSS-property Betekenis

1. Font-family :Bepaalt welk lettertype wordt gebruikt.\
1. Font-size: Bepaalt de grootte van tekst.
1. Font-weight: Bepaalt hoe dik of dun tekst is.
1. Font-style:Bepaalt bijvoorbeeld normal of italic.
1. Line-height: Bepaalt de afstand tussen tekstregels.
1. letter-spacing: Bepaalt de afstand tussen letters.
1. word-spacing: Bepaalt de afstand tussen woorden.
1. text-align: Bepaalt de uitlijning van tekst.
1. text-wrap:Bepaalt hoe tekst over regels wordt verdeeld.
1. hyphens: Bepaalt of woorden afgebroken mogen worden.

*font-variation-settings en font-variation-*
break-inside, break-before, orphans en widows




 


###  2. Visuele hiërarchie


Visual hierarchy is one of the strongest yet the easiest  to weaken or strengthen a visual design.\
Visuele hiërarchie zorgt ervoor dat bezoekers begrijpen welke informatie het belangrijkst is op een pagina.  
<img width="500" height="300" alt="Screenshot 2026-12-08 at 11 57 31" src="https://github.com/user-attachments/assets/f2ee55b9-a44b-4e39-8714-70c0119f52d0" />. 



Je kunt dit bereiken door verschillende elementen te gebruiken:
* Grootte: belangrijke headings krijgen een grotere lettergrootte.
* Positie: belangrijke informatie wordt op een opvallende plek geplaatst.
* Witruimte: ruimte rondom elementen zorgt ervoor dat informatie beter opvalt.
* Kleur en contrast: kleuren kunnen belangrijke teksten benadrukken.
* Animatie: beweging kan de aandacht van bezoekers trekken.
* Een sterke visuele hiërarchie zorgt ervoor dat bezoekers niet alle informatie op dezelfde manier hoeven te bekijken. Ze kunnen sneller herkennen waar ze moeten beginnen met lezen .


### bronnen
* [Typography Principles – Alignments (Obys Agency)](https://typographyprinciples.obys.agency/alignments/?utm_source=chatgpt.com)
* [Typography Principles – Fonts, settings & pairing](https://typographyprinciples.obys.agency/?utm_source=chatgpt.com)
* [W3C – WCAG 2.2 Text Spacing](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html?utm_source=chatgpt.com)
* [MDN – CSS Fonts](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fonts?utm_source=chatgpt.com)
* [MDN – Fundamental Text and Font Styling](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Fundamentals?utm_source=chatgpt.com)
* [MDN – Text-wrap](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-wrap?utm_source=chatgpt.com)
* [MDN – CSS Fragmentation](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Fragmentation?utm_source=chatgpt.com)
* [MDN – CSS Text](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Text?utm_source=chatgpt.com)
* https://typescale.com/
*   [Design Principles: Dominance, Focal Points And Hierarchy](https://www.smashingmagazine.com/2015/02/design-principles-dominance-focal-points-hierarchy/)


### 3. Responsive typography
Clamp code helpt om een minimum, preferred en max font-size aan te geven, zodat de tekst automatisch mee schaalt op elke device


* h1 {
  font-size: clamp(2rem, 4vw + 1rem, 3rem);
 }\


* text-wrap \
verdeling van verschillende teksten bepalen:https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/text-wrap?utm_source=chatgpt.com
font stack : lijstje met verschillende typografie die css opgeeft 


* body {
  font-family: "Helvetica Neue", Arial, sans-serif;
}



### Voordelen van het gebruiken van font stack:
* De tekst leesbaar blijft.
* De vormgeving zo consistent mogelijk blijft tussen verschillende apparaten.
* Er een alternatief beschikbaar is wanneer een webfont niet geladen kan worden.
bron:[MDN – Font stacks](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Text_styling/Fundamentals?utm_source=chatgpt.com)

###  4. Consistentie en typografische systemen

* modular scale help to have a consistent relationship between different font sizes, instead of randomly choosing sizes for your headings and paragraphs. 

Het helpt om een consistentie te behouden en het maakt het veranderen van typografie makkelijker. 

* :root {
  --font-small: 0.8rem;
  --font-body: 1rem;
  --font-h4: 1.25rem;
  --font-h3: 1.5625rem;
  --font-h2: 1.953rem;
  --font-h1: 2.441rem;
}

* body {
  font-size: var(--font-body);
}



# Performance
* Afbeeldingen
* WebP en AVIF en laad afbeeldingen pas wanneer ze nodig zijn (lazy loading).
* Responsive afbeeldingen

Code
* Verwijder onnodige code

* loading performance 
* Fall back system als het op typografie gaat ( het gebruiken van 2nd en 3rde soort typografie )
* snel reageert wanneer bezoeker op pagina komt
* voorkom animaties vertragen
* test interactive elementen ( buttons etc.)

Belangrijk om te houden als het om performance gaat:
* LCP = snel zichtbaar.
* INP = snel reageren.
* CLS = stabiel blijven.

Websites om performance mee te testen:
https://pagespeed.web.dev/?utm_source=chatgpt.com
https://developer.chrome.com/docs/lighthouse/?utm_source=chatgpt.com


