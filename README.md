# 2027 US Appliance Wattage, Power Station & Solar Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Interactive Calculators](https://img.shields.io/badge/Interactive%20Tools-WattReady.app-D97706)](https://wattready.app)

Open engineering reference dataset for **home backup power, generator sizing, CPAP battery runtime, and off-grid solar calculations** — curated by [**WattReady**](https://wattready.app).

* **Generator Wattage Calculator:** [wattready.app/calculators/generator-wattage](https://wattready.app/calculators/generator-wattage)
* **Solar Panel & Battery Sizing Calculator:** [wattready.app/calculators/solar-panel-sizing](https://wattready.app/calculators/solar-panel-sizing)
* **RV & Off-Grid Solar Calculator:** [wattready.app/calculators/rv-solar](https://wattready.app/calculators/rv-solar)
* **Full Appliance Wattage Reference:** [wattready.app/wattage](https://wattready.app/wattage)

## Highest Starting-Surge Appliances (Watch Out for 240V / Motor LRA)

| Appliance | Category | Voltage | Running Watts | Starting Surge | Est. Daily Wh |
|---|---|---:|---:|---:|---:|
| **Tankless Water Heater** | HVAC & Water | 240V | 18,000 W | **18,000 W** | 18,000 Wh |
| **Central AC** | HVAC & Water | 240V | 3,500 W | **10,500 W** | 28,000 Wh |
| **Heat Pump** | HVAC & Water | 240V | 3,000 W | **9,000 W** | 24,000 Wh |
| **EV Charger** | Electronics | 240V | 7,680 W | **7,680 W** | 19,200 Wh |
| **Hot Tub** | HVAC & Water | 240V | 4,500 W | **5,500 W** | 9,000 Wh |
| **Water Heater** | HVAC & Water | 240V | 4,500 W | **4,500 W** | 13,500 Wh |
| **Clothes Dryer** | Kitchen | 240V | 3,000 W | **3,600 W** | 3,000 Wh |
| **Well Pump** | HVAC & Water | 240V | 1,200 W | **3,400 W** | 1,800 Wh |
| **RV Air Conditioner** | RV & Off-Grid | 120V | 1,500 W | **3,200 W** | 7,500 Wh |
| **Pool Pump** | HVAC & Water | 240V | 1,500 W | **3,200 W** | 12,000 Wh |

## Highest Residential Electricity Rates & Peak Sun Hours (Sample States)

| State | Avg Rate | Avg Monthly Bill | Annual Peak Sun Hrs | Winter Peak Sun Hrs |
|---|---:|---:|---:|---:|
| **California (CA)** | 31.4¢/kWh | $176/mo | 5.5 hrs | 3.6 hrs |
| **Massachusetts (MA)** | 30.5¢/kWh | $181/mo | 4.3 hrs | 2.5 hrs |
| **New York (NY)** | 27.8¢/kWh | $167/mo | 4 hrs | 2.4 hrs |
| **Michigan (MI)** | 20.6¢/kWh | $140/mo | 4 hrs | 2.1 hrs |
| **New Jersey (NJ)** | 19.8¢/kWh | $137/mo | 4.4 hrs | 2.7 hrs |
| **Pennsylvania (PA)** | 18.0¢/kWh | $153/mo | 4.2 hrs | 2.5 hrs |
| **Colorado (CO)** | 16.5¢/kWh | $116/mo | 5.4 hrs | 3.8 hrs |
| **Ohio (OH)** | 16.2¢/kWh | $143/mo | 4.1 hrs | 2.3 hrs |

## Files Included

| File | Records | Description |
|---|---:|---|
| [`data/us_appliance_wattages.csv`](data/us_appliance_wattages.csv) *(+ `.json`)* | 43 | 43 US household, HVAC, medical, and RV appliances with running/starting watts, nominal voltage (12V/120V/240V), and daily Wh. |
| [`data/home_and_rv_presets.csv`](data/home_and_rv_presets.csv) *(+ `.json`)* | 23 | Standard home blackout & RV boondocking load presets. |
| [`data/cpap_power_consumption.csv`](data/cpap_power_consumption.csv) *(+ `.json`)* | 4 | ResMed & Philips Respironics CPAP wattage curves (base pressure, humidifier, heated tube, DC voltage). |
| [`data/portable_power_stations.csv`](data/portable_power_stations.csv) *(+ `.json`)* | 29 | 29 LiFePO4 power stations with Wh, expandable Wh, AC continuous/surge watts, solar input, weight, USD/Wh, and 240V capability. |
| [`data/us_state_solar_and_electricity.csv`](data/us_state_solar_and_electricity.csv) *(+ `.json`)* | 16 | Residential electricity rates, monthly kWh, outage risks, and seasonal peak sun hours across 16 major US states. |
| [`data/us_solar_regions.csv`](data/us_solar_regions.csv) *(+ `.json`)* | 6 | Regional average US peak sun hours. |

## Quick Usage

```python
import pandas as pd

base = "https://raw.githubusercontent.com/asvirts/us-appliance-wattage-dataset/main/data"
appliances = pd.read_csv(f"{base}/us_appliance_wattages.csv")
stations = pd.read_csv(f"{base}/portable_power_stations.csv")

# Best value LiFePO4 power stations ($/Wh) with >= 1,000 Wh capacity
best_value = stations[(~stations["is_legacy_model"]) & (stations["capacity_wh"] >= 1000)]
print(best_value.sort_values("usd_per_wh")[["name", "capacity_wh", "continuous_watts", "approx_price_usd", "usd_per_wh"]].head(8))
```

## License & Citation

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**.

> Source: [WattReady 2027 US Appliance Wattage & Solar Dataset](https://wattready.app/wattage) (CC BY 4.0).

```bibtex
@dataset{wattready_appliance_wattage_2027,
  author       = {Virts, Andrew},
  title        = {2027 US Appliance Wattage, Portable Power Station, and State Solar Dataset},
  year         = {2026},
  publisher    = {WattReady},
  url          = {https://wattready.app/wattage}
}
```
