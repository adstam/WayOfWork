# JOOMLA_NOTES.md

> Projectonafhankelijke, geverifieerde Joomla-kennis die tijdens de ontwikkeling van deze extensieset is
> opgedaan. Bedoeld als naslagwerk voor toekomstige Joomla-projecten — niet specifiek voor
> ContactExtensions. Elke notitie is tegen Joomla Core-broncode/-documentatie geverifieerd, niet
> aangenomen. Herkomst (project) staat erbij voor wie de volledige context wil.

---

## Toolbar

De toolbar wordt opgebouwd vanuit de `HtmlView`.

Gebruik hiervoor:

* `ToolbarHelper::title()`
* `ToolbarHelper::preferences()`
* `ToolbarHelper::addNew()`

De toolbar verschijnt alleen wanneer `addToolbar()` wordt uitgevoerd vóór `parent::display()`.

---

## MVC

SimpleHub volgt de standaard Joomla MVC-architectuur.

De `DisplayController` gebruikt:

```text
default_view = dashboard
```

De `Dashboard\HtmlView`:

* bouwt de toolbar op;
* vraagt de Hub op via de Repository;
* activeert de benodigde Web Assets;
* levert de gegevens aan de template.

Businesslogica hoort niet thuis in de View.

---

## Repository

Hubgegevens worden niet rechtstreeks vanuit de View opgebouwd.

Hiervoor wordt een Repository gebruikt.

De Repository:

* laadt de gegevens;
* valideert de gegevens;
* verrijkt de gegevens waar nodig;
* levert één uniforme datastructuur aan de View;
* verwerkt de opslag van de groepsvolgorde.

De Repository vormt daarmee de centrale laag voor Hub-specifieke gegevenslogica.

CRUD-bewerkingen op individuele groepen blijven gebruikmaken van Joomla's `AdminModel`.

---

## Dependency Injection

Onderzocht tijdens Sprint 2.

Niet geïmplementeerd.

Reden:

De Joomla MVCFactory ondersteunt momenteel geen eenvoudige Core-conforme constructor-injectie voor Views.

We kiezen bewust voor de Joomla-architectuur boven een framework-specifieke oplossing.

---

## Web Assets

SimpleHub gebruikt Joomla's Web Asset Manager voor het laden van component-CSS en JavaScript.

De assets worden beschreven in:

```text
media/joomla.asset.json
```

Assets worden vanuit de `HtmlView` geactiveerd via de `WebAssetManager`.

Bijvoorbeeld:

```php
$wa->useStyle('com_simplehub.dashboard.css');
$wa->useScript('com_simplehub.dashboard');
```

Een asset wordt niet rechtstreeks als los `<script>`-bestand in de template opgenomen.

---

## Web Asset dependencies

Een Joomla Web Asset kan afhankelijk zijn van een ander asset.

Voor SimpleHub is de afhankelijkheid:

```text
com_simplehub.dashboard
        │
        ▼
com_simplehub.sortable
```

`com_simplehub.sortable` bevat de SortableJS-library.

Hierdoor hoeft `dashboard.js` SortableJS niet zelf te laden. Joomla zorgt via de Web Asset Registry voor de juiste laadvolgorde.

---

## SortableJS

Voor de drag & drop-functionaliteit van Hubgroepen wordt SortableJS gebruikt.

De externe library bevindt zich in:

```text
media/js/vendor/sortable.min.js
```

De library wordt via `joomla.asset.json` geregistreerd als:

```text
com_simplehub.sortable
```

De component gebruikt hiermee de Joomla Web Asset-infrastructuur in plaats van rechtstreeks losse JavaScript-bestanden aan de pagina toe te voegen.

---

## JavaScript

De component-specifieke drag & drop-logica bevindt zich in:

```text
media/js/dashboard.js
```

Dit bestand wordt geladen via het Web Asset:

```text
com_simplehub.dashboard
```

De JavaScript-laag is verantwoordelijk voor:

* initialiseren van SortableJS;
* detecteren van een gewijzigde groepsvolgorde;
* verzamelen van de groeps-ID's;
* versturen van de nieuwe volgorde via Ajax;
* verwerken van de JSON-response.

De JavaScript-laag bevat geen database-logica.

---

## Drag & Drop

De drag & drop-functionaliteit wijzigt de volgorde van Hubgroepen rechtstreeks vanuit het Dashboard.

De gegevensstroom is:

```text
Dashboard
    │
    ▼
dashboard.js
    │
    ▼
Ajax POST
    │
    ▼
GroupsController::saveOrderAjax()
    │
    ▼
HubRepository::saveGroupOrder()
    │
    ▼
Database
```

Het herschikken van groepen wordt bewust niet via `GroupModel` uitgevoerd.

Het gaat hierbij niet om het wijzigen van één individueel CRUD-record, maar om een collectieve wijziging van de volgorde van meerdere groepen.

---

## Ajax

Voor Ajax-verzoeken vanuit het Dashboard wordt een afzonderlijke controller gebruikt:

```text
GroupsController
```

De controller verwerkt:

```text
saveOrderAjax()
```

De controller:

* ontvangt de groepsvolgorde;
* normaliseert de ontvangen waarden;
* geeft de volgorde door aan `HubRepository`;
* retourneert een `JsonResponse`;
* handelt fouten af.

De controller voert geen directe databasequeries uit.

---

## Ordering

De groepsvolgorde wordt opgeslagen in de bestaande `ordering`-kolom van:

```text
#__simplehub_groups
```

De ontvangen volgorde wordt eerst gevalideerd.

Daarbij wordt gecontroleerd of de ontvangen IDs exact overeenkomen met de gepubliceerde groepen.

Een onvolledige of gemanipuleerde lijst wordt niet opgeslagen.

---

## Database-transacties

Het opslaan van de groepsvolgorde gebeurt binnen een database-transactie.

Dit is noodzakelijk omdat de `ordering`-waarden uniek kunnen zijn.

Bij het rechtstreeks één voor één overschrijven van bestaande waarden kan een tijdelijke duplicate ontstaan.

De ordering-opslag voorkomt dit door de bestaande waarden eerst tijdelijk buiten het normale bereik te plaatsen en daarna de definitieve volgorde toe te kennen.

Bij een fout wordt de volledige transactie teruggedraaid.

Hierdoor blijft de database in een consistente toestand.

---

## Installatie en upgrades

Nieuwe bestanden en mappen moeten altijd worden opgenomen in het installatie-manifest (`*.xml`).

Wanneer een bestand of map niet in het manifest voorkomt, wordt deze niet geïnstalleerd.

Tijdens Sprint 4 leidde dit ertoe dat de nieuwe map `administrator/data` ontbrak na installatie.

Controleer daarom na het toevoegen van nieuwe mappen altijd ook het manifest.

Voor media-bestanden wordt het afzonderlijke:

```xml
<media destination="com_simplehub" folder="media">
```

blok gebruikt.

Daarbinnen worden de benodigde mappen expliciet opgenomen, waaronder:

```text
css
js
```

Hierdoor worden de component-media-bestanden naar de juiste Joomla-mediaomgeving geïnstalleerd.

---

## Manifestbestandsnamen en Joomla's PSR-4-namespace-kaart

Joomla's installer scant een extensie-zip op elk XML-bestand met een `<extension>`-root en accepteert
daarbij vrijwel elke manifestbestandsnaam. De PSR-4-namespace-kaart (`administrator/cache/autoload_psr4.php`
e.d.) wordt echter **apart** opgebouwd door de mapstructuur op schijf af te lopen, en verwacht daarbij een
vaste naamgevingsconventie per extensietype:

| Extensietype | Verwachte manifestbestandsnaam |
|---|---|
| component | `com_<naam>.xml` (of `<naam>.xml`) |
| module | `mod_<naam>.xml` |
| plugin | `<naam>.xml` — **zonder** `plg_`- en group-prefix (dus niet `plg_system_<naam>.xml`) |

Wijkt het manifestbestand van deze conventie af (met name bij plugins: het volledige
`plg_<group>_<naam>.xml` i.p.v. de kale `<naam>.xml`), dan installeert de extensie zonder foutmelding,
maar wordt de namespace nooit in de PSR-4-kaart opgenomen — resultaat: `Class "..." not found` bij het
eerste gebruik, ook na een schone herinstallatie of het handmatig legen van de cache. Dit is dus geen
namespace- of autoload-configuratiefout in de extensie zelf; de oorzaak zit puur in de bestandsnaam.

Gevonden in ContactExtensions.

---

## Package-extensies (`pkg_...`): alleen root + gedeclareerde sub-extensie-zips

Een package-manifest (`<extension type="package">`) declareert in een `<files>`-blok welke sub-extensie-
zips meegeïnstalleerd worden, elk met een eigen `type`/`group`/`client`-combinatie. Twee valkuilen om
expliciet tegen te bouwen/controleren:

* Als een build-script een package-bronmap hetzelfde behandelt als een gewone extensie (alles in de map
  inpakken), belandt de volledige, uitgepakte broncode van elke sub-extensie **naast** hun zips in de
  package-zip — onnodig groot, en foutgevoelig omdat Joomla per `<file>`-regel de zip uitpakt.
* De `type`/`group`/`client`-attributen in het `<files>`-blok van het package-manifest moeten **exact**
  overeenkomen met wat in het manifest van de betreffende sub-extensie zelf staat. Joomla installeert een
  package door per regel de zip uit te pakken **als het opgegeven type**; een mismatch (bv. een module
  die als plugin gedeclareerd staat) is een aannemelijke, moeilijk te herleiden crashoorzaak.

Gevonden in ContactExtensions.

---

## Database-updates

Wijzigingen aan de database verlopen via de standaard Joomla SQL-updatebestanden.

Deze vormen de juiste plaats voor:

* nieuwe tabellen;
* gewijzigde kolommen;
* indexen;
* datamigraties binnen de database.

Opschonen van bestanden of andere PHP-migraties behoort niet tot de SQL-updateprocedure.

Een leeg SQL-updatebestand kan als dummybestand aanwezig zijn wanneer de `<updates>`-structuur van het installatie-/update-manifest al moet worden ondersteund.

---

## Ontwikkeltesten

Tijdens de ontwikkeling zijn twee soorten installatietesten belangrijk.

### Upgrade

Gebruik een upgrade-installatie om te controleren of bestaande installaties probleemloos kunnen worden bijgewerkt.

Hiermee wordt gecontroleerd dat:

* gewijzigde bestanden worden vervangen;
* nieuwe bestanden worden toegevoegd;
* configuratie behouden blijft.

### Schone installatie

Voer daarnaast regelmatig een volledige uninstall gevolgd door een nieuwe installatie uit.

Dit voorkomt dat oude bestanden of mappen een fout maskeren doordat zij zijn blijven staan vanuit eerdere ontwikkelversies.

Met name na:

* herstructurering van mappen;
* verwijderen van bestanden;
* wijzigingen in het installatie-manifest;
* toevoegen van nieuwe media-assets;

is een schone installatie een belangrijk onderdeel van de testprocedure.

---

## Architectuurregel

Wanneer een oplossing afwijkt van de Joomla Core:

**Niet doen.**

SimpleHub volgt de Joomla Core waar mogelijk.

Nieuwe architectuurpatronen worden alleen toegepast wanneer zij een duidelijke meerwaarde hebben én aansluiten bij de Joomla-architectuur.

Voor JavaScript en drag & drop betekent dit bijvoorbeeld dat de Joomla Web Asset Manager wordt gebruikt in plaats van een eigen script-loader of handmatige `<script>`-injectie.

**Aanscherping (ContactExtensions).** Deze regel geldt ook op detailniveau, niet alleen op patroonniveau.
Zodra je bewust van Joomla's standaard renderpad afwijkt — bijvoorbeeld door rechtstreeks
`bootModule()->getDispatcher()->dispatch()` aan te roepen in plaats van het gebruikelijke
`ModuleHelper::renderModule()` — neem je daarmee de verantwoordelijkheid over voor **al** het impliciete
gedrag dat die standaardroute normaliter voor je regelt, niet alleen het deel waarvan je op dat moment
weet dat je het nodig hebt. Zie hieronder ("Een module buiten zijn normale renderpositie draaien") voor
een concreet geval waarin één zo'n impliciet stukje gedrag ontbrak (een taalbestand-fallback) en dat pas
opviel nadat de rest van de functionaliteit al lang goed leek te werken — precies het risico dat "Joomla
First" bedoelt te voorkomen.

---

## Een module buiten zijn normale renderpositie draaien

Om een specifieke module-instantie (een `#__modules`-rij) server-side te renderen zonder dat hij op een
echte pagina-positie staat (bv. voor een AJAX-endpoint of een custom preview), is er **geen** reflectie
op `AbstractModuleDispatcher` nodig. Joomla Core (4.0+) biedt hiervoor zelf een publieke API:

```php
ob_start();
$app->bootModule($moduleRow->module, 'site') // of 'administrator'
    ->getDispatcher($moduleRow, $app)
    ->dispatch();
$html = ob_get_clean();
```

`bootModule()` haalt de module op via dezelfde service-provider/DI-registratie als een normale
positie-render. `getDispatcher()` bouwt daarmee, via de `ModuleDispatcherFactory`, een correct
geconstrueerde `Dispatcher` op voor die specifieke modulerij. `dispatch()` is `public` en doet zelf
`loadLanguage()`, `getLayoutData()` en het includen van de layout (rechtstreeks `echo`/`require`, geen
return-waarde — vandaar de `ob_start()`/`ob_get_clean()`).

**Let op — dit patroon laadt het taalbestand van de module niet op dezelfde manier als een gewone
positie-render.** De `dispatch()`-aanroep hierboven doet zelf `loadLanguage()`, maar
`AbstractModuleDispatcher::loadLanguage()` probeert uitsluitend de centrale taalmap (`$basePath`,
standaard `JPATH_BASE`) en mist de fallback naar de eigen taalmap van de extensie die
`ModuleHelper::renderModule()` (de normale render-route voor een modulepositie) wél standaard uitvoert:

```php
$lang->load($module->module, JPATH_BASE)
    || $lang->load($module->module, JPATH_BASE . '/modules/' . $module->module);
```

Bij een extensie die zijn taalbestanden uitsluitend in de eigen `/language`-map heeft staan (de sinds
Joomla 1.6 aanbevolen methode, zonder kopie in de centrale taalmap), faalt de eerste poging altijd, en
blijft het taalbestand bij dit renderpad ongeladen: strings verschijnen als kale taalsleutel, terwijl
exact dezelfde module op een gewone positie gewoon correct vertaald wordt. Voer bij dit patroon dus altijd
zelf expliciet dezelfde dubbele `load()`-poging uit, vóór de `dispatch()`-aanroep — bij voorkeur via een
eigen, herbruikbare helper, zodat een volgend custom renderpad dit niet opnieuw hoeft uit te schrijven (of
te vergeten).

Dit is een ander mankement dan de "verouderde taalbestand-kopie in de centrale mappen" onder Config.xml
hieronder: dáár bestond de centrale kopie wél, maar was hij verouderd door een deploy-fout; hier ontbreekt
de centrale kopie bewust (extensie-eigen-map-methode) en mist het renderpad simpelweg de stap om dan naar
de extensie-eigen map te kijken. Beide leiden tot hetzelfde symptoom (kale taalsleutel i.p.v. vertaling),
maar de oorzaak en dus de fix zijn verschillend.

Gevonden in ContactExtensions, sprint 19 — ontdekt bij het testen van een security-fix in de modal-render
van een detail-module (`AjaxController::render()`).

---

## Config.xml

Component-opties: config.xml mag geen <fields name="params">-wrapper hebben

Context: bij een losstaand administrator/components/com_xxx/config.xml (root <config>, gebruikt voor de Opties-pagina van een component) horen de velden rechtstreeks onder <fieldset> te staan:
```
xml
<config>
    <fieldset name="basic" label="...">
        <field name="..." .../>
    </fieldset>
</config>
```
Niet wrappen in <fields name="params"> — dat patroon hoort bij een config-vorm die naast de parameters ook nog losse component-detailvelden heeft (bijv. een apart "details"-tabblad) en die expliciet moet aangeven welk deel als params opgeslagen wordt.

Gevolg als je dit toch doet: het formulier dient in bij jform[params][veldnaam] in plaats van jform[veldnaam]. Bij opslaan wordt die hele geneste structuur (inclusief de letterlijke "params"-sleutel) als params-kolom weggeschreven: {"params":{"veldnaam":"waarde"}} in plaats van {"veldnaam":"waarde"}. ComponentHelper::getParams()->get('veldnaam') vindt de waarde dan nooit (zit een laag te diep) en valt altijd stil terug op de meegegeven default — zonder foutmelding, dus lastig te herkennen. Ontdekt in sprint 18 (ContactExtensions #42): kostte meerdere testrondes omdat het gedrag leek op cache-problemen (elders in dezelfde sprint ook twee échte cache/deploy-issues aangetroffen: verouderde manifest-kopie en verouderde taalbestand-kopie in de centrale mappen — zie ook "Een module buiten zijn normale renderpositie draaien" hierboven voor een verwant maar code-pad-gebonden mankement met hetzelfde symptoom).

Vuistregel: geen enkel component in dit project heeft momenteel een apart "details"-tabblad naast de parameters, dus <fields name="params"> hoort hier nooit in een losstaand config.xml voor te komen.

---

## `NOT NULL` op een kolom betekent niet "verplicht voor de gebruiker"

Joomla zet op vrijwel elke tekstkolom in zijn eigen kerntabellen (`#__users`, `#__contact_details`, etc.)
standaard `NOT NULL DEFAULT ''` — ook op puur technische/optionele velden. Dat is een defensieve
databaseconventie, geen signaal dat het veld voor de eindgebruiker verplicht is. Een lege string voldoet
gewoon aan `NOT NULL`. Joomla's échte, functionele verplichting zit in de form-XML (`required="true"`)
en wordt afgedwongen door de Form-/Model-laag **vóórdat** er iets naar de database gaat — niet door de
database zelf. Bouw dus nooit een "is dit verplicht"-check op basis van kolomdefinities; lees de
form-XML (via Joomla's `Form`-API) van het relevante, canonieke formulier.

Let op: `com_users` kent meerdere formulieren (registratie, profiel bewerken op de site, backend
user-edit) die onderling kunnen afwijken op welke velden verplicht zijn — bij hergebruik van dit patroon
moet bewust één canoniek formulier gekozen worden voor de context waarin je zit, niet aangenomen.

**Kies bij twijfel het beheerformulier, niet het site-/zelfbedieningsformulier.** Een site-formulier (bv.
"wijzig mijn profiel") kan velden om UI-redenen weglaten of optioneel maken zonder dat dit iets zegt over
de werkelijke verplichting van dat veld op het record — zo'n formulier toont/vereist bijvoorbeeld
`username` doorgaans niet, terwijl die kolom op recordniveau altijd verplicht én uniek is. Het
beheerformulier (bv. `com_users.user`, hetzelfde formulier als een backend user-edit-scherm) weerspiegelt
doorgaans wél de daadwerkelijke, contextonafhankelijke verplichting van een veld. Kies dus bij twijfel het
beheerformulier als canonieke bron, tenzij er een concrete, onderbouwde reden is om het site-formulier te
gebruiken.

Gevonden in ContactExtensions — een leeg `username`-veld werd, met het site-formulier als bron, ten
onrechte als "niet verplicht" beoordeeld en liep pas op een database-constraint vast in plaats van op een
nette validatiefout.

---

## `Form::validate()` dekt verplichting én type-/formaatvalidatie in één stap

Joomla's `Form::validate()` (`libraries/src/Form/Form.php`) toetst niet alleen het `required`-attribuut
van elk veld, maar voert ook de `validate="..."`-attribuut-regel per veld uit via de bijbehorende
Rule-klasse (`libraries/src/Form/Rule/*.php`, bv. `EmailRule`, `UrlRule`, `CalendarRule`). Wie eigen
opslaglogica bouwt die buiten Joomla's Model/Table-laag om rechtstreeks naar core-tabellen schrijft, kan
dus met één `Form::validate()`-aanroep op het juiste formulier zowel verplichting als
type-/formaatvalidatie krijgen, zonder dat zelf te hoeven bouwen — mits het volledige record (bestaande +
gewijzigde waarden) wordt aangeboden, niet alleen de gewijzigde velden.

**Uitzondering: custom fields (`com_fields`).** Voor custom fields biedt Joomla zelf géén vergelijkbare,
structurele type-/formaatvalidatie — alleen `required` (rechtstreeks als kolom beschikbaar in
`#__fields.required`). Dit is een al langer openstaande, nog altijd niet doorgevoerde wens in de
Joomla-community, geen bug. Bouw hier dus niet blind een eigen type-validatie bovenop custom fields:
Joomla doet dat zelf ook niet, en dat is een bewuste (zij het beperkende) grens van het platform.

Gevonden in ContactExtensions.

---

## Een formulier van een ándere component laden: `JPATH_COMPONENT` wijst naar de aanroepende component

Om buiten de eigen component om het canonieke formulier van een andere component te lezen (bv.
`com_users.user` vanuit een systeemplugin of een andere extensie), lijkt de voor de hand liggende route
Joomla's eigen MVC-laag: de doelcomponent booten en het formulier via het model opvragen.

```php
// Lijkt logisch, faalt in de praktijk:
$form = Factory::getApplication()
    ->bootComponent('com_users')
    ->getMVCFactory()
    ->createModel('User', 'Administrator', ['ignore_request' => true])
    ->getForm();
```

Dit faalt met `RuntimeException: Form::loadForm could not load file`, ook als het model en de
formuliernaam correct zijn. Oorzaak: Joomla's `Form::loadForm()` (aangeroepen door het model) zoekt het
XML-bestand relatief aan de constante `JPATH_COMPONENT` — en die constante wijst naar de component van
het **huidige request** (de component die de aanroep doet), niet naar de component waarvan het model
programmatisch is geïnstantieerd. Dit is geen incidentele configuratiefout maar een structurele
eigenschap van Joomla's model-formulierlader: bedoeld voor gebruik **binnen** de eigen componentcontext,
niet voor het van buitenaf opvragen van eens anders component-formulier.

**Oplossing:** laad het formulier rechtstreeks via een vast, hardgecodeerd bestandspad, niet via het
model:

```php
$form = \Joomla\CMS\Form\Form::getInstance(
    'unieke.cache.naam',
    JPATH_ADMINISTRATOR . '/components/com_users/forms/user.xml'
);
```

Dit levert bovendien de statische, structurele formulierdefinitie op — niet een door plugins/ACL tijdens
rendering aangepaste variant — wat voor een puur informatief gebruik (zoals "is dit veld verplicht")
juist een stabielere bron is dan een volledig doorlopen model-levenscyclus.

Gevonden in ContactExtensions.

---

## geneste sub-arrays per herhaald element kunnen worden afgekapt

7. jform-array-invoer via getInput()->get('jform', [], 'array'): geneste sub-arrays per herhaald element kunnen worden afgekapt

Wanneer een formulierveld een array van sub-arrays post (bijv. één sub-array per herhaald item, elk met meerdere sleutels — naam[item1][a], naam[item1][b], naam[item2][a], ...), kan Joomla's array-filter op getInput()->get('jform', [], 'array') deze structuur leegfilteren voordat de code hem ziet. Een platte naamgeving per waarde (naam_item1_a, naam_item1_b, ...) — één extra niveau ondieper — overleeft het filter wel. Bij het ontwerpen van herhaalde formuliervelden die via jform gelezen moeten worden: plat structureren per waarde, niet nesten per item.

Herkomst: ContactExtensions #9 / sprint 20.