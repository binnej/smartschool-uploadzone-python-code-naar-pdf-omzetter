# Python-bestanden naar PDF

Een enkel HTML-bestand dat een zip met leerlinginzendingen (bijvoorbeeld een export van de uploadzone in Smartschool) omzet naar **één PDF om af te drukken en na te kijken**. Per leerling krijg je een titelblad met naam en klas, gevolgd door al zijn of haar bestanden.

Probeer het uit via deze link: [ss_upload_zone_txt_naar_pdf]([https://example.com](https://binnej.github.io/smartschool-uploadzone-python-code-naar-pdf-omzetter/ss_upload_zone_txt_naar_pdf.html)

> **Opmerking over de herkomst:** de code van dit programma is geschreven door een AI: Claude Sonnet 5.5 (Anthropic), in opdracht en onder begeleiding van de eigenaar van deze repository.

## Waarvoor gebruik je het?

Het is bedoeld voor leerkrachten die programmeeropdrachten (Python of andere tekstbestanden) op papier willen verbeteren, of alle inzendingen van een toets of examen in één keer willen archiveren of afdrukken.

**Voordelen**

- **Alles in één PDF.** Geen losse bestanden meer openen, kopiëren of afdrukken: kies de zip, klik op een knop en je hebt één PDF.
- **Klaar om te verbeteren.** Elke leerling begint met een titelblad (naam, klas, hoofding) en een kadertje per bestand met bestandsnaam en **datum en tijd van uploaden**. Zo zie je ook meteen of iets te laat is ingediend.
- **Twee mappenstructuren.** Zowel zips met leerlingmappen in de root als zips met klasmappen die leerlingmappen bevatten. In het tweede geval wordt per klas gegroepeerd en staat de juiste klas op elk titelblad.
- **Ook als leerlingen zich niet aan de afspraken houden.** Met één vinkje worden alle tekstbestanden afgedrukt, ongeacht de extensie. Binaire bestanden (afbeeldingen, zips, enz.) worden herkend en overgeslagen.
- **Recto-verso.** Elke leerling begint op een oneven pagina, zodat je de bundel kunt dubbelzijdig afdrukken en uit elkaar kunt halen zonder dat twee leerlingen op één blad staan.
- **Leesbaar en inktzuinig.** Code in een vaste-breedtelettertype, met optionele kleuren (syntax highlighting), paginanummers per leerling ("Pagina 2 van 5") en een kop zonder gekleurde achtergrond.
- **Eigen logo.** Je kunt het logo van je school kiezen; het wordt onthouden. Zonder logo blijft het vak leeg.
- **Geen installatie.** Eén bestand, dubbelklikken en klaar. Werkt ook offline.

## Privacy: alles blijft op je computer

- Het programma draait **volledig in je browser**. De zip en de bestanden van de leerlingen worden **nergens naartoe gestuurd**.
- Er is geen server, geen account, geen analytics en geen externe bibliotheek die van het internet geladen wordt: de twee gebruikte bibliotheken zitten ingebakken in het HTML-bestand.
- De eigen code bevat geen netwerkaanroepen (geen `fetch`, `XMLHttpRequest`, enz.).
- Je kunt dit zelf controleren: koppel je computer los van het internet en het werkt precies hetzelfde, of volg het tabblad *Network* in de ontwikkelaarstools van je browser (F12) terwijl je een PDF maakt.
- Wat wel lokaal in je browser wordt onthouden (via `localStorage`): je instellingen en het gekozen logo. Dat verlaat je computer niet.

## Installatie

Er is niets te installeren.

1. Download `ss_uploads_to_pdf.html` (knop *Download raw file* op GitHub, of kloon de repository).
2. Open het bestand door erop te dubbelklikken. Het opent in je standaardbrowser.

Vereist: een recente browser (Chrome, Edge, Firefox of Safari) met JavaScript ingeschakeld.

## Gebruik

1. **Kies de zip.** Sleep het zipbestand naar het vak bovenaan of klik erop. Je ziet meteen een lijst met de gevonden leerlingen en hoeveel bestanden er per leerling zijn. Leerlingen zonder passende bestanden worden grijs getoond met de reden en de extensies die er wel zijn.
2. **Stel in** (wordt onthouden):

   | Instelling | Betekenis |
   |---|---|
   | Mappenstructuur | *Leerlingmappen in de root*: de zip bevat per leerling een map.<br>*Klasmappen in de root*: de zip bevat per klas een map, met daarin per leerling een map. De klas komt dan uit de mapnaam en het veld *Klas* wordt genegeerd. |
   | Klas | Wordt op elk titelblad getoond (enkel bij leerlingmappen in de root). |
   | Hoofding | Vrije tekst rechtsonder in het titelblad, bijvoorbeeld de naam van de toets of de export. |
   | Extensies | Komma-gescheiden lijst, standaard `.py`. |
   | Alle tekstbestanden afdrukken | Negeert de extensies; alle tekstbestanden tot 1 MB worden afgedrukt. |
   | Tabbreedte, lettergroottes | Pas aan voor je afdrukformaat. |
   | Recto-verso, kleuren, paginanummers | Aan/uit. |
   | Naam van de pdf | Bestandsnaam van het resultaat. |
   | Logo | *Logo kiezen…* of *Verwijderen*. |

3. **Klik op "Maak PDF".** De PDF wordt gedownload. De status toont hoeveel leerlingen en pagina's het zijn.

**Tips**

- Past een instelling die bepaalt welke bestanden meegaan (structuur, extensies, alle tekstbestanden), dan wordt de lijst meteen opnieuw opgebouwd.
- Staat de zip in een omhullende map met dezelfde naam als de zip (bv. `examen.zip` met daarin `examen/1A/...`), dan wordt die extra map automatisch overgeslagen.
- Bestanden direct in een klasmap (naast de leerlingmappen) komen op een eigen blad onder de klasnaam, met de vermelding "losse bestanden".

## Technische details

**Bestanden**

- `ss_uploads_to_pdf.html`: het volledige programma (HTML, CSS, JavaScript en de twee bibliotheken, inline).
- `README.md`: dit bestand.

**Bibliotheken (ingebakken)**

- [JSZip](https://stuk.github.io/jszip/) 3.10.1: leest de zip (dubbele licentie MIT/GPLv3).
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.2: maakt de PDF (MIT).

**Werking**

- De zip wordt in het geheugen van de browser geladen en niet ergens heen geschreven. Grote zips vragen dus evenveel geheugen als hun uitgepakte grootte.
- Verborgen bestanden en mappen (beginnend met `.`), `__pycache__` en `__MACOSX` worden genegeerd.
- Padscheidingstekens met een backslash (sommige Windows-programma's) worden genormaliseerd naar `/`.
- Tekstbestanden worden als UTF-8 gelezen; als dat mislukt wordt Windows-1252 gebruikt. Tabs worden omgezet naar spaties (instelbaar), regeleinden genormaliseerd.
- Herkenning van tekstbestanden (bij "alle tekstbestanden"): bestanden met nulbytes of veel stuurtekens in de eerste 8 KB zijn binair; bestanden groter dan 1 MB worden overgeslagen. De uitkomst wordt per bestand onthouden zolang de zip geladen is.
- De datum en tijd komen uit de zip-metadata (DOS-tijdstempel) en worden getoond zoals ze zijn opgeslagen, zonder tijdzoneomrekening. De resolutie is 2 seconden; getoond wordt tot op de minuut.
- Lange regels worden afgebroken zodat niets buiten de pagina valt. Pagina-indeling: A4, staand, lettertype Courier.
- De syntax highlighting is gemaakt voor Python en wordt op alle bestanden toegepast. Zet het uit voor andere talen of gewone tekst als de kleuren storen.
- Tekens buiten Latin-1 worden vervangen door `?` (enkele typografische tekens zoals slimme aanhalingstekens en gedachtestreepjes krijgen een ASCII-equivalent), omdat het ingebouwde PDF-lettertype Courier geen volledige Unicode ondersteunt.
- Het logo wordt verkleind tot maximaal 500 px, als PNG opgeslagen (met behoud van transparantie) en getoond in een vak van 18 × 18 mm met behoud van de verhouding.

**Lokale opslag (`localStorage`)**

| Sleutel | Inhoud |
|---|---|
| `ss2pdf` | de instellingen |
| `ss2pdf_logo` | het logo als data-URL (+ afmetingen) |

Een webpagina kan geen bestanden naast zichzelf wegschrijven, daarom wordt het logo in de browser onthouden en niet naast de HTML. Op een andere computer of browser moet je het logo opnieuw kiezen. Het wissen van de browsergegevens wist ook de instellingen en het logo.

**Bekende beperkingen**

- Geen ondersteuning voor andere paginaformaten dan A4.
- Geneste zips worden niet uitgepakt.
- Zeer grote zips of veel grote bestanden kunnen de browser traag maken.

## Licentie

Dit project valt onder [Creative Commons Naamsvermelding-NietCommercieel 4.0 (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.nl). Zie het bestand [`LICENSE`](LICENSE).

- Iedereen mag het gebruiken, delen en erop verder bouwen.
- Wie het aanpast of erop voortbouwt, moet de oorspronkelijke maker vermelden, een link naar de licentie geven en aangeven wat er gewijzigd is.
- Commercieel gebruik is niet toegestaan. Gebruik in het onderwijs valt hier niet onder.

De licentie geldt voor de eigen code. De ingebakken bibliotheken (JSZip en jsPDF) behouden hun eigen licentie.
