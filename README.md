<p align="center">
  <img src="brand/logo.svg" alt="DynTarNL" width="380">
</p>

# DynTarNL — Dynamische stroom- & gastarieven (NL), optioneel met prijsvoorspellingen

[![Tests](https://github.com/mvanrijnen/ha-dyntarNL/actions/workflows/test.yml/badge.svg)](https://github.com/mvanrijnen/ha-dyntarNL/actions/workflows/test.yml)
[![Validate](https://github.com/mvanrijnen/ha-dyntarNL/actions/workflows/validate.yml/badge.svg)](https://github.com/mvanrijnen/ha-dyntarNL/actions/workflows/validate.yml)
[![hacs](https://img.shields.io/badge/HACS-Default-41BDF5.svg)](https://github.com/hacs/integration)
[![release](https://img.shields.io/github/v/release/mvanrijnen/ha-dyntarNL)](https://github.com/mvanrijnen/ha-dyntarNL/releases)

➡️ **[Direct naar de installatie](#installatie)**

Home Assistant integratie die de **dynamische energietarieven van meerdere Nederlandse
leveranciers** als sensoren publiceert. Je kiest je leverancier; de integratie bepaalt zelf
welk platform en welke publieke prijs-API erbij hoort. **Geen account of API-sleutel nodig**
voor de ondersteunde leveranciers.

**Optioneel:** [prijsvoorspellingen tot 7 dagen vooruit](#prijsvoorspellingen-optioneel) (standaard 72 uur). DynTarNL
voorspelt daarbij **zelf niets**: het leest de voorspellingen van externe voorspellers uit,
middelt ze gewogen en corrigeert ze (met de tarieven van jouw leverancier en hun gemeten
nauwkeurigheid). Handig om laden, de thuisaccu of de wasmachine verder vooruit te plannen dan
de day-ahead prijzen reiken. Standaard uit.

**Klaar voor 2027 (einde salderen):** vanaf 1.3 rekent DynTarNL met
[tariefperiodes](docs/tarieven.md) per ingangsdatum (dynamisch, vast of variabel contract,
saldering aan/uit, terugleverkosten) en publiceert het een **inkoop- én verkooptabel** per
tijdslot in hetzelfde formaat. Elk tijdslot krijgt de regels van zijn eigen periode, ook in
voorspellingen over de jaargrens. In te stellen via de UI.

> [!WARNING]
> **Gebruik je de oude `export_*`-entiteiten? Die geven vanaf 1 januari 2027 een verkeerde
> terugleverprijs.** Stap over op `sell_*` en vul de tariefperiode 2027 in, anders blijven die
> onbekend. Wat je moet vervangen: [issue #5](https://github.com/mvanrijnen/ha-dyntarNL/issues/5).

> ## Stabiel — klaar voor dagelijks gebruik
>
> De integratie draait in productie en de entiteiten liggen vast: vanaf 1.0 verandert er niets
> meer aan bestaande `entity_id`'s zonder een major release. Niet elke leverancier is even
> uitgebreid in de praktijk beproefd — wijkt een prijs af, meld het gerust.
> Onofficieel; geen affiliatie met de genoemde leveranciers.
>
> Feedback en bugreports zijn welkom via de [issues](https://github.com/mvanrijnen/ha-dyntarNL/issues).

## Ondersteunde leveranciers

Je kiest je merk in de config-flow; het **platform** wordt automatisch bepaald. Alleen
leveranciers die een **volledige, exacte uitsplitsing** (beurs + opslag + belasting) via een
publieke API leveren staan in de lijst — dan hoef je niets in te vullen. Alle andere
leveranciers gebruik je via **CUSTOM**.

| Leverancier | Platform | Uitsplitsing |
| --- | --- | --- |
| Essent, Energiedirect | eon-app | volledig (beurs + opslag + belasting) |
| Frank Energie | frank | volledig |
| easyEnergy | easyenergy | volledig |
| **Custom supplier (manual)** | custom | jij vult opslag + belasting + btw in |

**Waarom niet elke leverancier in de lijst?** Sommige bronnen geven **alleen een
marktprijs** door, geen opslag/all-in — dan zouden we een verkeerde all-in tonen. Voor die
leveranciers is **CUSTOM** de juiste route:

- **EnergyZero-merken** (ANWB, Coolblue, Energie VanOns, GroeneStroomLokaal, SamSam, Hegg,
  EnergyZero): de API geeft alleen de marktprijs.
- **Nieuwestroom**: heeft een dynamische opslag die niet in de API zit.
- **Login-only** leveranciers (**Vattenfall, Eneco, Tibber, Greenchoice, Zonneplan, ENGIE,
  DELTA, Vandebron, OXXIO** e.a.): geen publieke prijs-API.

Bij **CUSTOM** vul je eenmalig je opslag + energiebelasting (excl. btw) + btw in; de EPEX-
beursprijs (voor iedereen gelijk) wordt automatisch opgehaald en je all-in exact berekend.

## Entiteiten (referentie)

Je kiest **één** leverancier; de `entity_id`'s bevatten daarom **geen** leverancier-naam.
De namen zijn **compact & Engels** (alleen `a-z0-9_`). Je krijgt drie devices:
**DynTarNL E** (stroom), **DynTarNL G** (gas) en **DynTarNL** (voor de knop); met de
voorspellingen aan komt er een vierde bij, **DynTarNL Forecast** (diagnostiek). De gekozen
leverancier staat als *fabrikant* op de device-pagina. Bedragen incl. btw, in €/kWh (stroom)
of €/m³ (gas).

> Stroom is per uur; **gas** volgt de Nederlandse **gasdag** (06:00–06:00): de prijs verspringt
> om 06:00 en is daartussen constant.

### Prijs-sensoren (import) — stroom & gas, all-in & beurs

`X` = `e` (stroom) of `g` (gas), `Y` = `all_in` of `market`.

| entity_id | Betekenis |
| --- | --- |
| `sensor.dyntarnl_X_Y_prev` | Prijs van het vorige uur |
| `sensor.dyntarnl_X_Y_now` | Prijs van het huidige uur (met `today`/`tomorrow` als attribuut) |
| `sensor.dyntarnl_X_Y_next` | Prijs van het eerstvolgende uur |
| `sensor.dyntarnl_X_Y_today_min` / `_today_avg` / `_today_max` | Laagste / gemiddelde / hoogste vandaag |
| `sensor.dyntarnl_X_Y_tomorrow_min` / `_tomorrow_max` | Laagste / hoogste morgen (leeg tot gepubliceerd) |

Bijv. `sensor.dyntarnl_e_all_in_now`, `sensor.dyntarnl_g_market_today_avg`.

### Component-sensoren (opbouw huidig uur)

| entity_id | Betekenis |
| --- | --- |
| `sensor.dyntarnl_X_tax_incl_vat` / `_tax_excl_vat` | Energiebelasting per eenheid |
| `sensor.dyntarnl_X_markup_incl_vat` / `_markup_excl_vat` | Opslag (markup) van de leverancier |

### Inkoop- en verkooptabel, verkoop-sensoren (vanaf 1.3)

Volledige uitleg, kolommen en voorbeeld-JSON: **[docs/tarieven.md](docs/tarieven.md)**.

| entity_id | Waarde |
| --- | --- |
| `sensor.dyntarnl_e_buy_table` / `..._e_sell_table` / `..._g_buy_table` | De inkoop- en verkooptabel per tijdslot (gisteren t/m het eind van wat bekend is, incl. voorspellingen), compact: `fields` + `rows`, met per slot bron en opbouw. State = prijs nu |
| `sensor.dyntarnl_e_sell_now` / `_sell_prev` / `_sell_next` | Verkoopprijs (teruglevering) nu, vorig en volgend slot. T/m 2026 (saldering) gelijk aan de inkoopprijs |
| `sensor.dyntarnl_e_sell_today_min` / `_avg` / `_max`, `_sell_tomorrow_min` / `_max` | Zoals bij inkoop |
| `sensor.dyntarnl_e_spread_now` | Inkoop − verkoop nu |
| `binary_sensor.dyntarnl_e_sell_negative_now` | Terugleveren kost nu geld (verkoop < 0); `next_start`/`next_end` = eerstvolgende periode |
| `sensor.dyntarnl_e_sell_best_block_start` | Beste blok om terug te leveren (alleen met voorspellingen aan) |
| `sensor.dyntarnl_tariff_period` | Diagnostiek: huidige en volgende tariefperiode, voorlopige of ontbrekende waarden |

### Export-sensoren (teruglevering, alleen stroom = `e`)

> [!WARNING]
> **Verouderd: verkeerde prijs vanaf 1 januari 2027.** `export_*` en `forecast_export` rekenen
> met de beurs incl. btw min de *inkoop*opslag. Zonder salderen krijg je de kale beursprijs
> zonder btw, min wat je leverancier voor teruglevering rekent. Gebruik de verkoop-entiteiten
> hierboven; zie [issue #5](https://github.com/mvanrijnen/ha-dyntarNL/issues/5).

Ze kennen geen saldering, terugleverkosten of contracttype. Ze blijven in 1.x ongewijzigd
werken; in 2.0 vervallen ze. (`neg_hours_today` telt negatieve beursuren en blijft kloppen.)

| entity_id | Waarde |
| --- | --- |
| `sensor.dyntarnl_e_export_price_now` | €/kWh voor export dit uur: beurs − opslag (kan negatief). Attributen als bij `..._market_now`: `unit`, `vat_percentage`, `yesterday`, `today`, `tomorrow`, `prices` ([epoch-ms, prijs], gisteren t/m morgen), `market_price`, `purchase_fee`, `energy_tax` |
| `sensor.dyntarnl_e_export_cost_now` / `_export_cost_next` | €/kWh die export kost (0 = kost niets) |
| `sensor.dyntarnl_e_neg_hours_today` | aantal uren met beursprijs < 0 |
| `sensor.dyntarnl_e_export_loss_today` | aantal uren dat export geld kost |

### Binary sensors (triggers, alleen stroom = `e`)

| entity_id | Aan wanneer |
| --- | --- |
| `binary_sensor.dyntarnl_e_neg_price_now` / `_neg_price_prev` / `_neg_price_next` | beursprijs < 0 |
| `binary_sensor.dyntarnl_e_export_loss_now` / `_export_loss_next` | export levert niets op (beurs < opslag) |
| `binary_sensor.dyntarnl_e_tomorrow_available` / `..._g_...` | prijzen van morgen gepubliceerd |

### Knop / actions

| Aanroep | Wat |
| --- | --- |
| `button.dyntarnl_refresh` (via `button.press`) | Knop op de device-pagina; verse data ophalen |
| **`dyntarnl.refresh`** | Service — overal aanroepbaar, ververst de tarieven direct (en, als die aan staan, ook de voorspellingen) |
| **`dyntarnl.get_prices`** | Service met response data — de volledige prijsreeks, optioneel met voorspellingen (zie [Prijsvoorspellingen](#prijsvoorspellingen-optioneel)) |

```yaml
# overal aanroepbaar, bijv. in een automatisering of script:
action: dyntarnl.refresh
```

### Attributen op de `now`-prijssensor

De `now`-prijssensoren dragen alle uren mee die de integratie in cache heeft:

- `prices` — **kant-en-klare grafiekreeks** over álle dagen: lijst van `[epoch-ms, prijs]`
- `yesterday` / `today` / `tomorrow` — lijst van `{ start, end, price }`, handig in templates
  (`yesterday` en `tomorrow` zijn `null` zolang die dag er niet is)
- `market_price`, `purchase_fee`, `energy_tax` — opbouw van het huidige uur
- `unit`, `vat_percentage`

De prijs is steeds die van de sensor zelf: op `..._all_in_now` staan de all-in prijzen, op
`..._market_now` de beursprijzen.

### Voorbeeld-kaart: all-in én beurs in één grafiek

`prices` staat al in het formaat dat [ApexCharts](https://github.com/RomRider/apexcharts-card)
verwacht, dus de `data_generator` is per serie één regel. Elke `now`-sensor draagt zijn eigen
reeks: `..._all_in_now` de all-in prijzen, `..._market_now` de kale beurs.

![Grafiek: all-in prijzen als kolommen, beursprijs als lijn, gisteren t/m morgen](docs/priceoverview.png)

> **De bedragen in de header en de legenda** zijn de prijs van het huidige uur: de header
> dankzij `in_header: before_now`, de legenda dankzij de `legend.formatter`. Laat je die weg,
> dan toont apexcharts-card bij een `data_generator` het **laatste** punt van de reeks
> (bijvoorbeeld morgen 23:00), niet de huidige prijs. Werkt de formatter bij jou niet, verberg
> de waarden in de legenda dan met `legend_value: false` onder `show:` van elke serie.
>
> De kaart ververst zichzelf elke 5 minuten. Dat is nodig omdat apexcharts-card standaard
> alleen hertekent bij een **state**-wijziging, terwijl deze grafiek uit de **attributen** leest:
> zonder `update_interval` verschijnen de prijzen van morgen pas zodra de prijs van het huidige
> uur verandert.

*De kolommen zijn de all-in prijs — groen onder €0,25, geel daarboven. De blauwe stepline is de
kale beurs; het verschil ertussen is je opslag + energiebelasting. De stippellijn is `nu`. Het
laatste etmaal is nog leeg omdat de prijzen van morgen op dat moment nog niet gepubliceerd waren.*

```yaml
type: custom:apexcharts-card
grid_options:
  columns: full          # volle breedte in de sections-weergave
experimental:
  color_threshold: true
header:
  show: true
  title: Stroom (€/kWh)
  show_states: true
  colorize_states: true
update_interval: 5min    # kaart leest attributen; zonder dit hertekent hij pas
                         # als de prijs van het huidige uur verandert
graph_span: 72h          # gisteren + vandaag + morgen
span:
  start: day
  offset: -1d            # begin bij gisteren 00:00, anders valt die dag buiten beeld
now:
  show: true
  label: nu
  color: var(--error-color)
yaxis:
  - min: ~0              # zachte nul: zakt mee als de beurs negatief wordt
    max: ~0.40
    decimals: 2
apex_config:
  chart:
    height: 320px
  tooltip:
    x:
      format: ddd d MMM - HH:mm
  xaxis:
    labels:
      format: ddd HH:mm  # zonder dagnaam leest elk label '00:00'
  legend:
    # Legenda = waarde van NU (laatste punt vóór nu), net als de header.
    # Zonder dit toont apexcharts-card het laatste punt van de reeks.
    formatter: |
      EVAL:function(name, opts) {
        const xs = opts.w.globals.seriesX[opts.seriesIndex] || [];
        const ys = opts.w.globals.series[opts.seriesIndex] || [];
        const now = Date.now();
        let v = null;
        for (let i = 0; i < xs.length && xs[i] <= now; i++) v = ys[i];
        if (v === null || v === undefined) return name;
        return name + ': ' + v.toLocaleString('nl-NL', {minimumFractionDigits: 3, maximumFractionDigits: 3}) + ' €/kWh';
      }
series:
  - entity: sensor.dyntarnl_e_all_in_now
    name: all-in
    type: column
    extend_to: false     # niet doortrekken tot het eind van het venster
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: before_now  # header = prijs van NU (zonder dit: het laatste punt
                             # van de reeks, bijv. morgen 23:00)
      extremas: true
      header_color_threshold: true
    color_threshold:
      - value: -1
        color: "#1b5e20"
      - value: 0
        color: "#43a047"
      - value: 0.25
        color: "#fbc02d"
      - value: 0.40
        color: "#e53935"
    data_generator: |
      return entity.attributes.prices;
  - entity: sensor.dyntarnl_e_market_now
    name: beurs
    type: line
    curve: stepline
    stroke_width: 2
    color: var(--primary-color)
    extend_to: false
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: before_now
    data_generator: |
      return entity.attributes.prices;
  - entity: sensor.dyntarnl_e_sell_table
    name: teruglevering
    type: line
    curve: stepline
    stroke_width: 2
    color: "#8e24aa"
    extend_to: false
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: before_now
    data_generator: |
      // Verkooptabel, gemiddeld per uur; alleen gepubliceerde uren.
      const a = entity.attributes;
      if (!a.rows) return [];
      const p = a.fields.indexOf("price"), s = a.fields.indexOf("src");
      const n = 60 / a.resolution_min, uit = [];
      for (let i = 0; i + n <= a.rows.length; i += n) {
        const uur = a.rows.slice(i, i + n);
        if (uur.some(r => r[p] === null) || uur.some(r => (r[s] || "").startsWith("f:"))) continue;
        uit.push([(a.start + i * a.resolution_min * 60) * 1000, uur.reduce((t, r) => t + r[p], 0) / n]);
      }
      return uit;
```

Het verschil tussen de lijn en de kolommen is precies je opslag + energiebelasting. De paarse
lijn is wat een teruggeleverde kWh waard is: t/m 2026 gelijk aan de all-in prijs (saldering),
vanaf 2027 de verkoopprijs uit je tariefperiode. Onder nul kost terugleveren geld.

**Alleen de beurs?** Laat de eerste serie weg en zet de drempels lager — beursprijzen liggen
een stuk dichter bij nul en duiken er regelmatig onder:

```yaml
    color_threshold:
      - value: -0.02
        color: "#1b5e20"
      - value: 0
        color: "#43a047"
      - value: 0.10
        color: "#fbc02d"
      - value: 0.20
        color: "#e53935"
```

Voor gas werkt dezelfde kaart met `sensor.dyntarnl_g_all_in_now` / `..._g_market_now`; die
tekent blokken van de gasdag (06:00–06:00). Zolang de prijzen van morgen nog niet gepubliceerd
zijn blijft het laatste etmaal leeg.

### Voorbeeld-automatisering: ZeroExport bij ongunstige teruglevering

Plak dit in de automatisering-editor (⋮ → *Bewerken in YAML*):

```yaml
alias: ZeroExport aan/uit op teruglevering
triggers:
  - trigger: state
    entity_id: binary_sensor.dyntarnl_e_sell_negative_now
    to: ["on", "off"]
actions:
  - action: "switch.turn_{{ trigger.to_state.state }}"
    target:
      entity_id: switch.omvormer_zero_export
```

## Automatische detectie van platform, opslag & tarieven

Je kiest alleen je **merk**; de integratie regelt de rest zelf:

1. **Platform-detectie.** Elk merk is intern gekoppeld aan het juiste platform (eon-app,
   Frank of easyEnergy). De bijbehorende publieke prijs-API en het responseformaat worden
   automatisch gekozen — jij hoeft geen URL of API-type te weten.

2. **Volledige uitsplitsing, automatisch.** Alle leveranciers in de lijst leveren de complete
   breakdown (beursprijs + opslag + energiebelasting) via hun API. De inkoopprijs en de
   component-sensoren worden dus **automatisch** gevuld. Alleen wat je leverancier voor
   *teruglevering* rekent, staat niet in die API's: vul dat vanaf 2027 zelf in bij de
   [tariefperiodes](docs/tarieven.md).

3. **Alleen bij CUSTOM vul je zelf gegevens in.** Leveranciers die geen bruikbare opslag/all-in
   doorgeven (alleen een marktprijs, of een dynamische opslag) staan bewust niet in de lijst;
   die gebruik je via CUSTOM. Zie [Ondersteunde leveranciers](#ondersteunde-leveranciers).

4. **EPEX alleen indien nodig.** Omdat elke bron zelf al een beursprijs meelevert, wordt de
   kale EPEX **niet** apart opgehaald. Alleen als een bron ooit wél een all-in maar géén
   beurs zou geven, haalt de integratie EPEX op als vangnet om de beurs af te leiden.

5. **CUSTOM: zelf de tarieven.** Kies je "Custom supplier (manual)", dan reken je je all-in prijs op
   basis van de EPEX + je eigen (excl. btw) opslag en energiebelasting; de btw wordt er
   automatisch overheen gerekend:

```
all-in = (EPEX + opslag + energiebelasting) × (1 + btw%)     (alle invoer excl. btw)
beurs  = EPEX × (1 + btw%)
```

Bij CUSTOM kies je ook **waar de kale EPEX vandaan komt** (easyEnergy, EnergyZero, Frank of
Essent). Voor **stroom** is de beurs bij elke bron gelijk; voor **gas** verschilt 'ie licht per
bron. Standaard staat 'ie op easyEnergy — laat dat gerust staan als je twijfelt.

## Verversen

De prijs-*array* verandert maar een paar keer per dag, dus de integratie is zuinig met de API:

- **Data ophalen:** bij opstarten, kort na middernacht (nieuwe dag), en vanaf 13:00 elk half
  uur **tot de prijzen van morgen binnen zijn** — daarna stopt het vanzelf tot de volgende dag.
  Stroom komt meestal rond het middaguur binnen, gas vaak pas 's avonds; daarom loopt het
  doorproberen door tot 23:59. Het exacte moment binnen dat halve uur verschilt per
  installatie, zodat niet iedereen tegelijk bij de leverancier aanklopt.
- **Elk heel uur:** de sensoren rollen mee (huidige prijs, en om 06:00 de gasprijs) — **zonder**
  netwerk-call, puur uit de cache.
- **Handmatig:** de knop **"Refresh"** (`button.dyntarnl_refresh`, op de device-pagina,
  onder Configuratie). Die kun je ook vanuit automatiseringen aanroepen via `button.press`.
  Staan de voorspellingen aan, dan haalt de knop die ook meteen opnieuw op.

## Prijsvoorspellingen (optioneel)

Vanaf 1.1 kan DynTarNL de gepubliceerde day-ahead prijzen aanvullen met **voorspellingen tot
7 dagen vooruit** (standaard 72 uur; instelbaar tot 168). De optie staat **standaard uit**. Zolang hij uit staat verandert er niets:
geen extra API-calls, geen extra entiteiten en geen andere sensoren of attributen.

> **DynTarNL is zelf geen voorspeller.** Het heeft geen eigen prijsmodel. Het doet drie dingen
> met de voorspellingen van externe voorspellers:
>
> 1. **Uitlezen:** de kale EPEX-voorspelling ophalen bij elke gekozen bron.
> 2. **Middelen:** per kwartier een gewogen gemiddelde van de bronnen (het ensemble), waarbij
>    bronnen die nauwkeuriger bleken zwaarder wegen.
> 3. **Corrigeren:** omrekenen met de opslag, energiebelasting en btw van jouw leverancier, en
>    optioneel een gemeten systematische afwijking per bron eraf halen. Daarnaast meet DynTarNL
>    hoe nauwkeurig elke bron achteraf was, en toont het een verwachte fout.
>
> Hoe goed de voorspelling is, hangt dus af van de voorspellers zelf.

> 📖 De volledige uitleg (alle opties, de berekeningen, de grafiek en problemen oplossen) staat
> in [docs/voorspellingen.md](docs/voorspellingen.md).

**Aanzetten:** *Instellingen → Apparaten & Services → DynTarNL → Configureren*. Dat kan op elk
moment, zonder de integratie opnieuw toe te voegen.

### Hoe het werkt

- **Bronnen** (meer kunnen later worden toegevoegd):
  - [EpexPredictor](https://github.com/b3nn0/EpexPredictor), regio NL, ongeveer 7 dagen
    vooruit. De URL is instelbaar, zodat je ook een eigen instantie kunt gebruiken (lokale
    container of add-on).
  - [Energy Price Forecast EU](https://energypriceforecast.eu), markt NL. Zonder API-key
    maximaal 48 uur. Met een key van [Private Pro](https://energypriceforecast.eu/en/private-pro/) tot 120 uur. Gebruik is toegestaan
    voor privé, niet-commercieel gebruik, waarbij je installatie de API zelf rechtstreeks
    bevraagt (zo werkt DynTarNL).
- **Bronvermelding:** EpexPredictor gebruikt prijzen van energy-charts.info / ENTSO-E
  (CC-BY-4.0) en weerdata van Open-Meteo.com. De voorspel-sensoren tonen dat als *attribution*.
- **Altijd de kale EPEX-prijs.** De opslag- en btw-opties van de bronnen worden niet gebruikt.
  DynTarNL past er de formule van jouw leverancier op toe, met **exact dezelfde functie** als
  voor CUSTOM:

  ```text
  all-in = (EPEX + opslag + energiebelasting) × (1 + btw%)
  ```

  Opslag, energiebelasting en btw komen uit het laatst gepubliceerde uur van je leverancier.
  Negatieve prijzen gaan lineair mee, net als bij de leveranciers zelf.
- **Gepubliceerd wint altijd.** Een voorspelling vult alleen kwartieren in waarvoor (nog) geen
  echte prijs is. Zodra de day-ahead binnenkomt vervangt die de voorspelling. Day-ahead-waarden
  die een bron zelf meelevert worden genegeerd: "gepubliceerd" komt altijd van je leverancier.
- **Per kwartier.** Gepubliceerde uurprijzen en voorspelde uurwaarden worden over vier
  kwartieren verdeeld en als `expanded` gemarkeerd.
- **Alleen stroom.** Geen van de bronnen voorspelt gas.

### Ensemble en nauwkeurigheid

- **Ensemble:** per kwartier een gewogen gemiddelde van de bronnen die voor dat kwartier een
  waarde hebben. Heeft maar één bron een waarde, dan wordt die gebruikt (`n_sources = 1`). De
  losse bronreeksen blijven ook beschikbaar.
- **Weging:** "gelijk", of "automatisch op nauwkeurigheid".
  - Bij automatisch is het gewicht ~ 1/MAE (of 1/MAE²) per looptijd-bucket: 0–1 dag,
    2–3 dagen en 4–7 dagen.
  - Zolang een bron te weinig afgerekende kwartieren heeft (standaard 96, één dag) wegen alle
    bronnen even zwaar.
  - Elke bron houdt een minimumgewicht (standaard 10%), zodat hij na een slechte periode niet
    wegvalt.
  - Optioneel: **biascorrectie**. Dan wordt de gemeten systematische fout per bron eerst
    afgetrokken.
- **Nauwkeurigheidsmeting:**
  - Elke opgehaalde voorspelling wordt bewaard en afgerekend zodra de echte prijs binnenkomt.
  - Dat gebeurt altijd op kale prijzen, want opslag en belasting voegen geen onzekerheid toe.
  - De leverancier publiceert per uur, dus een uur wordt afgerekend als het gemiddelde van
    zijn vier voorspelde kwartieren.
  - **Venster:** de laatste 28 dagen (instelbaar). Het ensemble wordt per bucket én per aantal
    bijdragende bronnen afgerekend. Of meer bronnen echt helpen wordt dus gemeten, niet
    aangenomen.
  - **Uitschieters** zijn begrensd op 0,15 €/kWh per kwartier.
- **Verwachte fout** per voorspeld kwartier: `√(MAE² + (spreiding/2)²)`.
  - MAE is de gemeten ensemble-fout voor deze looptijd en dit aantal bronnen.
  - De spreiding is het verschil tussen de bronnen nu.
  - All-in = kale marge × btw-factor.
- **Opslag:** de gegevens staan in HA-storage (`.storage/dyntarnl.forecast_<entry>`) en
  overleven een herstart. Ruwe voorspellingen blijven alleen bewaard tot ze zijn afgerekend;
  daarna alleen dag-totalen binnen het venster.

### Ophalen en fair use

Elke bron wordt standaard **eens per 6 uur** bevraagd (instelbaar van 2 tot 24 uur). De
voorspellingen hebben een eigen coordinator met eigen time-outs (20 s) en een oplopende
wachttijd na fouten (30 min → 12 uur). **Een storing bij een voorspelbron heeft nooit invloed
op het ophalen of tonen van de gepubliceerde prijzen.**

### Entiteiten (alleen als de optie aan staat)

| Entiteit | Wat |
| --- | --- |
| `sensor.dyntarnl_e_cheapest_block_start` | Start van het goedkoopste aaneengesloten blok van N uur (standaard 3) in de komende 48 uur, inclusief voorspellingen; begint op een heel uur. Attributen: `end`, `avg_price_allin`, `source` (`published`/`forecast`/`mixed`), `expected_error_allin` |
| `sensor.dyntarnl_e_all_in_forecast_avg` | Gemiddelde all-in prijs over de komende 24 uur. Draagt de volledige reeks `prices` (`[epoch-ms, all-in, "p"\|"f"]`) en `error_band` voor grafieken. Die attributen worden **niet** in de recorder opgeslagen |
| `sensor.dyntarnl_e_tomorrow_avg_forecast` | Gemiddelde all-in van morgen: gepubliceerd als dat er is, anders voorspeld (met `source`); alleen als de hele dag bekend is |
| `sensor.dyntarnl_forecast_<bron>_mae` / `_bias` / `_settled` / `_weight` / `_last_fetch` | Diagnostiek per bron: gemeten fout, systematische fout, aantal afgerekende kwartieren, huidig gewicht en ophaalstatus. `_mae`/`_bias`/`_settled` alleen met *Nauwkeurigheid meten* aan, `_weight` alleen met het ensemble aan |
| `sensor.dyntarnl_forecast_ensemble_mae` / `_settled` | Gemeten fout van het ensemble, per bucket en per aantal bronnen (alleen met ensemble én nauwkeurigheidsmeting aan) |

Zet je de optie uit (of een bron), dan worden de bijbehorende entiteiten automatisch opgeruimd.

### Voorspelling in de grafiek

De sensor `sensor.dyntarnl_e_all_in_forecast_avg` heeft drie kant-en-klare reeksen met **alleen
de voorspelde uren** (per uur, net als de kolommen; anders tekent ApexCharts alle kolommen vier
keer zo smal):

- `forecast`: de all-in prijs;
- `forecast_market`: de beursprijs incl. btw, net als de reeks van `..._market_now`;
- `forecast_export`: de oude terugleverprijs (beurs − opslag incl. btw). **Klopt niet meer vanaf
  2027**; de voorspelde terugleverprijs staat in `sensor.dyntarnl_e_sell_table` (`src` begint
  met `f:`), zoals in het voorbeeld hieronder.

Je kunt ze dus naast de bestaande voorbeeldkaart zetten. Gepubliceerde uren blijven
kolommen. De voorspelling wordt een **gestippelde stepline met een lichte vulling**, in
dezelfde kleurdrempels.

**Zonder voorspellingen**: alleen de gepubliceerde prijzen, tot en met morgen (zodra die
binnen zijn):

![Grafiek zonder voorspellingen: kolommen tot en met morgen](docs/priceoverview.png)

**Met voorspellingen**: na de gepubliceerde kolommen loopt de voorspelling gestippeld door,
hier tot vier dagen vooruit:

![Grafiek met voorspellingen: kolommen voor gepubliceerde uren, daarna gestippelde voorspelling voor all-in en beurs](docs/priceoverview-forecast.png)

*Massief = gepubliceerd, gestippeld = voorspeld. De header en de legenda tonen de prijs van
nu.*

De voorspelling is bewust geen tweede kolomserie: ApexCharts zou de kolombreedte dan over
twee series verdelen, en alle kolommen worden half zo smal.

Neem de [voorbeeldkaart](#voorbeeld-kaart-all-in-én-beurs-in-één-grafiek) en pas twee dingen aan:

1. `graph_span: 120h`: gisteren + vandaag + drie dagen vooruit.
2. Zet de volgende drie series onder `series:`:

```yaml
  - entity: sensor.dyntarnl_e_all_in_forecast_avg
    name: all-in (voorspeld)
    type: area
    curve: stepline
    stroke_width: 2
    stroke_dash: 4         # gestippeld = voorspeld
    opacity: 0.25          # lichte vulling, de kolommen blijven leidend
    extend_to: false
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: false     # header blijft de gepubliceerde prijs van nu tonen
    color_threshold:       # zelfde drempels als de kolommen
      - value: -1
        color: "#1b5e20"
      - value: 0
        color: "#43a047"
      - value: 0.25
        color: "#fbc02d"
      - value: 0.40
        color: "#e53935"
    data_generator: |
      return entity.attributes.forecast || [];
  - entity: sensor.dyntarnl_e_all_in_forecast_avg
    name: beurs (voorspeld)
    type: line
    curve: stepline
    stroke_width: 2
    stroke_dash: 4
    color: var(--primary-color)
    extend_to: false
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: false
    data_generator: |
      return entity.attributes.forecast_market || [];
  - entity: sensor.dyntarnl_e_sell_table
    name: teruglevering (voorspeld)
    type: line
    curve: stepline
    stroke_width: 2
    stroke_dash: 4
    color: "#8e24aa"
    extend_to: false
    float_precision: 3
    unit: " €/kWh"
    show:
      in_header: false
    data_generator: |
      // Verkooptabel, gemiddeld per uur; alleen voorspelde uren.
      const a = entity.attributes;
      if (!a.rows) return [];
      const p = a.fields.indexOf("price"), s = a.fields.indexOf("src");
      const n = 60 / a.resolution_min, uit = [];
      for (let i = 0; i + n <= a.rows.length; i += n) {
        const uur = a.rows.slice(i, i + n);
        if (uur.some(r => r[p] === null) || !uur.every(r => (r[s] || "").startsWith("f:"))) continue;
        uit.push([(a.start + i * a.resolution_min * 60) * 1000, uur.reduce((t, r) => t + r[p], 0) / n]);
      }
      return uit;
```

Wil je ook de onzekerheid zien? `error_band` geeft per voorspeld uur
`[epoch-ms, laag, hoog]` (all-in ± verwachte fout). Twee dunne lijnen maken daar een band van:

```yaml
  - entity: sensor.dyntarnl_e_all_in_forecast_avg
    name: marge
    type: line
    curve: stepline
    stroke_width: 1
    stroke_dash: 2
    color: "#9e9e9e"
    extend_to: false
    show:
      in_header: false
      in_legend: false
    data_generator: |
      return (entity.attributes.error_band || []).map(([t, lo]) => [t, lo]);
  - entity: sensor.dyntarnl_e_all_in_forecast_avg
    name: marge
    type: line
    curve: stepline
    stroke_width: 1
    stroke_dash: 2
    color: "#9e9e9e"
    extend_to: false
    show:
      in_header: false
      in_legend: false
    data_generator: |
      return (entity.attributes.error_band || []).map(([t, , hi]) => [t, hi]);
```

### Prijzen als tabel

Liever cijfers dan een grafiek? Met een standaard **Markdown-kaart** zie je de prijzen in twee
tabellen: een **overzicht per dag** (gemiddelde, laagste en hoogste all-in prijs, en of de dag
gepubliceerd of voorspeld is) en een **uurtabel** voor de komende 48 uur (all-in, beurs, bron
en de marge van de voorspelling).

![Tabel per dag: gemiddelde, minimum, maximum en bron per dag](docs/forecast-table-day.png)
![Tabel per uur: overgang van gepubliceerde naar voorspelde uren, met marge](docs/forecast-table-hour.png)

**Zo zet je hem op je scherm:**

1. Open het dashboard waar de tabel moet komen en klik rechtsboven op het **potlood**
   (*Dashboard bewerken*).
2. Klik op **+ Kaart toevoegen** en kies **Markdown**.
3. Klik linksonder op **Code-editor tonen**, maak het veld leeg en plak de YAML hieronder.
4. Klik op **Opslaan**.

Er is geen extra kaart of HACS-download nodig: Markdown is een standaardkaart van Home
Assistant. Staan de voorspellingen uit, dan toont de tabel gewoon alleen de gepubliceerde
prijzen (vandaag en, zodra bekend, morgen).

```yaml
type: markdown
title: Stroomprijzen
content: |
  {%- set uren = 48 -%}
  {%- set nu = now().timestamp() -%}
  {%- set a_now = 'sensor.dyntarnl_e_all_in_now' -%}
  {%- set m_now = 'sensor.dyntarnl_e_market_now' -%}
  {%- set v_ent = 'sensor.dyntarnl_e_sell_table' -%}
  {%- set fc_ent = 'sensor.dyntarnl_e_all_in_forecast_avg' -%}
  {%- set allin = (state_attr(a_now, 'today') or []) + (state_attr(a_now, 'tomorrow') or []) -%}
  {%- set beurs = (state_attr(m_now, 'today') or []) + (state_attr(m_now, 'tomorrow') or []) -%}
  {%- set terug = state_attr(v_ent, 'rows') or [] -%}
  {%- set t0 = state_attr(v_ent, 'start') or 0 -%}
  {%- set stap = (state_attr(v_ent, 'resolution_min') or 60) * 60 -%}
  {%- set fc = state_attr(fc_ent, 'forecast') or [] -%}
  {%- set fm = state_attr(fc_ent, 'forecast_market') or [] -%}
  {%- set fduur = (fc[1][0] - fc[0][0]) / 1000 if fc | length > 1 else 3600 -%}
  {%- set eb = state_attr(fc_ent, 'error_band') or [] -%}
  {%- set ns = namespace(rows=[], marge={}) -%}
  {%- for e in eb -%}
    {%- set ns.marge = dict(ns.marge, **{e[0] | string: (e[2] - e[1]) / 2}) -%}
  {%- endfor -%}
  {%- for p in allin -%}
    {%- set t = as_timestamp(p.start) -%}
    {%- set b = beurs[loop.index0].price if beurs | length > loop.index0 else none -%}
    {%- set i = ((t - t0) / stap) | int -%}
    {%- set n = [((as_timestamp(p.end) - t) / stap) | round | int, 1] | max -%}
    {%- set xs = terug[i:i + n] | map(attribute=0) | reject('none') | list if i >= 0 else [] -%}
    {%- set x = xs | average if xs | length == n else none -%}
    {%- set ns.rows = ns.rows + [{'t': t, 'd': t | timestamp_custom('%Y-%m-%d'), 'a': p.price, 'b': b, 'x': x, 'f': false, 'm': none}] -%}
  {%- endfor -%}
  {%- for p in fc -%}
    {%- set t = p[0] / 1000 -%}
    {%- set b = fm[loop.index0][1] if fm | length > loop.index0 else none -%}
    {%- set i = ((t - t0) / stap) | int -%}
    {%- set n = [(fduur / stap) | round | int, 1] | max -%}
    {%- set xs = terug[i:i + n] | map(attribute=0) | reject('none') | list if i >= 0 else [] -%}
    {%- set x = xs | average if xs | length == n else none -%}
    {%- set ns.rows = ns.rows + [{'t': t, 'd': t | timestamp_custom('%Y-%m-%d'), 'a': p[1], 'b': b, 'x': x, 'f': true, 'm': ns.marge.get(p[0] | string)}] -%}
  {%- endfor -%}
  {%- macro eur(x) -%}{{ '%.3f' | format(x) | replace('.', ',') }}{%- endmacro -%}
  {%- macro dag(ts) -%}{{ ['zo', 'ma', 'di', 'wo', 'do', 'vr', 'za'][ts | timestamp_custom('%w') | int] }}{%- endmacro -%}
  {%- macro kleur(x) -%}{{ '🟢' if x < 0.25 else ('🟡' if x < 0.40 else '🔴') }}{%- endmacro -%}
  ### Per dag

  | Dag | Gem. | Min | Max | Bron |
  |:--|--:|--:|--:|:--|
  {% for d, rs in ns.rows | groupby('d') -%}
  {%- set prijzen = rs | map(attribute='a') | list -%}
  {%- set nf = rs | selectattr('f') | list | count -%}
  {%- set ts = as_timestamp(d ~ 'T12:00:00') -%}
  | {{ dag(ts) }} {{ ts | timestamp_custom('%d-%m') }} | {{ kleur(prijzen | average) }} {{ eur(prijzen | average) }} | {{ eur(prijzen | min) }} | {{ eur(prijzen | max) }} | {{ 'gepubliceerd' if nf == 0 else ('voorspeld' if nf == rs | count else 'gemengd') }} |
  {% endfor %}
  ### Per uur (komende {{ uren }} uur)

  | Tijd | All-in | Beurs | Terug | Bron |
  |:--|--:|--:|--:|:--|
  {% for r in ns.rows if r.t + 3600 > nu and r.t < nu + uren * 3600 -%}
  | {{ dag(r.t) }} {{ r.t | timestamp_custom('%H:%M') }} | {{ kleur(r.a) }} {{ eur(r.a) }} | {{ eur(r.b) if r.b is not none else '–' }} | {{ eur(r.x) if r.x is not none else '–' }} | {{ ('≈ voorspeld' ~ (' ±' ~ eur(r.m) if r.m is not none else '')) if r.f else 'gepubliceerd' }} |
  {% endfor %}
```

🟢 is onder € 0,25, 🟡 tot € 0,40 en 🔴 daarboven: dezelfde drempels als de grafiek. *Terug* is
de verkoopprijs uit `sell_table` (t/m 2026 gelijk aan all-in door saldering); negatief betekent
dat terugleveren geld kost. Wil je een
kortere of langere uurtabel, pas dan `uren` op de eerste regel aan.

### Service `dyntarnl.get_prices`

De belangrijkste manier om volledige reeksen op te halen. Werkt ook met de optie uit; dan
krijg je alleen gepubliceerde prijzen terug.

```yaml
action: dyntarnl.get_prices
data:
  energy: electricity        # of gas (alleen gepubliceerd, per gasdag)
  include_forecast: true
  provider: ensemble         # of epexpredictor / energypriceforecast / all
  horizon: 72                # tot zoveel uur vanaf nu (optioneel; de reeks begint bij gisteren 00:00)
response_variable: prijzen
```

Elk record heeft de velden:

- `start`, `end`, `price_raw` (kaal, excl. btw), `price_allin`, `source`, `expanded`
- bij gepubliceerde prijzen: `supplier`
- bij voorspellingen: `providers`, `fetched_at`, `n_sources`, `spread_min`, `spread_max`,
  `expected_error_raw` en `expected_error_allin`

### Beperkingen

- **Alle bronnen gebruiken dezelfde weerdata** (wind, zon, temperatuur). Hun fouten zijn dus
  gecorreleerd: als het weerbericht ernaast zit, zitten ze er vaak allemaal naast. Het
  ensemble middelt modelverschillen uit, geen weersonzekerheid. De gemeten fout per aantal
  bronnen laat zien hoeveel het in de praktijk scheelt.
- Een voorspelling over 1 januari heen rekent met de tariefperiode van elk uur (vanaf 1.3); vul
  de nieuwe periode dus op tijd in.
- Een voorspelling blijft een voorspelling. Gebruik hem om te plannen, niet om af te rekenen.
- Energy Price Forecast EU heeft geen gedocumenteerde publieke API-spec. DynTarNL gebruikt
  het endpoint van hun eigen HA-integratie en controleert het antwoordformaat. Verandert dat,
  dan gaat alleen die bron in storing. De maker heeft het gebruik vanuit DynTarNL goedgekeurd
  voor privé, niet-commercieel gebruik met directe API-toegang
  ([issue #4](https://github.com/mvanrijnen/ha-dyntarNL/issues/4)).

<a id="installatie"></a>

## Installatie (HACS)

DynTarNL zit in de standaard HACS-lijst.

1. **HACS** openen → zoek op **DynTarNL** → **Download**
2. Home Assistant **herstarten**
3. Integratie toevoegen met de knop hieronder, of via
   **Instellingen → Apparaten & Services → Integratie toevoegen** → *DynTarNL*

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=mvanrijnen&repository=ha-dyntarNL&category=integration)
[![Add integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=dyntarnl)

<details>
<summary>Zonder HACS, of op een oudere HACS-versie</summary>

Als custom repository: HACS → ⋮ → **Custom repositories** →
`https://github.com/mvanrijnen/ha-dyntarNL`, categorie **Integration**.

Of handmatig: kopieer `custom_components/dyntarnl/` naar je Home Assistant
`config/custom_components/` en herstart.
</details>

### Tariefperiodes (vanaf 1.3)

*Configureren → Tariefperiodes*: per ingangsdatum contracttype (dynamisch, vast, variabel),
saldering, energiebelasting, btw, en per periode een sectie **Inkoop** en **Verkoop**. Bij het
bijwerken naar 1.3 maakt DynTarNL je huidige periode aan plus een **voorlopige periode vanaf
1-1-2027** (saldering uit, energiebelasting 2027 uit het Belastingplan). Vul daar de opslag of
korting op teruglevering en de terugleverkosten van je leverancier in (`0` als je die niet hebt;
leeg = geen verkoopprijs) en zet "voorlopig" uit zodra alles definitief is; tot
die tijd krijg je 14 dagen vooraf een melding onder *Reparaties*. Zie
[docs/tarieven.md](docs/tarieven.md).

### Leverancier of tarieven wijzigen

Overgestapt, of veranderen je eigen tarieven? Je hoeft de integratie niet te verwijderen:

*Instellingen → Apparaten & Services → DynTarNL → ⋮ →* **Opnieuw configureren**.

- Kies een andere leverancier, of *Custom supplier (manual)* om je opslag, energiebelasting en
  btw aan te passen. Je huidige tarieven staan dan al ingevuld.
- Je entiteiten, hun **historie** en je voorspel-instellingen blijven behouden. Alleen de bron
  van de prijzen verandert, vanaf het moment dat je opslaat.

De voorspellingen stel je apart in via **Configureren**.

## Ontwikkeling / tests

```bash
pip install pytest
pytest
```

De tests draaien zonder HA-installatie (Home Assistant wordt gestubd) en gebruiken vastgelegde
JSON-fixtures — geen live API-calls.

Daarnaast draait `tests_ha/` de integratie in een **echte** Home Assistant: toevoegen (ook
Custom), opnieuw configureren, opties, sensoren en services. Dat werkt op Linux, macOS of
WSL, niet op Windows zelf:

```bash
pip install pytest-homeassistant-custom-component
pytest -c tests_ha/pytest.ini tests_ha
```

## Tools: prijzen naar CSV (PowerShell)

Los van Home Assistant kun je met [`tools/Get-DynTarPrices.ps1`](tools/Get-DynTarPrices.ps1)
de huidige + komende uurprijs (stroom & gas, beurs/all-in/opslag) van alle platforms ophalen
en naar CSV wegschrijven (Excel-klaar, `;`-gescheiden, NL-notatie):

```powershell
.\tools\Get-DynTarPrices.ps1 -Path prijzen.csv
```

## Licentie

[MIT](LICENSE) © Maurits van Rijnen
