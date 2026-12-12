---
title: Power Budget
---

## Overview

![budget1](picA.png)

![budget2](picB.png)

## Conclusions

The Spider Leg subsystem uses a **9 V, 3 A DC power supply** and two LM7805 regulators. One regulator powers the 5 V logic rail, and the other powers the 5 V servo rail.

| Power budget item | Estimated current with 25% design margin |
|---|---:|
| 5 V logic rail | 276.25 mA |
| 5 V servo rail | 1,512.5 mA |
| Combined draw from the 9 V supply | Approximately 1.79 A |
| Remaining capacity on the 9 V supply | Approximately 1.21 A |

The input supply has enough current for the estimated load. The servo regulator is the limiting component. Its rail budget exceeds the nominal **1,500 mA** rating by **12.5 mA**. At the estimated stall load, the servo regulator could dissipate about **4.84 W**. The assembled board has no separate heat sink, so continuous operation at stall has not been verified.

These figures are design estimates. The input current calculation excludes regulator ground current and startup transients.
			
## Resouces

The power budget as a PDF download is available [*here*](updated_power_budget.pdf), and a Microsoft Excel Sheet [*here*](Spider_Leg_Power_Budget.xlsx).

