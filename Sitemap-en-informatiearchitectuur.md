##User Flow##

# Flow 1: potentiële opdrachtgevers

**Doel van de opdrachtgever:** een geschikte partner vinden voor een digitaal project.

```mermaid
flowchart LR
    start(["Start:<br>opdrachtgever komt binnen via<br>fdnd.nl, Google of een link"])

    landing["<b>Landingspagina = etalage</b><br>• Grid met project-thumbnails<br>• Afgerond, lopend en toekomstig<br>• Filters, tags en zoekbalk<br>• Logo HvA + 'Creating tomorrow'<br>• Link naar fdnd.nl + microsites (footer)"]

    klikThumb[/"Klikt op een<br>project-thumbnail"/]

    project["<b>Projectpagina</b><br>• Foto's en video's<br>• Werkwijze van dít project:<br>principes, codetalen, software<br>• Proces in stappen<br>• Tijd + aantal studenten<br>• Ervaring opdrachtgever en studenten<br>• Contactknop"]

    overtuigd{"Overtuigd dat FDND<br>past bij mijn opdracht?"}

    klikContact[/"Klikt op 'Contact'<br>en vult formulier in"/]

    contact["<b>Contact met FDND</b><br>• Formulier of e-mail<br>• Opdracht of vraag beschrijven<br>• Links naar fdnd.nl + microsites<br><b>Doel: samen een opdracht starten</b>"]

    nogEen{"Wil ik nog een<br>ander project bekijken?"}

    terug[/"Gaat terug naar<br>de etalage"/]

    afhaak(["Haakt af:<br>geen contact met FDND"])

    start --> landing --> klikThumb --> project --> overtuigd
    overtuigd -->|Ja| klikContact --> contact
    overtuigd -.->|Nee| nogEen
    nogEen -.->|Ja| terug -.-> landing
    nogEen -.->|Nee| afhaak

    classDef pagina fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef keuze fill:#fae3d9,stroke:#e0904f,color:#000
    classDef doel fill:#d9f2d9,stroke:#5a9e5a,color:#000
    classDef actie fill:#ffffff,stroke:#333,color:#000

    class landing,project pagina
    class overtuigd,nogEen keuze
    class contact doel
    class start,klikThumb,klikContact,terug,afhaak actie
```

**Legenda:** blauw = pagina · oranje = keuzemoment · groen = doel bereikt · stippellijn = alternatieve route



# Flow 2: nieuwe studenten

**Doel van de student:** een studie vinden die bij je past en je inschrijven.

```mermaid
flowchart LR
    start(["Start:<br>aankomende student zoekt een studie<br>die bij hem past (Google, hva.nl, social)"])

    landing["<b>Landingspagina = etalage</b><br>• Grid met project-thumbnails<br>• Filters, tags en zoekbalk<br>• Banner: open dag + meeloopdag<br>• Logo HvA + 'Creating tomorrow'<br>• Veelgestelde vragen en testimonials"]

    kent{"Kent de student<br>de opleiding al?"}
    zeker{"Weet ik zeker dat<br>ik wil kennismaken?"}
    klikBanner[/"Klikt op de<br>open dag-banner"/]
    klikThumb[/"Klikt op een<br>project-thumbnail"/]

    project["<b>Projectpagina</b><br>• Foto's en video's<br>• Werkwijze van dít project:<br>principes, codetalen, software<br>• Wat leerden de studenten?<br>• Tijd + aantal studenten<br>• Ervaringen van studenten"]

    past{"Past deze opleiding<br>bij mij?"}
    nogEen{"Wil ik nog een<br>ander project bekijken?"}
    terug[/"Gaat terug naar<br>de etalage"/]
    klikOpen[/"Klikt op 'Open dag,<br>meeloopdag en aanmelden'"/]

    kennis["<b>Kennismaken & aanmelden</b><br>• Open dag (aanmelden via hva.nl)<br>• Meeloopdag: een ochtend meelopen<br>• Voorlichting plannen via mail<br>• Veelgestelde vragen<br>• Link naar Studielink"]

    kan{"Kan en wil ik<br>naar de open dag?"}
    meldt[/"Meldt zich aan en bezoekt<br>de open dag of loopt mee"/]
    bekijkt[/"Bekijkt video's en veelgestelde<br>vragen of vraagt voorlichting aan"/]
    overtuigd{"Overtuigd om je<br>in te schrijven?"}
    schrijft[/"Schrijft zich in<br>via Studielink"/]

    ingeschreven["<b>Ingeschreven bij Ad FDND</b><br>• Aanmelden via Studielink<br>• 21+: toelatingsonderzoek<br>• Eisen en deadline: zie hva.nl<br><b>Doel: inschrijven bij de opleiding</b>"]

    afhaak(["Haakt af:<br>geen inschrijving"])

    start --> landing --> kent
    kent -->|Nee| klikThumb
    kent -->|Ja| zeker
    zeker -->|Ja| klikBanner --> kennis
    zeker -->|Nee| klikThumb
    klikThumb --> project --> past
    past -->|Ja| klikOpen --> kennis
    past -.->|Nee| nogEen
    nogEen -.->|Ja| terug -.-> landing
    nogEen -.->|Nee| afhaak
    kennis --> kan
    kan -->|Ja| meldt --> overtuigd
    kan -.->|Drempel te hoog| bekijkt --> overtuigd
    overtuigd -->|Ja| schrijft --> ingeschreven
    overtuigd -.->|Nee| afhaak

    classDef pagina fill:#dae8fc,stroke:#6c8ebf,color:#000
    classDef keuze fill:#fae3d9,stroke:#e0904f,color:#000
    classDef doel fill:#d9f2d9,stroke:#5a9e5a,color:#000
    classDef actie fill:#ffffff,stroke:#333,color:#000

    class landing,project,kennis pagina
    class kent,zeker,past,nogEen,kan,overtuigd keuze
    class ingeschreven doel
    class start,klikBanner,klikThumb,terug,klikOpen,meldt,bekijkt,schrijft,afhaak actie
```

**Legenda:** blauw = pagina · oranje = keuzemoment · groen = doel bereikt · stippellijn = alternatieve route

Dit werk is afkomstig van Figma en is bewerkt met AI voor Github intergratie.