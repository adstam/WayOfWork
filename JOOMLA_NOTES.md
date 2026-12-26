# JOOMLA_NOTES.md

> Projectonafhankelijk naslagwerk met in de praktijk geverifieerde Joomla-valkuilen. Dit bestand bevat geen projectspecifieke architectuur, sprintinformatie of procesregels; omwille van overzicht en onderhoud wordt het in dezelfde map als de WoW-documenten beheerd.
>
> Voeg alleen nieuwe notities toe wanneer ze tegen Joomla Core-broncode of -documentatie zijn geverifieerd en bruikbaar zijn voor meerdere Joomla-projecten.

---

## 1. Manifestbestandsnamen en Joomla's PSR-4-namespace-kaart

Joomla's installer scant een extensie-zip op elk XML-bestand met een `<extension>`-root en accepteert vrijwel elke manifestbestandsnaam. De PSR-4-namespace-kaart (`administrator/cache/autoload_psr4.php` e.d.) wordt echter **apart** opgebouwd door de mapstructuur op schijf af te lopen, en verwacht een vaste naamgevingsconventie per extensietype:

| Extensietype | Verwachte manifestbestandsnaam |
|---|---|
| component | `com_<naam>.xml` (of `<naam>.xml`) |
| module | `mod_<naam>.xml` |
| plugin | `<naam>.xml` — **zonder** `plg_`- en group-prefix (dus niet `plg_system_<naam>.xml`) |

Wijkt het manifestbestand van deze conventie af (met name bij plugins), dan installeert de extensie zonder foutmelding, maar wordt de namespace nooit in de PSR-4-kaart opgenomen. Resultaat: `Class "..." not found` bij het eerste gebruik, ook na een schone herinstallatie of het legen van de cache.

## 2. Nieuwe mappen en media in het manifest

Nieuwe bestanden en mappen moeten altijd expliciet worden opgenomen in het installatiemanifest (`*.xml`); alles wat ontbreekt wordt niet geïnstalleerd. Voor media-bestanden gebruik je het aparte `<media>`-blok:

```xml
<media destination="com_<naam>" folder="media">
    <folder>css</folder>
    <folder>js</folder>
</media>
```

## 3. Package-extensies (`pkg_...`)

Een package-manifest (`<extension type="package">`) declareert in `<files>` welke sub-extensie-zips worden meegeïnstalleerd, elk met een eigen `type`/`group`/`client`-combinatie. Let op twee valkuilen:

- Pak in een build-script niet de volledige bronmap van sub-extensies uit **naast** hun zips in de package-zip. Dat maakt het pakket onnodig groot en foutgevoelig, omdat Joomla per `<file>`-regel de zip uitpakt.
- De `type`/`group`/`client`-attributen in het `<files>`-blok van het package-manifest moeten **exact** overeenkomen met wat in het manifest van de betreffende sub-extensie staat. Een mismatch (bv. een module die als plugin gedeclareerd staat) kan moeilijk te herleiden installatie- of runtimefouten veroorzaken.

## 4. Een module buiten zijn normale renderpositie draaien

Wie bewust afwijkt van Joomla's standaard renderpad neemt zelf de verantwoordelijkheid over voor al het impliciete gedrag dat die standaardroute normaliter regelt.

Om een specifieke module-instantie (een `#__modules`-rij) server-side te renderen buiten een gewone pagina-positie (bv. voor een AJAX-endpoint of preview) biedt Joomla Core (4.0+) een publieke API:

```php
ob_start();
$app->bootModule($moduleRow->module, 'site') // of 'administrator'
    ->getDispatcher($moduleRow, $app)
    ->dispatch();
$html = ob_get_clean();
```

**Let op (ontbrekende taalbestand-fallback):** `AbstractModuleDispatcher::loadLanguage()` probeert uitsluitend de centrale taalmap (`$basePath`, standaard `JPATH_BASE`) en mist de fallback naar de eigen `/language`-map van de module die `ModuleHelper::renderModule()` wél uitvoert:

```php
$lang->load($module->module, JPATH_BASE)
    || $lang->load($module->module, JPATH_BASE . '/modules/' . $module->module);
```

Heeft een module zijn taalbestanden uitsluitend in de eigen `/language`-map staan, dan verschijnen strings als kale taalsleutel. Voer deze dubbele `load()`-poging dus altijd expliciet uit vóór `dispatch()`, bij voorkeur via een herbruikbare helper.

## 5. `config.xml`: geen `<fields name="params">`-wrapper

Bij een losstaand `administrator/components/com_<naam>/config.xml` (root `<config>`, voor de Opties-pagina van een component) horen de velden rechtstreeks onder `<fieldset>`:

```xml
<config>
    <fieldset name="basic" label="...">
        <field name="..." .../>
    </fieldset>
</config>
```

Wrap de velden **niet** in `<fields name="params">`, tenzij de configuratie naast de parameters ook losse detailvelden bevat. Doe je dat toch, dan post het formulier `jform[params][veldnaam]` in plaats van `jform[veldnaam]` en worden instellingen een laag te diep opgeslagen (`{"params":{"veldnaam":"waarde"}}`). `ComponentHelper::getParams()->get('veldnaam')` vindt de waarde dan nooit en valt stil terug op de defaultwaarde, zonder foutmelding.

## 6. `NOT NULL` op een kolom betekent niet "verplicht voor de gebruiker"

Joomla zet op vrijwel elke tekstkolom in zijn kerntabellen (`#__users`, `#__contact_details`, enz.) standaard `NOT NULL DEFAULT ''`, ook op optionele velden. Dat is een defensieve databaseconventie; de functionele verplichting staat in de form-XML (`required="true"`) en wordt afgedwongen door de Form-/Model-laag.

Bouw een verplicht-controle dus op basis van de form-XML via Joomla's `Form`-API, niet op basis van kolomdefinities. Kies bij componenten met meerdere formulieren (zoals `com_users`) bewust één canoniek formulier — bij twijfel het **beheerformulier** (bv. `com_users.user`), niet het site-/zelfbedieningsformulier dat velden zoals `username` kan weglaten.

## 7. `Form::validate()` en de grens bij custom fields (`com_fields`)

Joomla's `Form::validate()` (`libraries/src/Form/Form.php`) toetst naast `required` ook het `validate="..."`-attribuut via de bijbehorende Rule-klasse (`libraries/src/Form/Rule/*.php`, bv. `EmailRule`, `UrlRule`, `CalendarRule`). Wie buiten Joomla's Model/Table-laag om naar core-tabellen schrijft, krijgt met één `Form::validate()`-aanroep zowel verplichte-veld- als type-/formaatvalidatie — mits het volledige record (bestaande én gewijzigde waarden) wordt aangeboden.

**Uitzondering:** voor custom fields (`com_fields`) biedt Joomla zelf géén vergelijkbare structurele type-/formaatvalidatie, alleen `required` (kolom `#__fields.required`). Houd rekening met deze platformgrens voordat je daar eigen validatie bovenop ontwerpt.

## 8. Formulier van een andere component laden (`JPATH_COMPONENT`-valkuil)

Het formulier van een andere component ophalen via `bootComponent()->getMVCFactory()->createModel()->getForm()` faalt met `RuntimeException: Form::loadForm could not load file`. Oorzaak: `Form::loadForm()` zoekt het XML-bestand relatief aan `JPATH_COMPONENT`, en die constante wijst naar de component van het **huidige request**, niet naar de aangeroepen doelcomponent.

**Oplossing:** laad het formulier rechtstreeks via een expliciet bestandspad:

```php
$form = \Joomla\CMS\Form\Form::getInstance(
    'unieke.cache.naam',
    JPATH_ADMINISTRATOR . '/components/com_users/forms/user.xml'
);
```

Dit levert bovendien de statische formulierdefinitie op, niet een tijdens rendering door plugins of ACL aangepaste variant.

## 9. Geneste sub-arrays in `jform`-invoer

Wanneer een formulierveld een array van sub-arrays post (bv. `naam[item1][a]`, `naam[item1][b]`, `naam[item2][a]`), kan Joomla's array-filter op `getInput()->get('jform', [], 'array')` deze structuur afkappen of leegfilteren voordat de code hem ziet. Structureer herhaalde waarden die via `jform` gelezen worden daarom **plat** per waarde (bv. `naam_item1_a`, `naam_item1_b`).