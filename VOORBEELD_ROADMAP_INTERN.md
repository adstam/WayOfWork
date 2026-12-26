# ROADMAP_INTERN.md — SimpleHub

Doorlopend logboek van bekende technical debt en openstaande functionele wensen. Nieuwe debt wordt hier
toegevoegd zodra hij ontstaat of wordt ontdekt — niet pas achteraf. Elke regel verwijst naar de sprint
waarin hij wordt opgepakt (kolom "Sprint"); `-` betekent nog niet gepland.

Status-waarden: **gepland**, **geprioriteerd**, **open**, **opgelost** — hieronder verdeeld over drie tabellen. Indeling:
een item staat onder **Gepland/Geprioriteerd** zodra er een concrete, besloten sprint aan hangt óf er door de PO al een besluit is genomen over de te volgen volgorde van verwerken; 
staat de sprint nog op `-`, dan staat het onder **Open**.

De indeling van dit bestand is opgesteld tijdens Sprint 18 (technische inventarisatie, zie
`CHANGELOG_INTERN.md`). De opzet volgt het `ROADMAP_INTERN.md`-voorbeeld van ContactExtensions. Een
aantal punten is met terugwerkende kracht vastgelegd (tabel **Opgelost**), zodat de historie vanaf dit
eerste document compleet is.

De PO is eigenaar van dit document en bepaald de prioriteit en kan (gemotiveerd) prioriteiten of planning wijzigen. 
De architect levert normaal gesproken de inhoud van de items aan (zowel probleem opmschrijving als oplossing). Functionele wensen kunnen ook door de PO op de lijst worden gezet.


## Gepland/Geprioriteerd

*Geen openstaande geplande of geprioriteerde items op dit moment.*

## Open

| # | Omschrijving | Locatie | Sprint | Status |
|---|---|---|---|---|

## Opgelost

| # | Omschrijving | Locatie | Sprint | Status |
|---|---|---|---|---|

## Werkwijze

- Nieuwe technical debt wordt hier toegevoegd zodra hij ontstaat — ook als de sprint waarin hij wordt
  opgelost nog niet vaststaat (sprint = `-`, tabel **Open**).
- Bij het afsluiten van een sprint die een item oplost: het item verplaatsen naar de tabel **Opgelost**
  en een regel toevoegen aan `CHANGELOG_INTERN.md` (vanaf v1.0.0: ook aan `CHANGELOG.md`, zie
  `WAYOFWORK.md`). Bij een architectuurkeuze die daarbij hoort: een ADR toevoegen aan
  `ARCHITECTURE_APPENDIX.md`.
- Zodra een item een concrete, besloten sprint krijgt toegewezen: verplaatsen naar **Gepland**.
- Na iedere sprint wordt bij het bijwerken van de projectdocumentatie ook expliciet gecontroleerd of
  `ARCHITECTURE.md`/`ARCHITECTURE_APPENDIX.md` nog aansluiten bij de werkelijke implementatie (zie
  item #6 hierboven — dit werd vóór Sprint 18 een aantal sprints niet gedaan).
- Vóór elke publicatie (sprint 28/29) wordt deze lijst doorgenomen, met extra aandacht voor items zonder
  toegewezen sprint (tabel **Open**).

## Sprintnummering

Indien nodig toelichting op afwijkende sprintnummering

---
