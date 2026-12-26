# WOW – Projectdocumentatie

> Onderdeel van `WAYOFWORK.md`. Inlezen wanneer duidelijk moet zijn welke projectdocumenten bestaan, of wanneer een document wordt aangemaakt of bijgewerkt.

---

## Uitgangspunten

- De projectdocumentatie is de **bron van waarheid.** Eerdere gesprekken, aannames en algemene AI-kennis zijn hieraan ondergeschikt.
- Na iedere afgeronde sprint wordt de documentatie bijgewerkt. Minimaal betreft dit `CHANGELOG_INTERN.md` en, indien van toepassing, één of meer nieuwe ADR's in het hoofdstuk ADR van `ARCHITECTURE_APPENDIX.md`.
- Een regel staat op één plek. Wijzigt iets, dan wordt het op die plek aangepast en verwijzen andere documenten ernaar.
- Wat belangrijk is, staat in een document en niet alleen in een gesprek.

## Generieke documentatie (projectonafhankelijk)

| Bestand | Status | Doel |
|---|---|---|
| `WAYOFWORK.md` | Verplicht | Kern van de werkwijze en samenwerking. Wordt altijd ingelezen. |
| `WOW_ARCHITECTUURTOETS.md` | Verplicht | Architectuurtoets en ADR-afspraken. |
| `WOW_SECURITY.md` | Verplicht | Securityafspraken en -checklist. |
| `WOW_CONVENTIES.md` | Verplicht | Joomla-, code-, taal- en licentieconventies. |
| `WOW_LEVERING.md` | Verplicht | Sprintuitvoering, bestandslevering, zip en versiebeheer. |
| `WOW_DOCUMENTATIE.md` | Verplicht | Dit overzicht. |
| `WOW_AI_GOVERNANCE.md` | Verplicht | Data, herkomst, transparantie, review, escalatie en evaluatie bij AI-gebruik. |
| `JOOMLA_NOTES.md` | Optioneel | Projectonafhankelijke Joomla-kennis die tijdens de ontwikkeling is opgedaan. Alleen geverifieerde en in de praktijk bewezen bevindingen. Geen projectspecifieke architectuur of sprintinformatie. Nieuwe bevindingen alleen wanneer ze aantoonbaar waarde hebben voor toekomstige sprints of andere Joomla-projecten. |
| `AGENTS.md` | Optioneel | Korte ingang voor agent-tools die dit bestand automatisch lezen. Verwijst naar `WAYOFWORK.md`, bevat geen eigen regels. |
| `WOW_PEERREVIEW.md` | Optioneel, verplicht zodra een peer review wordt gehouden | Werkwijze, bevindingenformaat en rapportstructuur voor een onafhankelijke beoordeling van de codebase. |

## Projectspecifieke documentatie

| Bestand | Status | Doel |
|---|---|---|
| `ARCHITECTURE.md` | Verplicht | Softwarearchitectuur, ontwerpprincipes en verantwoordelijkheden van de component. |
| `ARCHITECTURE_APPENDIX.md` | Verplicht | Actuele implementatie: inventaris van bestanden, verantwoordelijkheden, afhankelijkheden, status en bekende toekomstige wijzigingen, plus het hoofdstuk Architecture Decision Records (ADR's) met een genummerde inhoudsopgave en de inhoudelijke afweging van geaccepteerde risico's. Vormt samen met `ARCHITECTURE.md` de architectuurdocumentatie. |
| `CHANGELOG_INTERN.md` | Verplicht | Alle functionele en technische wijzigingen tijdens de ontwikkeling, inclusief AI-registratie en sprintresultaat. Alleen voor het ontwikkelteam, niet openbaar. |
| `NEXT_INCREMENT.md` | Verplicht | Doel, scope en achtergrond van de eerstvolgende sprint, de verwachte werkzaamheden en eventuele aanvullende bestanden die nodig zijn. |
| `CHANGELOG.md` | Vanaf v1.0.0 | Release notes op hoofdlijnen voor eindgebruikers. Geen technische implementatiedetails. |
| `README.md` | Vanaf v1.0.0 | Functionaliteit, installatie en gebruik, voor eindgebruikers. Tijdens de ontwikkelfase is `ARCHITECTURE.md` de primaire projectdocumentatie. |
| `ROADMAP.md` | Optioneel | Verwachte toekomst van het project: geplande releases, waarschijnlijke ontwikkelingen en gebruikerswensen (User Stories). Bestaat alleen als er inhoud is. |
| `PRODUCT_BACKLOG.md` | Optioneel | Interne, geordende lijst van alle toekomstige wijzigingen (functionele wensen met korte verwijzing naar `ROADMAP.md`, technical debt, security en reviewbevindingen) en afgehandelde items (opgelost of geaccepteerd risico met verwijzing naar `ARCHITECTURE_APPENDIX.md`). De eerstvolgende sprint staat in `NEXT_INCREMENT.md`. Niet extern gepubliceerd. |
| `README_NOTES.md` | Optioneel | Verzamelbestand voor eindgebruikersteksten die later in `README.md` terechtkomen. Alleen wanneer de tekst niet vanzelf uit de verplichte documentatie volgt. |
| `PEERREVIEW_<jjjj-mm-dd>_<versie>.md` | Optioneel | Rapport van een peer review. Eén bestand per review, in de projectdocumentatiemap 'peerreviews' en niet in de installatie-zip. |

## Wat de AI na iedere sprint voorstelt

- een aanvulling op `CHANGELOG_INTERN.md` (functioneel, technisch, AI-regel, resultaatregel);
- een nieuwe ADR wanneer een architectuurbesluit is genomen of herzien;
- een bijwerking van de bestandsinventaris in `ARCHITECTURE_APPENDIX.md` wanneer bestanden zijn toegevoegd, verwijderd of hernoemd;
- een aanpassing van `NEXT_INCREMENT.md` voor de volgende sprint;
- een nieuwe bevinding voor `JOOMLA_NOTES.md`, alleen wanneer deze geverifieerd is en projectonafhankelijk bruikbaar;
- een melding wanneer een WOW-document ontoereikend bleek (zie `WOW_AI_GOVERNANCE.md`, hoofdstuk Herziening).

De opdrachtgever neemt wijzigingen over of past ze aan. De AI wijzigt documentatie niet zelfstandig buiten de sprintscope.
