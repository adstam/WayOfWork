# PRODUCT_BACKLOG.md — <Projectnaam>

Doorlopend, intern overzicht van alle toekomstige wijzigingen en afgehandelde beslissingen (functionele wensen, technical debt, security en peer-reviewbevindingen). Dit document wordt niet extern gepubliceerd en komt niet in de installatie-zip.

- **Relatie met `ROADMAP.md`:** in de openbare `ROADMAP.md` staan geplande wijzigingen beschreven als User Story. In dit bestand volstaat een korte omschrijving van de gewenste wijziging met eventueel een verwijzing (bijvoorbeeld `ROADMAP.md`, `US-04`) in de kolom `Opmerking`.
- **Relatie met `NEXT_INCREMENT.md`:** `PRODUCT_BACKLOG.md` bevat het volledige overzicht; `NEXT_INCREMENT.md` beschrijft alleen de concrete scope van de eerstvolgende sprint.
- **Relatie met `CHANGELOG_INTERN.md`:** de tabel *Afgehandeld* is geen vervanging van de changelog. De inhoudelijke beschrijving van gerealiseerde wijzigingen staat in `CHANGELOG_INTERN.md`.
- **Relatie met `ARCHITECTURE_APPENDIX.md`:** voor een definitief geaccepteerd risico staat de inhoudelijke afweging in `ARCHITECTURE_APPENDIX.md`. In de tabel *Afgehandeld* staat alleen een korte verwijzing.

De PO is eigenaar van dit document, bepaalt de prioriteit en kan (gemotiveerd) prioriteiten of planning wijzigen. De architect levert doorgaans de inhoud van technische items aan; functionele wensen kunnen ook door de PO worden toegevoegd.

## Velden en waarden

Alle drie de tabellen gebruiken dezelfde zeven kolommen, zodat rijen eenvoudig tussen tabellen kunnen worden verplaatst. Gebruik `-` waar een kolom voor die tabel niet van toepassing is.

- **Type:** `Feature`, `Debt`, `Security`, `Review` (of een ander kort, consistent type).
- **Prio:** `Hoog`, `Midden` of `Laag` — staat los van de status en geeft de volgorde aan waarin open punten worden opgepakt.
- **Sprint:** geplande sprint bij *Gepland*, `-` bij *Open*, of de sprint/versie van afhandeling bij *Afgehandeld*.
- **Status:**
  - *Gepland:* `Gepland` (concrete sprintplanning is vastgesteld).
  - *Open:* `Open` (nog geen sprint; blijft op de lijst om op termijn op te pakken).
  - *Afgehandeld:* `Opgelost` of `Geaccepteerd risico`.
- **Opmerking:** korte verwijzing (`ROADMAP.md` / `US-xx`, `SEC-xx`, `ADR-xx`, `ARCHITECTURE_APPENDIX.md`) of afhankelijkheden tussen items (`Afhankelijk van #12`).

## Gepland

| # | Type | Omschrijving | Prio | Sprint | Status | Opmerking |
|---|---|---|---|---|---|---|

## Open

| # | Type | Omschrijving | Prio | Sprint | Status | Opmerking |
|---|---|---|---|---|---|---|

## Afgehandeld

| # | Type | Omschrijving | Prio | Sprint | Status | Opmerking |
|---|---|---|---|---|---|---|

## Werkwijze

- Nieuwe wijzigingen en ontdekte technical debt worden direct toegevoegd onder **Open** (met `Sprint = -`), geordend op prioriteit.
- Zodra een item een concrete sprint krijgt toegewezen, verplaats je de rij naar **Gepland** met het sprintnummer en `Status = Gepland`.
- Bij het afsluiten van een sprint die een item oplost: verplaats de rij naar **Afgehandeld** met `Status = Opgelost` en het sprint-/versienummer, en leg de wijziging inhoudelijk vast in `CHANGELOG_INTERN.md` (vanaf v1.0.0 voor eindgebruikers ook in `CHANGELOG.md`). Bij een architectuurkeuze hoort een ADR in `ARCHITECTURE_APPENDIX.md`.
- Bij een definitief geaccepteerd risico (niet meer oplossen): leg de inhoudelijke afweging vast in `ARCHITECTURE_APPENDIX.md` en verplaats de rij naar **Afgehandeld** met `Status = Geaccepteerd risico` en een verwijzing in `Opmerking`.
- Controleer na iedere sprint bij het bijwerken van de projectdocumentatie of `ARCHITECTURE.md` en `ARCHITECTURE_APPENDIX.md` nog aansluiten bij de werkelijke implementatie.
- Loop vóór elke publicatie deze lijst door, met extra aandacht voor items onder **Open** en voor regels met `Status = Geaccepteerd risico` onder **Afgehandeld**.
