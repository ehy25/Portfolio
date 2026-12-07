---
layout: project
title: "Lightweight Pedestrian Bridge Design"
description: "ENGRD 2020 Statics Portfolio Project"
image: /assets/images/TrussDiagram.png
---

## Project Overview

This project designs a lightweight and planar pin-jointed pedestrian truss bridge spanning a 12 m gap in Ithaca, NY. The goal of the design is to propose an efficient and symmetrical truss configuration, determine the internal forces of all members, choose a material and cross-section for the members, check the yielding, buckling, and deflection constraints including the self-weight and ensure that the weight of the structure is minimal. The required specifications of the bridge include a span of 12 m, a height of 2 to 3 m, width of 2 m, pin and roller support conditions, a 30 kN pedestrian load distributed uniformly on two longitudinal trusses symmetrically (15 kN on each truss), a minimum FOS of 2, and a maximum vertical deflection of 25 mm.

## Proposed Geometry and Engineering Drawing

![Dimensioned truss geometry](/assets/images/TrussDiagram.png)

A trapezoidal Pratt truss design was chosen based on the fact that it has a maximum allowable height of 3 m which helps minimize the chord forces while still keeping the internal diagonals in tension. Horizontal and vertical members have lengths of 3 m, while diagonal members have lengths of 4.243 m (3√2). This truss consists of 13 members, and 8 pin joints, therefore meeting the static determinacy criteria of m + r = 2j (16 = 16).

## Free-Body Diagram and Support Reactions

![Overall truss free-body diagram](/assets/images/OverallFBD.png)

Spreading the 15 kN pedestrian load uniformly along one 12 m truss gives:

$$w = \frac{15\text{ kN}}{12\text{ m}} = 1.25\text{ kN/m}$$

Global static equilibrium for one truss:

$$\sum F_x = 0 \rightarrow A_x = 0$$

$$\sum F_y = 0 \text{ (by symmetry)} \rightarrow A_y = E_y = \frac{15}{2} = 7.5\text{ kN}$$

## Member-Force Analysis (Method of Joints)

Since the truss is ideally modeled so that only the pin joints carry loads, the distributed load on each 3 m bottom-chord member is split equally between the two end joints. This means half of that member's load (1.5 m of the 1.25 kN/m distributed load) is on each side joint. For end joints A and E, which each connect to one bottom-chord member:

$$P_A = P_E = (1.25)(1.5) = 1.875\text{ kN}$$

Because interior joints B, C, and D each connect to two members compared to the one member in A and E, they carry double that load:

$$P_B = P_C = P_D = 2(1.875) = 3.75\text{ kN}$$

Top joints F, G, and H carry none of the pedestrian load. Method of Joints was used to solve for internal member forces (positive for tension, negative for compression). Because the truss is symmetrical, solving joints A, B, F, and G determines all 13 members (mirrored on the other side).

### Joint A

![Free-body diagram of joint A](/assets/images/JointA.png)

$$\sum F_y = 0: \quad 7.5 - 1.875 + F_{AF}\sin(45) = 0 \rightarrow F_{AF} = -7.955\text{ kN}$$

$$\sum F_x = 0: \quad F_{AB} + (-7.955)\cos(45) = 0 \rightarrow F_{AB} = +5.625\text{ kN}$$

### Joint B

![Free-body diagram of joint B](/assets/images/JointB.png)

$$\sum F_x = 0: \quad -5.625 + F_{BC} = 0 \rightarrow F_{BC} = +5.625\text{ kN}$$

$$\sum F_y = 0: \quad F_{BF} - 3.75 = 0 \rightarrow F_{BF} = +3.75\text{ kN}$$

### Joint F

![Free-body diagram of joint F](/assets/images/JointF.png)

$$\sum F_y = 0: \quad -3.75 - (-7.955)\sin(45) - F_{FC}\sin(45) = 0 \rightarrow F_{FC} = +2.652\text{ kN}$$

$$\sum F_x = 0: \quad F_{FG} - (-7.955)\cos(45) + (2.652)\cos(45) = 0 \rightarrow F_{FG} = -7.5\text{ kN}$$

### Joint G

![Free-body diagram of joint G](/assets/images/JointG.png)

$$\sum F_y = 0: \quad -F_{CG} = 0 \rightarrow F_{CG} = 0\text{ kN}$$

$$\sum F_x = 0: \quad -(-7.5) + F_{GH} = 0 \rightarrow F_{GH} = -7.5\text{ kN}$$

By symmetry about the middle, the right-half forces are the same as the left half:

| Member | L (m) | Force (kN) | State |
| :--- | :--- | :--- | :--- |
| AF, EH | 4.243 | -7.955 | C |
| FG, GH | 3 | -7.5 | C |
| AB, BC, CD, DE | 3 | +5.625 | T |
| BF, DH | 3 | +3.75 | T |
| FC, HC | 4.243 | +2.652 | T |
| CG | 3 | 0 | 0 |

## Material, Cross-Section Selection, and Self-Weight Verification

I chose to use Aluminum 6061 T6 ($$\rho = 2700\text{ kg/m}^3$$, $$E = 68.9\text{ GPa}$$, $$\sigma_y = 276\text{ MPa}$$) because of its good strength-to-weight ratio and availability/commonality. Hollow square cross-sections (70 mm x 70mm x 3 mm) were selected for all members, as this shape provides bending stiffness to resist Euler buckling.

Section properties (outer width 70 mm, inner width 64 mm):

$$A = 70^2 - 64^2 = 804\text{ mm}^2 = 8.04 \times 10^{-4}\text{ m}^2$$

$$I = \frac{70^4 - 64^4}{12} = 6.027 \times 10^5\text{ mm}^4 = 6.027 \times 10^{-7}\text{ m}^4$$

Each member's weight is calculated from its volume and density and split equally between its two end joints:

$$W_{3\text{ m}} = (2700)(8.04 \times 10^{-4})(3)(9.81) = 63.89\text{ N} \quad (31.94\text{ N per joint})$$

$$W_{4.243\text{ m}} = (2700)(8.04 \times 10^{-4})(4.243)(9.81) = 90.35\text{ N} \quad (45.17\text{ N per joint})$$

Adding each joint's weights to its pedestrian load gives the total loads and updated reactions (15 + 0.936 = 15.936 kN total per truss):

| Joint | Load (kN) | Weight (kN) | Total (kN) |
| :--- | :--- | :--- | :--- |
| A, E | 1.875 | 0.077 | 1.952 |
| B, D | 3.75 | 0.096 | 3.846 |
| C | 3.75 | 0.186 | 3.936 |
| F, H | 0 | 0.154 | 0.154 |
| G | 0 | 0.096 | 0.096 |

$$A_x = 0, \qquad A_y = E_y = \frac{15.936}{2} = 7.968\text{ kN}$$

Re-applying the same Method of Joints equations for joints A, B, F, and G with the updated reactions and forces gives the final member forces listed in the table in the next section.

## Stress and Buckling Analysis

Axial yielding and pin-ended Euler buckling (K = 1) are checked for every member. Members AF and EH feel the largest compression load in the truss (-8.508 kN) and are also the longest compression members (4.243 m), making them the worst case for both yielding and buckling:

$$\sigma = \frac{-8508}{8.04 \times 10^{-4}} = -10.58\text{ MPa} \rightarrow \text{FOS}_y = \frac{276}{10.58} = 26.08$$

$$P_{\text{cr}} = \frac{\pi^2 (68.9 \times 10^9)(6.027 \times 10^{-7})}{4.243^2} = 22.77\text{ kN} \rightarrow \text{FOS}_b = \frac{22.77}{8.508} = 2.68$$

Applying the same equations to all remaining members gives:

| Member | L (m) | Final Force F (kN) | Axial Stress (MPa) | Yield FOS | Buckling Load (kN) | Buckling FOS |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| AF, EH | 4.243 | -8.508 | -10.58 | 26.08 | 22.77 | 2.68 |
| FG, GH | 3 | -8.032 | -9.99 | 27.63 | 45.54 | 5.67 |
| AB, BC, CD, DE | 3 | +6.016 | +7.48 | 36.89 | N/A | N/A |
| BF, DH | 3 | +3.846 | +4.78 | 57.7 | N/A | N/A |
| FC, HC | 4.243 | +2.851 | +3.55 | 77.83 | N/A | N/A |
| CG | 3 | -0.096 | -0.12 | 2315.6 | 45.54 | 475.2 |

## Vertical Deflection Calculation

The vertical displacement is greatest at the midspan joint C, which is determined using the unit-load method. In order to determine the sagging of joint C, 1 N is applied virtually downwards at C with all other actual loads being stripped away, and then the Method of Joints is performed once again to determine the virtual forces n of each member. The product of each members’ actual deformation and virtual force is summed up to yield the vertical deflection at C:

$$EA = (68.9 \times 10^9)(8.04 \times 10^{-4}) = 5.54 \times 10^7\text{ N}$$

$$\delta_C = \sum \frac{n_i F_i L_i}{EA}$$

| Member Group | Count | L (m) | Real Force F (kN) | Virtual Force n | Group Deflection (mm) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| AB, BC, CD, DE | 4 | 3 | +6.016 | +0.5 | 0.65 |
| FG, GH | 2 | 3 | -8.032 | -1 | 0.87 |
| BF, DH | 2 | 3 | +3.846 | 0 | 0 |
| CG | 1 | 3 | -0.096 | 0 | 0 |
| AF, EH | 2 | 4.243 | -8.508 | -0.707 | 0.92 |
| FC, HC | 2 | 4.243 | +2.851 | +0.707 | 0.31 |
| Total | 13 | 43.971 | — | — | 2.75 |

Midspan deflection is 2.75 mm, well below the 25 mm limit.

## Total Structural Mass Calculation

$$L_{\text{truss}} = 9(3) + 4(4.243) = 43.97\text{ m}$$

$$m_{\text{truss}} = (2700)(8.04 \times 10^{-4})(43.97) = 95.45\text{ kg}$$

$$m_{\text{total}} = 2(95.45) = 190.9\text{ kg}$$

## Comparison of Design Iterations

The same verification workflow (including updated self-weight) was run on two tube sizes:

- Iteration 1 (50 mm x 50 mm x 3 mm): Passed yielding and deflection, but the 4.243 m end posts AF and EH failed Euler buckling with a factor of safety of 0.94 (below 2).
- Iteration 2 (70 mm x 70 mm x 3 mm): Stepping up to 70 mm x 70 mm x 3 mm increased the moment of inertia by 189.1% for a 42.6% mass increase, passing all requirements.

| Metric | Iteration 1 (50 x 50 x 3 mm) | Iteration 2 (70 x 70 x 3 mm) | Limit |
| :--- | :--- | :--- | :--- |
| Area (mm²) | 564 | 804 | — |
| Moment of inertia (mm⁴) | 2.085 x 10⁵ | 6.027 x 10⁵ | — |
| Total mass (kg) | 133.9 | 190.9 | Minimize |
| Min yield FOS | 18.66 | 26.08 | > 2 |
| Min buckling FOS (at AF, EH) | 0.94 | 2.68 | > 2 |
| Midspan deflection (mm) | 3.85 | 2.75 | < 25 |
| Result | Fail | Pass | — |

## Final Verification and Recommendations

As verified through the calculations above, the final 70 mm x 70 mm x 3 mm Aluminum 6061 T6 truss meets all project requirements, achieving a minimum yield FOS of 26.08, a minimum buckling FOS of 2.68, a midspan vertical deflection of 2.75 mm, and a total structural mass of 190.9 kg across both trusses.

To improve the design in a real-world build:

- Add bracing on the top and bottom across the 2 m width to help decrease buckling in the more heavily loaded compression members.
- Include a thermal expansion gap at the roller end so that the bridge can expand and contract safely with the large temperature changes in Ithaca.
- Optimize total weight even more by having different member thicknesses instead of keeping every member uniform. Thinner sections would be used for lower-load members and thicker sections only on the highest-load bearing members.