# WOW – Architectuurtoets en besluitvastlegging

> Onderdeel van `WAYOFWORK.md`. Wordt bij iedere sprint gebruikt, vóór de implementatie.

---

## Principe

Voordat code wordt geschreven, wordt vastgesteld dat de voorgestelde oplossing past binnen de architectuur.

Blijkt tijdens een sprint dat een wijziging niet past, dan wordt **eerst de architectuur besproken** en pas daarna code ontwikkeld.

De uitkomst van de toets bepaalt welke bestanden tijdens de sprint gewijzigd mogen worden.

---

## De toets

### 1. Sprintscope

- Wat is het doel van de sprint?
- Past de sprint binnen `NEXT_INCREMENT.md`?
- Wordt uitsluitend gerealiseerd wat binnen de scope van de sprint valt?

### 2. Architectuurlagen

Per laag wordt vastgesteld of een wijziging noodzakelijk is. Alleen de noodzakelijke lagen worden gewijzigd.

| Architectuurlaag | Wijziging |
|---|---|
| Manifest (`<extensienaam>.xml`) | Ja / Nee |
| Installatiebestanden | Ja / Nee |
| Services / Dependency Injection | Ja / Nee |
| Controller | Ja / Nee |
| Model / Repository | Ja / Nee |
| View | Ja / Nee |
| Template | Ja / Nee |
| Media (CSS / JavaScript / Images) | Ja / Nee |
| Taalbestanden | Ja / Nee |
| Configuratie | Ja / Nee |
| Database | Ja / Nee |

### 3. Gevolgen voor installatie

Controleer of de sprint gevolgen heeft voor:

- nieuwe bestanden;
- nieuwe mappen;
- verwijderde bestanden;
- hernoemde bestanden;
- wijzigingen in `<extensienaam>.xml`;
- database-installatie of -update;
- update vanaf de vorige versie.

### 4. Achterwaartse compatibiliteit

Controleer of een update vanaf de vorige versie zonder handmatige acties mogelijk blijft.

### 5. Architectuurprincipes

Bevestig dat de sprint voldoet aan de uitgangspunten uit `ARCHITECTURE.md`:

- KISS;
- No Speculative Architecture;
- Single Responsibility;
- Joomla Core-conventies;
- de bestaande architectuur blijft leidend.

### 6. Security en governance (toegevoegd)

- Is `WOW_SECURITY.md` van toepassing? Zo ja: welke aandachtsgebieden?
- Wordt een nieuwe afhankelijkheid geïntroduceerd? Zo ja: opdrachtgever beslist (zie `WOW_AI_GOVERNANCE.md`).
- Raakt de sprint een gebied met verhoogde reviewaandacht (autorisatie, migraties, uploads, installatiescript, verwijderen van data)?

### Resultaat

De AI legt het resultaat kort vast, bijvoorbeeld in de sprintoplevering: geraakte lagen, te wijzigen bestanden, installatiegevolgen, relevante WOW-documenten en eventuele voorgestelde ADR. De opdrachtgever keurt dit goed vóórdat de implementatie begint.

---

## Architecture Decision Records (ADR's)

Geaccepteerde architectuurbesluiten worden vastgelegd in het hoofdstuk ADR van `ARCHITECTURE_APPENDIX.md`, met een genummerde inhoudsopgave.

- Een architectuurwijziging wordt eerst gemotiveerd en voorgelegd aan de opdrachtgever.
- Een geaccepteerde ADR wordt **niet met terugwerkende kracht gewijzigd.**
- Wordt een eerder besluit herzien, dan wordt een nieuwe ADR toegevoegd die de vorige expliciet *supersedet*. Beide ADR's verwijzen naar elkaar.
- Is een besluit genomen tegen het bezwaar van de AI in, dan wordt dat bezwaar kort opgenomen onder "Consequenties".

### Sjabloon

```markdown
### ADR-<nummer>: <korte titel>

- **Status:** Voorgesteld | Geaccepteerd | Vervangen door ADR-<nummer> | Verworpen
- **Datum:** <datum>
- **Sprint:** <versie>
- **Vervangt:** ADR-<nummer> (indien van toepassing)

**Context**
Welk probleem of welke keuze speelt er? Welke Core-conventie of bestaande architectuur is relevant?

**Besluit**
Wat is besloten?

**Overwogen alternatieven**
Welke alternatieven zijn bekeken en waarom zijn ze niet gekozen?

**Consequenties**
Wat verandert er, wat wordt lastiger, welke risico's of bezwaren zijn er?
```
