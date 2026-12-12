# evcc examples: Luxtronik heat pump + dynamic prices (NL)

Working [evcc](https://evcc.io) configurations from a Dutch home with a Luxtronik 2.1 heat pump, a dynamic
Tibber contract, PV and a home battery. Anonymised and parameterised; adapt to your own setup.
Tested with evcc 0.320 (Dec 2026).

| File | What it does |
|---|---|
| `heatpump-luxtronik-sgready.yaml` | Heat pump as `sgready` charger via the Luxtronik Smart-Home-Interface (Modbus TCP): solar-surplus boost with power following the surplus, preheating/DHW boost in cheap blocks of ≥ 1 h, extra boost on negative prices, dim (heating −2 K, DHW block) in expensive hours, correct int32 energy counter. "Heating needed" is measured (24 h outdoor average < 12 °C and room < 23 °C), not calendar-based. |
| `hems-dim-expensive-hours.yaml` | evcc custom HEMS: dims during the most expensive 25 % of the next 24 h (≥ 5 ct spread) and curtails PV on negative prices. Prices from epexprijzen.nl (no token). |
| `pv-meter-solis-curtail.yaml` | Custom PV meter for a Solis S6 hybrid: on negative prices (HEMS `curtailedpercent` = 0) PV off + fixed grid import via Remote Dispatch, with watchdog and inverter failsafe. Not yet tested with a real negative price. |
| `tariff-tibber-plus-epexpredictor.yaml` | Custom tariff: official Tibber prices while known, then EPEX Predictor estimates converted to all-in, so the optimizer gets up to ~48 h horizon. |
| `home-assistant/automation-cheapest-25-limit.yaml` | Sets the heat pump loadpoint's `smartCostLimit` daily to the cheapest-25 % price. |

## Background: why these exist

**1. Heat pump (`heatpump-luxtronik-sgready.yaml`).** The built-in evcc `luxtronik` template (Alpha Innotec, Novelan, Buderus, …)
covers the basics: SG-Ready dim via a hard power limit and a fixed boost offset. It does not support the optimisations I wanted:
boost power that follows the solar surplus, price-aware preheating only in cheap blocks (to avoid extra compressor starts),
a stronger boost on negative prices, a measured "heating needed" condition, a gentler dim (lower heating instead of a hard
limit, block DHW only when the tank is nearly full) and a correct energy counter. These could be integrated into the official
template as options, ideally for all Luxtronik 2.1 heat pumps, since they all expose the same SHI registers.

**2. HEMS dimming (`hems-dim-expensive-hours.yaml`).** For an EV charger and car, evcc already steers on dynamic tariffs through
its optimizer. A heat pump is not yet planned by the optimizer, so this uses the HEMS "dim" signal to keep the heat pump down
during the most expensive hours of the day.

**3. Tariff (`tariff-tibber-plus-epexpredictor.yaml`).** Feeds the optimizer with future prices *without* replacing the officially
published ones: official prices are used as long as they are known, a forecast only fills the gap after them. I use Tibber and
the EPEX Predictor by batzill, and the formula reproduces Tibber's price build-up (VAT, energy tax, fee). The same idea works
with any price source: change the source and adapt the formula to your own supplier.
*Note:* evcc ≥ 0.320 also has a built-in `merged` tariff (primary + secondary, e.g. real prices + forecast). Use that if your
forecast source already delivers all-in prices or you can configure the fees there; this custom version is mainly useful when
you need a supplier-specific price formula.

**4. Home Assistant automation.** evcc cannot set a loadpoint's price limit relative to the day's prices (for example "the cheapest
25 %") by itself, so this runs in Home Assistant for now. If evcc adds a relative/percentile limit, this automation is no longer needed.

### Ideas for upstream evcc
- Optional advanced modes in the `luxtronik` template (surplus-following boost, soft dim, DHW block, measured heating need).
- Heat pumps planned by the optimizer, like EV charging.
- A relative price limit (percentile of the coming 24 h) for loadpoints: requested in [evcc#37112](https://github.com/evcc-io/evcc/issues/37112).

## Setup
1. Enable the SHI on the heat pump: SERVICE → Systemsteuerung → Konnektivität → Smart-Home-Interface (SW ≥ V3.90.1).
2. Add a heat pump charger of type *custom* in evcc and paste `heatpump-luxtronik-sgready.yaml`; replace `<HEATPUMP_IP>` and the loadpoint title `"Heat pump"` in the `LIMIT` jq expression.
3. Loadpoint: mode **Smart**, min 1 A / max ~5 A worked well for a ~3.5 kW unit.
4. Paste `hems-dim-expensive-hours.yaml` into a custom HEMS.
5. Optional: use the tariff YAML for both grid and feed-in; put in your Tibber token and **update the tax constants every 1 January**.
6. Optional: import the HA automation and adjust the entity id.

## Notes
- The Luxtronik SHI accepts only one Modbus client at a time on many setups; don't poll it from other tools in parallel.
- After an evcc restart the heat pump loadpoint can take several minutes before it reports status.
- NL net metering (*saldering*) ends 2027-01-01: feed-in will no longer equal the consumer price; adjust the feed-in tariff and the HEMS curtail rule.

---

**NL:** Achtergrond: het standaard Luxtronik-template ondersteunt deze optimalisaties niet; de warmtepomp wordt (nog) niet door de optimizer gepland, daarom HEMS-dimmen; het tarief vult de optimizer met toekomstprijzen zonder de officiële prijzen te vervangen (werkt met elke bron, formule aanpassen aan je leverancier); de HA-automatisering is nodig omdat evcc zelf geen relatieve prijslimiet kent. Werkende evcc-configs voor een Luxtronik-warmtepomp met dynamisch (Tibber) contract: zonne-overschot, voorverwarmen in goedkope blokken, extra boost bij negatieve prijs, dimmen in dure uren. Zie de tabel hierboven; vervang de placeholders en pas de belastingconstanten elk jaar per 1 januari aan.

## License
MIT
