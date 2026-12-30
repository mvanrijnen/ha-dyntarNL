# DynTarNL — Dynamische stroom- & gastarieven (NL), optioneel met prijsvoorspellingen

Publiceert dynamische energietarieven van meerdere Nederlandse leveranciers als sensoren.
Je kiest je leverancier; de integratie bepaalt zelf het platform en de publieke prijs-API.
**Geen account of API-sleutel nodig.**

## Ondersteund
- **Volledige uitsplitsing (niets invullen):** Essent, Energiedirect, Frank Energie, easyEnergy
- **Custom supplier (manual)** (eigen opslag/belasting/btw): voor élke andere leverancier —
  o.a. de EnergyZero-merken (ANWB, Coolblue, …), Nieuwestroom, Vattenfall, Eneco, Tibber,
  Zonneplan, …

## Sensoren
Prijs-sensoren (all-in & beurs) voor stroom en gas, component-sensoren (belasting/opslag),
en teruglever-/negatieve-prijs binary sensors om direct op te schakelen (ZeroExport / accu).
De terugleverprijs staat in `sensor.dyntarnl_e_sell_now`, en als reeks (met voorspellingen aan
ook de voorspelde uren) in `sensor.dyntarnl_e_sell_table`.

> **Let op:** de oude `export_*`-entiteiten en `forecast_export` geven vanaf 1 januari 2027 een
> verkeerde terugleverprijs. Stap over op `sell_*`; zie [issue #5](https://github.com/mvanrijnen/ha-dyntarNL/issues/5).

## Klaar voor 2027 (vanaf 1.3)
Tariefperiodes per ingangsdatum (dynamisch, vast of variabel contract, saldering aan/uit,
terugleverkosten), in te stellen via de UI, en een inkoop- én verkooptabel per tijdslot.
Elk tijdslot rekent met de regels van zijn eigen periode, ook over de jaargrens.

## Optioneel: prijsvoorspellingen (vanaf 1.1)
Standaard uit. Aan te zetten via *Configureren*. DynTarNL voorspelt zelf niets: het leest
EPEX-voorspellingen (standaard 72 uur, instelbaar tot 7 dagen) uit bij externe voorspellers (EpexPredictor, Energy
Price Forecast EU), middelt ze gewogen, en corrigeert ze met je eigen leveranciersformule en
hun gemeten nauwkeurigheid. Volledige reeksen via `dyntarnl.get_prices`.

> Onofficieel; geen affiliatie met de leveranciers.
