# WOW – AI-governance

> Onderdeel van `WAYOFWORK.md`. Inlezen wanneer de trigger in de Triggertabel van de kern geldt.
> Dit document regelt de afspraken rond het gebruik van AI die buiten de code zelf vallen: data, herkomst, transparantie, toetsing, escalatie en evaluatie.
>
> Dit document is geen juridisch advies. Waar juridische vragen spelen (auteursrecht, privacywetgeving, licenties) beslist de opdrachtgever, zo nodig na raadpleging van een deskundige.

---

## 1. Tool- en modelregistratie

Resultaten kunnen per tool en per modelversie verschillen. Daarom wordt vastgelegd wat is gebruikt.

**Per sprint** wordt in `CHANGELOG_INTERN.md` één regel opgenomen:

```
AI: <tool> / <model of versie, voor zover bekend> / <datum>
```

- De opdrachtgever noteert dit. De AI vermeldt model en versie alleen wanneer hij die zeker weet en verzint ze niet.
- Bij het wisselen van tool of model: zie [Continuïteit en toolwissel](#7-continuïteit-en-toolwissel).
- Controleer bij een nieuwe tool of data uit gesprekken wordt gebruikt voor training, en stel dit zo in dat dit niet gebeurt wanneer de tool die keuze biedt. Leg de keuze vast in de registratie hieronder.

| Tool | Accounttype | Training op eigen data | Gecontroleerd op |
|---|---|---|---|
| Google AI Studio | Gemini Helium | onbekend | 2026-12-26 |
| Claude | Sonnet 5.6 Medium | onbekend | 2026-12-26 |

---

## 2. Data en vertrouwelijkheid

Alles wat in een gesprek, upload of repository-koppeling met de AI wordt gedeeld, verlaat de eigen omgeving. Deel daarom alleen wat nodig is voor de sprint.

### Classificatie

| Categorie | Voorbeelden | Regel |
|---|---|---|
| **Groen** | Eigen broncode van de extensie, projectdocumentatie, publieke Joomla-documentatie, anonieme foutmeldingen | Mag worden gedeeld. |
| **Oranje** | Logbestanden, database-structuur uit een echte site, schermafbeeldingen van beheeromgevingen, configuratie van een testsite | Alleen delen na het verwijderen of vervangen van namen, domeinen, e-mailadressen, IP-adressen en andere herleidbare gegevens. |
| **Rood** | Wachtwoorden, API-sleutels, tokens, geheime sleutels, `configuration.php`, `.env`-bestanden, productiedatabases en dumps, persoonsgegevens van klanten of gebruikers, contractuele of anderszins vertrouwelijke klantinformatie | **Wordt niet gedeeld.** Gebruik plaatsvervangende (synthetische) testgegevens. |

### Afspraken

- Persoonsgegevens vallen onder de AVG. Deel ze niet met AI-tools zonder dat vooraf is vastgesteld dat dit mag. Standaardaanpak: testgegevens verzinnen.
- De AI **vraagt niet** om rode gegevens. Ziet de AI ze in aangeleverde bestanden, dan meldt hij dat direct en gebruikt ze niet verder.
- Code bevat geen echte geheimen. Gebruik configuratieopties van Joomla of de omgeving, en laat in voorbeelden duidelijke plaatshouders staan.
- Bij twijfel over de categorie geldt de strengere categorie.

### Per ongeluk gedeelde gegevens

1. Meld het direct in de sessie en stop met het delen.
2. Bij geheimen (sleutels, tokens, wachtwoorden): vernieuw of trek ze onmiddellijk in. Verwijderen uit het gesprek is niet voldoende.
3. Bij persoonsgegevens: beoordeel of een meldplicht geldt en handel conform het eigen privacybeleid.
4. Leg het voorval kort vast in `CHANGELOG_INTERN.md`.

---

## 3. Herkomst, licenties en auteursrecht

De extensie wordt uitgebracht onder de GNU General Public License versie 2 of later (zie het licentieblok in `WOW_CONVENTIES.md`).

- **Verantwoordelijkheid:** de opdrachtgever beschouwt alle opgeleverde en geaccepteerde code als zijn eigen bijdrage en draagt de verantwoordelijkheid voor wat wordt gepubliceerd.
- **Zelf schrijven vóór overnemen.** De AI schrijft code voor de gevraagde functionaliteit. Letterlijke overname van omvangrijke stukken externe code, uit Joomla Core of elders, gebeurt alleen met vermelding van de bron en licentie.
- **Bron en licentie benoemen.** Wanneer een voorstel gebaseerd is op een bestaand project, bibliotheek, voorbeeld of Core-bestand, noemt de AI dit en geeft hij aan wat hij van de licentie weet. De AI doet geen uitspraken over licentiecompatibiliteit die hij niet kan onderbouwen en zegt dan dat de opdrachtgever dit moet controleren.
- **Nieuwe afhankelijkheden.** Vóór opname worden vastgesteld: bestaat het pakket echt (AI-tools kunnen pakketten of functies noemen die niet bestaan), wat is de licentie, is de licentie verenigbaar met GPL v2 of later, wordt het onderhouden, en wat zijn de securityimplicaties (zie `WOW_SECURITY.md`). Zonder expliciete goedkeuring van de opdrachtgever komt er geen nieuwe afhankelijkheid.
- **Auteursrechtelijke status van AI-output** verschilt per rechtsgebied en is niet in alle gevallen zeker. Ga er niet van uit dat de status van AI-gegenereerde code identiek is aan die van handmatig geschreven code. Dit is een reden om de AI-betrokkenheid vast te leggen (zie hieronder).

---

## 4. Transparantie en traceerbaarheid

Het moet achteraf te zien zijn welke wijzigingen met AI-ondersteuning tot stand zijn gekomen.

- Iedere sprint krijgt de AI-regel in `CHANGELOG_INTERN.md` (zie [Tool- en modelregistratie](#1-tool--en-modelregistratie)).
- Bij gebruik van Git: neem in de commitbeschrijving een regel op, bijvoorbeeld `AI-assisted: <tool / model>`.
- Wijzigingen die door de AI zijn voorgesteld maar door de opdrachtgever zijn aangepast, worden niet apart gemarkeerd. Het gaat om de sprint, niet om het afzonderlijke regelniveau.
- Wordt de extensie extern gepubliceerd of in opdracht gemaakt, dan beslist de opdrachtgever of en hoe AI-gebruik wordt vermeld, passend bij afspraken met de afnemer.

---

## 5. Review en acceptatie door de opdrachtgever

De AI geeft een onderbouwd opleveradvies. De opdrachtgever beslist. Om te voorkomen dat acceptatie een formaliteit wordt, geldt de volgende werkwijze.

### Standaardchecklist per sprint

- [ ] Het sprintdoel uit `NEXT_INCREMENT.md` is gehaald, niet meer en niet minder.
- [ ] De lijst van gewijzigde bestanden komt overeen met de uitkomst van de architectuurtoets.
- [ ] De AI heeft gerapporteerd wat is uitgevoerd en wat niet. Alles wat nog openstaat, is door de opdrachtgever uitgevoerd.
- [ ] Update vanaf de vorige versie geïnstalleerd; extensie opent zonder fouten.
- [ ] De nieuwe of gewijzigde functionaliteit is zelf geprobeerd, ook met een onverwachte invoer.
- [ ] Regressiecontrole op de basisfunctionaliteit (verplicht bij een versie die bedoeld is voor publicatie).
- [ ] De securityafweging van de AI is gelezen en bevindingen zijn afgehandeld of bewust geaccepteerd.

### Verhoogde aandacht

Bij onderstaande wijzigingen leest de opdrachtgever de code zelf extra kritisch door of vraagt de AI om een nadere toelichting per onderdeel:

- autorisatie, toegangscontrole en gebruikersrechten;
- database-installatie, updates en migraties;
- verwerking van bestanden en uploads;
- installatiescript en manifest;
- alles wat gegevens verwijdert of overschrijft;
- nieuwe afhankelijkheden.

### Afwijzen

Een sprint wordt afgewezen met een korte reden. De reden wordt gekoppeld aan een categorie (zie [Meten en evalueren](#8-meten-en-evalueren)). Afwijzen is geen falen, het is onderdeel van de werkwijze.

---

## 6. Meningsverschil, escalatie en fouten

### Meningsverschil tussen AI en opdrachtgever

1. De AI legt zijn bezwaar kort en onderbouwd voor, met het risico en een alternatief.
2. De opdrachtgever beslist. Voor de volgorde van afwegen zie "Besluitvolgorde" in de kern.
3. Neemt de opdrachtgever een besluit dat de AI een architectuur- of securityrisico vindt, dan wordt dat vastgelegd: bij architectuur als ADR (met het gesignaleerde bezwaar onder "Consequenties"), bij security met de inhoudelijke afweging als bewust geaccepteerd risico in `ARCHITECTURE_APPENDIX.md`, plus een verwijzing onder *Afgehandeld* in `PRODUCT_BACKLOG.md` (en kort in `CHANGELOG_INTERN.md`).
4. Daarna voert de AI het besluit uit. Het bewust accepteren van een restrisico is een expliciet sprintbesluit van de opdrachtgever; stilzwijgend niet behandelen of beveiligingsmaatregelen ongemeld weglaten is geen optie. De harde regels over rode data (hoofdstuk 2) worden nooit door een sprintbesluit opgeheven.

### Fout ontdekt na acceptatie

1. Vaststellen wat er misgaat en sinds welke versie.
2. Zo nodig terug naar de vorige, gearchiveerde versie (zie `WOW_LEVERING.md`).
3. De correctie is een eigen sprint met eigen architectuurtoets en volgt dezelfde werkwijze, ook als hij klein is.
4. Leg in `CHANGELOG_INTERN.md` vast wat de oorzaak was en wat de werkwijze had kunnen voorkomen. Is dat een gat in de WoW, dan wordt die aangepast (zie [Herziening](#9-herziening-van-deze-werkwijze)).

### Onzekerheid bij de AI

Weet de AI iets niet zeker, dan zegt hij dat. Raadt hij, dan benoemt hij dat als aanname. Wanneer de opdrachtgever merkt dat de AI structureel zekerheid veinst (bijvoorbeeld niet-bestaande Joomla-API's noemt), is dat een evaluatiepunt en reden voor extra controle aan de actuele documentatie.

---

## 7. Continuïteit en toolwissel

De projectdocumentatie, niet het gesprek, is de bron van waarheid. Daardoor kan het werk door een andere sessie, tool of model worden voortgezet.

- **Nieuwe chat per sprint is toegestaan en gewenst** wanneer de lopende chat lang is geworden of de AI afdrijft van de afspraken.
- **Bij wisseling van tool of model:**
  1. Start een nieuwe chat met de standaard inleesset.
  2. Laat de nieuwe tool in eigen woorden de kernregels en de huidige architectuur samenvatten, en controleer die samenvatting.
  3. Reken op een eerste sprint met extra review en een kleine scope.
  4. Registreer de wissel (zie [Tool- en modelregistratie](#1-tool--en-modelregistratie)).
- **Tool niet beschikbaar:** de ontwikkeling pauzeert of gaat handmatig door. Wijzigingen zonder architectuurtoets zijn niet toegestaan, ook niet onder tijdsdruk. Een nog lopende sprint wordt afgerond of expliciet teruggedraaid, niet half gelaten.
- **Afhankelijkheid beperken:** geen kennis die alleen in de chatgeschiedenis staat. Wat belangrijk is, staat in `ARCHITECTURE.md`, de appendix, een ADR, `JOOMLA_NOTES.md` of `CHANGELOG_INTERN.md`.

---

## 8. Meten en evalueren

Doel: zien of de werkwijze werkt, met minimale last. Per sprint wordt in `CHANGELOG_INTERN.md` onderstaand blok van drie regels toegevoegd:

```
Resultaat: <in één keer geaccepteerd | na aanpassing geaccepteerd | afgewezen>
Iteraties: <aantal>
Reden afwijking: <categorie, zie hieronder | n.v.t.>
```

| Categorie | Betekenis |
|---|---|
| Scope | Meer of minder gedaan dan gevraagd |
| Architectuur | Wijkt af van architectuur of Core-conventies |
| Fout | Functioneel foutief of regressie |
| Installatie | Installeert of updatet niet goed |
| Security | Securityprobleem gevonden |
| Misverstand | Opdracht anders begrepen; opdracht onduidelijk |
| Documentatie | Document niet of onjuist bijgewerkt |

**Evaluatiemoment:** na iedere vijf sprints (en na iedere wissel van tool of model) wordt gekeken naar de verdeling:

- Veel *Scope*: het sprintdoel in `NEXT_INCREMENT.md` is te ruim of onduidelijk, of de scoperegel in de kern wordt niet gevolgd.
- Veel *Architectuur*: ontbreken er gegevens in `ARCHITECTURE.md`, of wordt de architectuurtoets overgeslagen?
- Veel *Installatie*: de installatiecontrole eerder in de sprint trekken.
- Veel *Misverstand*: de opdracht of de rolverdeling aanscherpen.

Een evaluatie leidt hooguit tot een kleine aanpassing van de WoW, vastgelegd volgens [Herziening](#9-herziening-van-deze-werkwijze).
Een peer review (zie `WOW_PEERREVIEW.md`) mag samenvallen met dit evaluatiemoment. De verdeling van de bevindingen over de categorieën is dan extra input.

---

## 9. Herziening van deze werkwijze

- Alleen de opdrachtgever past de WOW-documenten aan. De AI mag wijzigingen voorstellen, maar voert ze niet zelfstandig door.
- Iedere wijziging krijgt een regel in de wijzigingshistorie hieronder.
- Een regel staat op één plek. Wijzigt een regel, dan wordt hij op die ene plek aangepast en verwijzingen blijven kloppen.
- Minimaal na iedere vijf sprints wordt gekeken of de kern nog bondig is. Wat nooit meer wordt gebruikt, verdwijnt.

### Wijzigingshistorie

| Versie | Datum | Wijziging |
|---|---|---|
| 2.0 | 2026-12-01 | Opsplitsing in kern en detaildocumenten; toevoeging van AI-governance. |
| 2.1 | 2026-12-06 | Addendum-regeling toegevoegd aan ADR-afspraken in `WOW_ARCHITECTUURTOETS.md`. |
| 2.2 | 2026-12-23 | Toevoeging van `WOW_PEERREVIEW.md` en de sectie Peer review in de kern; kleine aanvullingen in `WOW_DOCUMENTATIE.md`, `WOW_AI_GOVERNANCE.md` en `WOW_SECURITY.md`. |
| 2.3 | 2026-12-26 | `ROADMAP_INTERN.md` vervangen door `PRODUCT_BACKLOG.md` (drie gelijke tabellen: *Gepland*, *Open*, *Afgehandeld*; status `Geprioriteerd` verwijderd en prioriteit losgekoppeld; kolom `Type` toegevoegd, `Locatie / Ref` verwijderd; inhoudelijke afweging van geaccepteerde risico's naar `ARCHITECTURE_APPENDIX.md`) en `VOORBEELD_ROADMAP_INTERN.md` vervangen door `VOORBEELD_PRODUCT_BACKLOG.md`. |
| 2.4 | 2026-12-26 | Tegenstrijdigheden opgelost: rapportlocatie (`projectdocumentatie`), alle `WOW_*.md` verplicht bij peer review, uitzondering `NEXT_INCREMENT.md` in `AGENTS.md` en `WOW_PEERREVIEW.md`, peer review verplicht vóór elke publicatie (PO bepaalt overige momenten), expliciete duiding bewust geaccepteerd risico als sprintbesluit, `Laag tot Midden` verwijderd uit `WOW_PEERREVIEW.md` (7.1 gelijk aan 10.3), label `(toegevoegd)` verwijderd in `WOW_ARCHITECTUURTOETS.md`, zip-levering en installatie-/regressietest aangescherpt, en `VOORSTEL_WAYOFWORK_PEERREVIEW.md` verwijderd. |
| 2.5 | 2026-12-26 | `JOOMLA_NOTES.md` opgeschoond en ingekort tot een projectonafhankelijk naslagwerk met negen geverifieerde Joomla-valkuilen (beheerd in de WoW-map); overzicht in `WAYOFWORK.md` en `WOW_DOCUMENTATIE.md` bijgewerkt. |
