# evcc examples: Luxtronik heat pump + dynamic prices (NL)

Working [evcc](https://evcc.io) configurations from a Dutch home with a Luxtronik 2.1 heat pump, a dynamic
Tibber contract, PV and a home battery. Anonymised and parameterised; adapt to your own setup.
Tested with evcc 0.320 (Dec 2026).

| File | What it does |
|---|---|
| `heatpump-luxtronik-sgready.yaml` | Heat pump as `sgready` charger via the Luxtronik Smart-Home-Interface (Modbus TCP): solar-surplus boost with power following the surplus, preheating/DHW boost in cheap blocks of ≥ 1 h, extra boost on negative prices, dim (heating −2 K, DHW block) in expensive hours, correct int32 energy counter. "Heating needed" is measured (24 h outdoor average < 12 °C and room < 23 °C), not calendar-based. |
| `hems-dim-expensive-hours.yaml` | evcc custom HEMS: dims during the most expensive 25 % of the next 24 h (≥ 5 ct spread) and curtails PV on negative prices. Prices from epexprijzen.nl (no token). |
| `tariff-tibber-plus-epexpredictor.yaml` | Custom tariff: official Tibber prices while known, then EPEX Predictor estimates converted to all-in, so the optimizer gets up to ~48 h horizon. |
| `home-assistant/automation-cheapest-25-limit.yaml` | Sets the heat pump loadpoint's `smartCostLimit` daily to the cheapest-25 % price. |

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

**NL:** Werkende evcc-configs voor een Luxtronik-warmtepomp met dynamisch (Tibber) contract: zonne-overschot, voorverwarmen in goedkope blokken, extra boost bij negatieve prijs, dimmen in dure uren. Zie de tabel hierboven; vervang de placeholders en pas de belastingconstanten elk jaar per 1 januari aan.

## License
MIT
