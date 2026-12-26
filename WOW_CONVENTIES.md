# WOW – Conventies

> Onderdeel van `WAYOFWORK.md`. Inlezen bij een nieuw PHP-bestand, een nieuw taalbestand, een vraag over code- of configuratiestijl, of twijfel over Joomla Core.
> Projectonafhankelijke Joomla-kennis uit de praktijk staat in `JOOMLA_NOTES.md`.

---

## Joomla Core First

Architectuurbeslissingen volgen waar mogelijk de actuele Joomla Core.

- Bootstrapcode, dependency injection en componentinitialisatie worden gebaseerd op vergelijkbare Core-componenten en alleen aangepast wanneer de functionaliteit daarom vraagt.
- Bij twijfel over de Joomla-werkwijze: **eerst de Core onderzoeken, dan ontwerpen.**
- Technische beweringen over Joomla Core worden waar nodig gecontroleerd aan de actuele documentatie of bestaande Core-implementaties.
- Er wordt geen eigen framework of alternatieve architectuur geïntroduceerd wanneer Joomla Core een voorziening biedt.

## Modern Joomla

- Nieuwe code volgt de actuele Joomla Core-conventies.
- Legacy API's worden niet meer geïntroduceerd, tenzij compatibiliteit dit expliciet vereist.
- **Constructor Injection** wordt gebruikt waar Joomla Core dit ondersteunt.
- Duplicatie van code en kennis wordt voorkomen.
- Businesslogica en presentatie blijven gescheiden.

## Ontwerpprincipes

- Nieuwe functionaliteit alleen wanneer die blijvende waarde heeft.
- Geen voorbereidende code zonder direct nut.
- Iedere wijziging is een logisch onderdeel van de uiteindelijke architectuur.
- Configuratie is geschreven voor websitebeheerders, niet voor ontwikkelaars.

## Licentiedocumentatieblok

In Joomla is een licentiedocumentatieblok in ieder PHP-bestand verplicht. Voor StamPlusJ-projecten opent ieder `.php`-bestand met onderstaand blok.

```php
<?php

/**
 * @package     <naam extensie>
 * @subpackage  <onderdeel van de extensie>
 *
 * @copyright   Copyright (C) <jaar> Ad Stam. All rights reserved.
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;
```

Opmerkingen:

- `<jaar>` is het jaar waarin het bestand is aangemaakt. Bij een bestaand bestand wordt het jaartal niet bij iedere sprint aangepast, tenzij de opdrachtgever dat wil.
- Uitzonderingen op `defined('_JEXEC') or die;` (bijvoorbeeld bestanden met een namespace die buiten Joomla worden aangeroepen of een installatiescript) worden per geval beoordeeld en in de sprint vastgelegd.
- Het ontbreken van het blok in een `.php`-bestand is een Definition-of-Done-fout.

## Taalbestanden

- Tijdens de ontwikkeling wordt **uitsluitend** gewerkt in het Nederlandse taalbestand (`nl-NL`), omdat de opdrachtgever daarin het beste communiceert.
- De Engelstalige bestanden (`en-GB`) zijn in de basis aanwezig met het absolute minimum aan regels.
- De overige taalbestanden (`fr-FR`, `de-DE`, `es-ES`) en de volledige `en-GB`-set worden pas vlak voor iedere publicatie aangevuld.
- Deze afspraak voorkomt onnodige vragen over de status van met name de Engelstalige bestanden tijdens de ontwikkelfase. De AI vraagt hier dus niet naar.

## Code-inspectie en controle na implementatie

Na implementatie controleert de AI:

- of de wijzigingen overeenkomen met de afgesproken scope;
- of de bestaande architectuur intact is gebleven;
- of geen onnodige afhankelijkheden of duplicatie zijn geïntroduceerd;
- of relevante bestaande functionaliteit behouden blijft;
- of de projectdocumentatie moet worden bijgewerkt.

De AI maakt duidelijk welke controles daadwerkelijk zijn uitgevoerd en welke de opdrachtgever nog moet uitvoeren. Een code-inspectie geldt niet als een uitgevoerde functionele test.

## Testsoorten

Per sprint stelt de AI vast welke tests relevant zijn. Daarbij wordt onderscheid gemaakt tussen:

| Soort | Betekenis |
|---|---|
| Code-inspectie | Lezen en beoordelen van de code, zonder uitvoering |
| Geautomatiseerde tests | Tests die door een script of tool worden uitgevoerd |
| Installatietests | Installeren, updaten, openen — altijd verplicht bij iedere sprint |
| Functionele tests | Controleren dat de functionaliteit werkt |
| Regressietests | Controleren dat bestaande functionaliteit blijft werken — verplicht bij een versie bedoeld voor publicatie |

De AI rapporteert uitsluitend resultaten van tests die daadwerkelijk zijn uitgevoerd. Kan de AI een test niet uitvoeren, dan wordt dit expliciet vermeld.
