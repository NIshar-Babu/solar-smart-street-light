# Solar Smart Street Light with Automatic ON/OFF Circuit

## Overview
A triangular cardboard-housed solar street light prototype that charges rechargeable lithium-ion cells during daylight and automatically switches a 5-LED strip on at night using an LDR (photoresistor) and transistor switching stage.

- **Video Demonstration:** [YouTube Short (@TinkerVolt)](https://www.youtube.com/shorts/OA1UotaFEWQ)

## Components Used
- 2x Solar panels (6V, 100mA label)
- 2x Lithium-ion rechargeable cells
- Micro-USB charging/protection PCB module
- 2x Electrolytic capacitors (25V, 1000uF)
- 1x LDR (photoresistor)
- 1x TO-92 transistor
- Resistors (10kOhm, 1.5kOhm)
- 5-LED SMD strip
- Rocker switch and cardboard enclosure

## Working
1. Two solar panels mounted on top of the enclosure supply charging power through the charging/protection module to the lithium-ion cells.
2. An LDR and resistor divider bias the transistor switching stage based on ambient light.
3. During outdoor testing, the 5-LED strip remains off in daylight and turns on automatically at night.
