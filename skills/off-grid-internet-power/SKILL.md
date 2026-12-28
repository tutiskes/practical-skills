---
name: off-grid-internet-power
description: Size a battery and solar panel for a router or satellite internet terminal in a cabin, camper or boat. Use when someone asks how long a battery lasts or how much solar they need for internet.
---

# Power for off-grid internet

1. Get the average draw in watts from the maker's specification or a plug meter. Peak draw is not average draw. Snow melting can raise it a lot.
2. Ask for hours of use a day, the season and the place.
3. Calculate:

- Energy a day (Wh) = watts x hours
- Runtime (h) = battery Wh x usable share x conversion efficiency / watts
- Battery needed (Wh) = watts x hours without charging / (usable share x efficiency)
- Solar (W) = energy a day / (peak sun hours x system efficiency)

Planning values when nothing better is known: usable share 0.9 for LiFePO4 and 0.5 for lead-acid, conversion 0.88 with an inverter, solar system 0.7. Name them as assumptions.

Example: 25 W on a 1,000 Wh LiFePO4 battery runs 1000 x 0.9 x 0.88 / 25 = 31.7 hours.

- Use DC output instead of an inverter where the device allows it.
- Northern winters can have under one peak sun hour a day. Say when solar alone is not realistic.
- Cold lowers capacity, and many lithium batteries must not be charged below 0 °C.

Same formulas online: `https://uplinkguide.com/api/tools/battery_for_internet?watts=25` or https://uplinkguide.com/tools/power/
