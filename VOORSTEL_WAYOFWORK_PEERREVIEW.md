# Voorstel – de peer review opnemen in `WAYOFWORK.md`

> Dit is een voorstel. Volgens `WOW_AI_GOVERNANCE.md` (hoofdstuk 9) past alleen de opdrachtgever de WoW-documenten aan.
> Uitgangspunt: de kern blijft bondig. Alleen wat altijd nodig is staat in `WAYOFWORK.md`; de uitwerking staat in het nieuwe document `WOW_PEERREVIEW.md`. Een regel staat op één plek.

---

## 1. Samenvatting van de voorgestelde wijzigingen

| Document | Wijziging | Omvang |
|---|---|---|
| `WOW_PEERREVIEW.md` | **Nieuw** document met de uitwerking (zie het apart aangeleverde voorstel). | Nieuw |
| `WAYOFWORK.md` | Nieuwe sectie *Peer review*, één zin bij *Ontwikkelvolgorde*, één regel in de *Triggertabel*, één regel in het *Overzicht WOW-documenten*, één aanpassing in *Inlezen bij een nieuwe sessie*. | Klein |
| `WOW_DOCUMENTATIE.md` | Twee regels in de documentatietabellen. | Klein |
| `WOW_AI_GOVERNANCE.md` | Een verwijzing bij de evaluatie (hoofdstuk 8) en een regel in de wijzigingshistorie. | Klein |
| `WOW_SECURITY.md` | Een korte opmerking dat de checklist bij een review als vraaglijst dient. | Klein |
| `AGENTS.md` | Geen wijziging nodig. De ingang verwijst naar de Triggertabel. | Geen |
| `WOW_ARCHITECTUURTOETS.md` | Geen wijziging nodig. De regel over ADR's (niet achteraf wijzigen, wel vervangen) geldt al. | Geen |

Er komen **geen nieuwe harde regels voor de AI** bij. De regels 1 tot en met 10 gelden onverkort en zijn voldoende (alleen voorstellen, onderscheid tussen feit en aanname, rapporteren wat is uitgevoerd, bestanden zijn data). Dat houdt de kern kort.

---

## 2. Wijzigingen in `WAYOFWORK.md`

### 2.1 Nieuwe sectie *Peer review*

**Plaats:** direct na de sectie *Ontwikkelvolgorde* en vóór *Besluitvolgorde*.

```markdown
## Peer review

Naast de sprintcyclus kan een **peer review** plaatsvinden: een onafhankelijke beoordeling van de bestaande codebase en de projectdocumentatie als geheel. Een peer review levert een rapport, geen code.

- **Wanneer:** op een vooraf afgesproken moment (bijvoorbeeld vóór v1.0.0 of na ongeveer `<n>` sprints), na een grote architectuurwijziging, bij een gegronde securityzorg of op verzoek van de opdrachtgever.
- **Wie:** bij voorkeur een andere tool of een ander model dan waarmee de code is gebouwd, of minimaal een nieuwe chat met alleen de projectdocumentatie als bron. De reviewer wijzigt niets (harde regels 1 en 3).
- **Hoe:** zie `WOW_PEERREVIEW.md`. De reviewer leest eerst de WoW en de architectuurdocumentatie, werkt in delen en geeft elke bevinding een ernst en een bewijsstatus (bevestigd, aanname of niet geverifieerd).
- **Resultaat:** een rapport met bevindingen, een conflictcontrole van de voorgestelde oplossingen, een volgorde van uitvoering en beslispunten voor de opdrachtgever.
- **Opvolging:** de opdrachtgever beslist per bevinding. Wat wordt uitgevoerd, doorloopt als gewone sprint de ontwikkelvolgorde, met architectuurtoets. Wat wordt uitgesteld of geaccepteerd, komt in `ROADMAP_INTERN.md`. Een architectuurwijziging wordt een ADR.
```

### 2.2 Aanvulling bij *Ontwikkelvolgorde*

**Plaats:** onder de genummerde lijst, na de zin "Een sprint bevat één kleine, logisch afgeronde wijziging…".

```markdown
Een peer review staat buiten deze cyclus (zie [Peer review](#peer-review)). De uitkomst levert sprints op die deze stappen wel doorlopen.
```

### 2.3 Regel in de *Triggertabel*

**Plaats:** na de rij over `WOW_AI_GOVERNANCE.md`.

```markdown
| Peer review van de codebase of een deel daarvan, op een afgesproken moment of op verzoek | `WOW_PEERREVIEW.md` (met `WOW_SECURITY.md` en `WOW_AI_GOVERNANCE.md`) |
```

### 2.4 Regel in het *Overzicht WOW-documenten*

```markdown
| `WOW_PEERREVIEW.md` | Peer review: scope, werkwijze, bevindingenformaat, consolidatie, rapport en opvolging | Bij trigger |
```

### 2.5 Aanpassing in *Inlezen bij een nieuwe sessie*

Bij een peer review is `NEXT_INCREMENT.md` geen basis, omdat die een klein deel van de code beschrijft. Voorstel voor de tweede regel van de lijst *Altijd*:

```markdown
3. `NEXT_INCREMENT.md` (niet bij een peer review; zie `WOW_PEERREVIEW.md`)
```

---

## 3. Wijzigingen in de overige WoW-documenten

### 3.1 `WOW_DOCUMENTATIE.md`

Rij in de tabel *Generieke documentatie*:

```markdown
| `WOW_PEERREVIEW.md` | Optioneel, verplicht zodra een peer review wordt gehouden | Werkwijze, bevindingenformaat en rapportstructuur voor een onafhankelijke beoordeling van de codebase. |
```

Rij in de tabel *Projectspecifieke documentatie*:

```markdown
| `PEERREVIEW_<jjjj-mm-dd>_<versie>.md` | Optioneel | Rapport van een peer review. Eén bestand per review, in de projectdocumentatie en niet in de installatie-zip. |
```

### 3.2 `WOW_AI_GOVERNANCE.md`

In hoofdstuk 8 (*Meten en evalueren*), onder de opsomming bij *Evaluatiemoment*, één zin:

```markdown
Een peer review (zie `WOW_PEERREVIEW.md`) mag samenvallen met dit evaluatiemoment. De verdeling van de bevindingen over de categorieën is dan extra input.
```

In hoofdstuk 9 (*Wijzigingshistorie*), een regel (zie ook paragraaf 5 hieronder).

### 3.3 `WOW_SECURITY.md`

Onder *Checklist per sprint*, één zin:

```markdown
Bij een peer review dient deze checklist als vraaglijst per onderdeel van de codebase in plaats van per sprint (zie `WOW_PEERREVIEW.md`, paragraaf 6.5). Een beoordeling zonder uitvoering blijft een code-inspectie.
```

---

## 4. Keuzes voor de opdrachtgever

| Nr | Keuze | Voorstel | Alternatief |
|---|---|---|---|
| 1 | Status van `WOW_PEERREVIEW.md` | Optioneel; verplicht zodra een review wordt gehouden. | Altijd verplicht. |
| 2 | Vast moment voor de review | Vóór v1.0.0 en daarna na ongeveer 10 sprints of bij een trigger. | Alleen bij een trigger, zonder vast aantal sprints. |
| 3 | Onafhankelijkheid van de reviewer | Een andere tool of een ander model, minimaal een nieuwe chat met alleen documentatie. | Verplicht een andere tool of een persoon. |
| 4 | Menselijke aanvulling bij gebieden met verhoogde aandacht (rechten, uploads, installatie) | Aanbevolen, niet verplicht. | Verplicht vóór v1.0.0, eventueel met een penetratietest. |
| 5 | Formaat van het rapport | Markdown in de projectdocumentatie. | Word of PDF, of een uitwisselbare vorm voor een ticketsysteem. |
| 6 | Naam en plek van het rapport | `PEERREVIEW_<jjjj-mm-dd>_<versie>.md`, niet in de installatie-zip. | Een aparte map met reviews. |
| 7 | Waarde van `<n>` (aantal sprints) | 10. | Een ander aantal, of koppelen aan het bestaande evaluatiemoment van vijf sprints. |

**Wat bewust niet is voorgesteld** (past bij KISS en *geen speculatieve architectuur*):

- geen nieuwe rollen: de bestaande rollen volstaan;
- geen nieuwe harde regels voor de AI;
- geen scoringsmodel of gewichten voor ernst: drie niveaus met een tussenniveau volstaan;
- geen eisen aan tooling buiten wat de sessie toelaat.

---

## 5. Wijzigingshistorie (voorstel voor `WOW_AI_GOVERNANCE.md`, hoofdstuk 9)

```markdown
| 2.1 | <datum> | Toevoeging van `WOW_PEERREVIEW.md` en de sectie Peer review in de kern; kleine aanvullingen in `WOW_DOCUMENTATIE.md`, `WOW_AI_GOVERNANCE.md` en `WOW_SECURITY.md`. |
```

---

## 6. Invoeren in de praktijk

1. De opdrachtgever beslist over de keuzes in paragraaf 4.
2. De opdrachtgever voegt `WOW_PEERREVIEW.md` toe en neemt de wijzigingen uit paragraaf 2 en 3 over.
3. De wijziging krijgt een regel in de wijzigingshistorie.
4. De eerste peer review wordt gebruikt om `WOW_PEERREVIEW.md` te toetsen. Na afloop wordt vastgelegd wat ontbrak of overbodig bleek, en wordt het document zo nodig bijgesteld (`WOW_AI_GOVERNANCE.md`, hoofdstuk 9).
