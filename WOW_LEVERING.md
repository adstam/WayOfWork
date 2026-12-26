# WOW – Levering

> Onderdeel van `WAYOFWORK.md`. Inlezen bij het samenstellen van een zip, het bepalen van een versienummer, het bijwerken van de changelog of een release.

---

## Omvang van een sprint

Een sprint bevat één kleine, logisch afgeronde wijziging.

Na iedere sprint is de software:

- syntactisch correct (geen PHP-syntaxfouten, bijvoorbeeld gecontroleerd met `php -l`);
- installeerbaar;
- functioneel testbaar.

## Ontwikkelvolgorde in detail

| Stap | Handeling | Wie |
|---|---|---|
| 1 | Architectuurtoets (`WOW_ARCHITECTUURTOETS.md`) | AI (architect) |
| 2 | Sprintdoel vaststellen | AI en opdrachtgever |
| 3 | Gewijzigde bestanden bepalen | AI |
| 4 | Implementatie | AI (developer) |
| 5 | Nieuwe installatie-zip samenstellen | Opdrachtgever (PO/SM), zie hieronder |
| 6 | Installeren | Opdrachtgever |
| 7 | Testen | Opdrachtgever; AI voor zover mogelijk |
| 8 | Accepteren of verwerpen | Opdrachtgever |
| 9 | Projectdocumentatie bijwerken | AI stelt voor, opdrachtgever neemt over |
| 10 | Pas daarna de volgende sprint | |

### Installeren

- In principe altijd als **update** van de vorige versie.
- Regelmatig wordt ook een **schone installatie** getest, om te controleren dat die hetzelfde resultaat geeft.
- Installatieproblemen zijn sprintwerk. De sprint is pas afgerond wanneer de extensie zonder fouten installeert, zonder fouten opent en de basisfunctionaliteit werkt.

## Bestandslevering

- Per sprint worden **uitsluitend de bestanden geleverd die daadwerkelijk wijzigen.**
- **Complete, losse bestanden** hebben de voorkeur.
- Een installeerbare zip of een push naar de GitHub-repository wordt alleen geleverd wanneer de opdrachtgever dat specifiek aangeeft, en alleen voor zover de tool dit technisch kan.
- Exacte regelwijzigingen worden alleen beschreven wanneer dat aantoonbaar eenvoudiger is.
- Bij iedere levering staat een lijst van wat is toegevoegd, gewijzigd, verwijderd en hernoemd.

## Samenstellen van de zip

- Er wordt een Python-script gebruikt dat:
  1. om het nieuwe versienummer vraagt;
  2. dat versienummer vastlegt in het manifestbestand (`<extensienaam>.xml`);
  3. een backup maakt van de vorige versie.
- Het samenstellen van de zip wordt normaal gedaan door de PO/SM (opdrachtgever).
- Alleen wanneer in één increment veel codebestanden worden geleverd, kan de AI worden gevraagd dit te faciliteren, mits de tool daartoe in staat is. De AI vermeldt dan wat hij daadwerkelijk heeft gedaan.

## Versiebeheer

Tijdens de ontwikkeling wordt een projectgerichte versienummering gebruikt.

```
0.<Sprint>.<Increment>
```

- **0** is de ontwikkelstatus (nog geen publieke release).
- **Sprint** is het nummer van de hoofdsprint.
- **Increment** is de geaccepteerde tussensprint binnen de hoofdsprint.

| Versie | Betekenis |
|---|---|
| 0.5.1 | Eerste geaccepteerde increment van Sprint 5 |
| 0.5.2 | Tweede geaccepteerde increment van Sprint 5 |
| 0.6.1 | Eerste geaccepteerde increment van Sprint 6 |

Iedere increment is een volledig werkende en testbare versie.

## Na een geaccepteerde sprint

- `CHANGELOG_INTERN.md` wordt aangevuld met het resultaat van de sprint, inclusief de regels voor AI-registratie en resultaat (zie `WOW_AI_GOVERNANCE.md`).
- De vorige versie wordt gearchiveerd, zodat teruggaan mogelijk blijft.
- Is een ADR nodig, dan wordt die toegevoegd (zie `WOW_ARCHITECTUURTOETS.md`).

## Eerste publieke release

Na afronding van alle geplande ontwikkelsprints wordt de laatste ontwikkelversie gepubliceerd als:

```
1.0.0
```

Vanaf dat moment volgt de component Semantic Versioning (SemVer), en worden `README.md` en `CHANGELOG.md` (release notes voor eindgebruikers) verplicht. Voor de publicatie worden de overige taalbestanden aangevuld (zie `WOW_CONVENTIES.md`).
