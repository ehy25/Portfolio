---
layout: project
title: "MAE 2210: Automobile Air-Conditioning System Redesign"
description: "Thermodynamic redesign and performance comparison converting a 6.50 kW automotive vapor-compression cycle from R-134a to R-1234yf."
technologies: [Thermodynamics, R-1234yf, Vapor-Compression Cycle]
image: /assets/images/acsystem.jpg
---

## Overview

An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, a complete R-134a baseline is specified. You will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system.

The purpose is to determine what changes when the refrigerant is changed, even though the required cooling service remains the same.

## Part A: R-1234yf Operating Pressures

Evaporator pressure ($$5^\circ\text{C}$$): $$P_1 = P_4 = 3.729\text{ bar abs}$$

Condenser pressure ($$50^\circ\text{C}$$): $$P_2 = P_3 = 13.021\text{ bar abs}$$

Compressor pressure ratio:

$$r_p = \frac{13.021}{3.729} = 3.49$$

Compared to R-134a ($$r_p = 3.64$$), the R-1234yf pressure ratio is 4.1% lower ($$-0.15$$).

## Part B: R-1234yf Thermodynamic States

| State | Description                              | Pressure (bar abs) | Temperature (°C) | Enthalpy (kJ/kg) | Entropy (kJ/kgK) | Specific Volume (m³/kg) | Quality (x) |
|:-----:|:-----------------------------------------|:------------------:|:----------------:|:----------------:|:----------------:|:-----------------------:|:-----------:|
| 1     | Saturated vapor, compressor inlet        | 3.729              | 5                | 366.52           | 1.5988           | 0.04822                 | 1.000       |
| 2s    | Isentropic compressor outlet (two-phase) | 13.021             | 50               | 388.14           | 1.5988           | -                       | 0.967       |
| 2     | Actual compressor outlet (superheated)   | 13.021             | > 50             | 395.35           | -                | -                       | -           |
| 3     | Saturated liquid, condenser outlet       | 13.021             | 50               | 269.25           | -                | -                       | 0.000       |
| 4     | Expansion-valve outlet (two-phase)       | 3.729              | 5                | 269.25           | -                | -                       | 0.392       |

### State Calculations

1. State 1 (Saturated vapor at $$5^\circ\text{C}$$):
   $$h_1 = 366.52\text{ kJ/kg}$$, $$s_1 = 1.5988\text{ kJ/(kg}\cdot\text{K)}$$, $$v_1 = 0.04822\text{ m}^3/\text{kg}$$, $$h_{f,1} = 206.47\text{ kJ/kg}$$.

2. State 3 (Saturated liquid at $$50^\circ\text{C}$$):
   $$h_3 = 269.25\text{ kJ/kg}$$.

3. State 4 (Isenthalpic expansion to $$5^\circ\text{C}$$):
   $$h_4 = 269.25\text{ kJ/kg}$$

   $$x_4 = \frac{269.25 - 206.47}{366.52 - 206.47} = 0.392$$

4. State 2s (Isentropic compression to $$13.021\text{ bar}$$):
   At $$50^\circ\text{C}$$, $$s_f = 1.2309\text{ kJ/(kg}\cdot\text{K)}$$, $$s_g = 1.6112\text{ kJ/(kg}\cdot\text{K)}$$, $$h_f = 269.25\text{ kJ/kg}$$, and $$h_g = 392.15\text{ kJ/kg}$$. Since $$s_{2s} = 1.5988 < s_g$$, State 2s lies inside the saturation dome.

   $$x_{2s} = \frac{1.5988 - 1.2309}{1.6112 - 1.2309} = 0.9674$$

   $$h_{2s} = 269.25 + 0.9674(392.15 - 269.25) = 388.14\text{ kJ/kg}$$

5. State 2 (Actual compressor outlet, $$\eta_c = 0.75$$):

   $$h_2 = 366.52 + \frac{388.14 - 366.52}{0.75} = 395.35\text{ kJ/kg}$$

   Since $$h_2 > h_g(50^\circ\text{C})$$, the actual discharge state is slightly superheated vapor.

## Part C: R-1234yf System Performance

1. Refrigeration effect:

   $$q_e = 366.52 - 269.25 = 97.27\text{ kJ/kg}$$

2. Required refrigerant mass flow rate:

   $$\dot{m} = \frac{6.50}{97.27} = 0.06682\text{ kg/s}$$

3. Compressor power:

   $$\dot{W}_c = (0.06682)(395.35 - 366.52) = 1.93\text{ kW}$$

4. Cooling COP:

   $$\text{COP}_R = \frac{6.50}{1.93} = 3.37$$

5. Condenser heat-rejection rate:

   $$\dot{Q}_c = 6.50 + 1.93 = 8.43\text{ kW}$$

6. Compressor inlet volumetric flow rate:

   $$\dot{V}_1 = (0.06682)(0.04822) = 0.003222\text{ m}^3/\text{s} = 11.60\text{ m}^3/\text{h}$$

## Part D: Conversion Evaluation (R-1234yf vs. R-134a)

| Quantity                            | R-134a Baseline | R-1234yf Redesign | Change |
|:------------------------------------|:---------------:|:-----------------:|:------:|
| Evaporator pressure (bar abs)       | 3.626           | 3.729             | +2.8%  |
| Condenser pressure (bar abs)        | 13.189          | 13.021            | -1.3%  |
| Compressor pressure ratio           | 3.64            | 3.49              | -4.1%  |
| Refrigeration effect (kJ/kg)        | 129.20          | 97.27             | -24.7% |
| Mass flow rate (kg/s)               | 0.05031         | 0.06682           | +32.8% |
| Compressor power (kW)               | 1.79            | 1.93              | +7.8%  |
| Cooling COP                         | 3.63            | 3.37              | -7.2%  |
| Condenser heat rejection (kW)       | 8.29            | 8.43              | +1.7%  |
| Compressor inlet volume flow (m³/h) | 10.19           | 11.60             | +13.8% |

1. The mass flow rate increases by +32.8%.
2. The inlet volumetric flow rate increases by +13.8%.
3. $$\frac{V_{d,\text{yf}}}{V_{d,134\text{a}}} = \frac{11.60}{10.19} = 1.138$$, so it requires a +13.8% larger compressor displacement.
4. Compressor power increases by +0.14 kW (+7.8%).
5. Cooling COP decreases by -0.26 (-7.2%).
6. Condenser heat rejection increases by +0.14 kW (+1.7%).
7. Evaporator pressure increases by +0.103 bar (+2.8%) and condenser pressure decreases by -0.168 bar (-1.3%).
8. Even when the cooling capacity and saturation temperature are the same, the compressor requires ~13.8% higher displacement and ~7.8% higher shaft power to pump the larger volume flow rate. The expansion valve would have to be modified to handle a 32.8% increase in mass flow with a lower pressure difference (9.29 bar vs. 9.56 bar) and a higher vapor quality (0.392 vs. 0.329).