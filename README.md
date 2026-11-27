# CleanSL: Community Waste Reporting and Collection Planner

**CleanSL** is a program design that lets households in Freetown, Sierra Leone report waste, ranks the reports by urgency, and plans truck routes so that the most urgent waste is collected first.

This repository contains the algorithm, pseudocode and flowcharts for the **PROG101 Principles of Programming Logic and Design** individual assignment, *Designing Logical Solutions for Sierra Leone Community Challenges*, together with a runnable Flowgorithm program.

- **Student:** [Your Name]
- **Student ID:** [Your ID]
- **Institution:** Limkokwing University, Sierra Leone
- **Examiner:** Elijah Fullah

---

## 1. The problem

Waste in Freetown is often collected late or unevenly. Full bins, hazardous waste and blocked drains can be left for days because collectors do not know where the most urgent need is. Blocked drains make this worse in the rainy season because they contribute to flooding.

CleanSL gives households a simple way to report waste and gives collectors a ranked list so that limited trucks are sent where they matter most.

## 2. What the program does

The program has a menu with four options:

| Choice | Action |
|---|---|
| 1 | **Register a household.** Stores a name, an 8-digit phone number and a ward, and gives the household an ID such as `HH1`. |
| 2 | **Submit a waste report.** Validates the report, calculates a priority score, labels it HIGH, MEDIUM or LOW, and saves it as `PENDING`. |
| 3 | **Collector dashboard.** Sorts pending reports by score and loads them onto trucks, then displays the route for each trip. |
| 4 | **Exit.** |

### Priority score

```
score = 0.5 x binLevel + typeWeight        (+ 25 if a drain is blocked)
score is capped at 100
```

| Waste type | Weight |
|---|---|
| HAZARDOUS | 30 |
| ORGANIC | 20 |
| GENERAL | 10 |
| RECYCLABLE | 5 |

| Score | Priority |
|---|---|
| 80 or more | HIGH |
| 50 to 79 | MEDIUM |
| Below 50 | LOW |

### Collector dashboard rules

- Only `PENDING` reports are considered, highest score first.
- A truck carries at most **100** units of waste.
- When the next report does not fit, the current route is shown and a new trip starts.
- At most **5** trips are planned per run. Reports that do not fit stay `PENDING` for the next run, and the dashboard shows how many are left.

## 3. Modular design

Each module does one job, which keeps the logic easy to test.

| Module | Purpose |
|---|---|
| `Main` | Menu loop and calls to the other modules |
| `displayMenu` | Shows the four menu options |
| `registerHousehold` | Reads and validates household details and creates an ID |
| `getTypeWeight` | Returns the weight for a waste type |
| `isValidReport` | Checks bin level, waste type, household ID and waste volume |
| `calculatePriority` | Calculates the capped priority score |
| `classifyPriority` | Turns the score into HIGH, MEDIUM or LOW |
| `submitWasteReport` | Reads a report, validates it, scores it and saves it |
| `runCollectorDashboard` | Sorts pending reports and plans truck trips |

## 4. Repository contents

| File | Description |
|---|---|
| `README.md` | This file |
| `CleanSL.fprg` | Runnable Flowgorithm program |
| `CleanSL_Flowcharts.docx` | Flowcharts for each module, with a symbol legend |
| `LICENSE` | MIT License |

## 5. How to run it

1. Install **Flowgorithm** (the program was opened and tested with version 4.5.0).
2. Open `CleanSL.fprg` (File, then Open).
3. Press **Run** and type your answers in the console.

### Sample session

Type these inputs in order:

1. Choice `1`, then register three households:
   - Aminata Kamara, `76123456`, Kissy
   - Mohamed Sesay, `77654321`, Wellington
   - Fatmata Bangura, `78111222`, Congo Town
2. Choice `2` five times, with these reports (household, waste type, bin level, blocked drain, volume):
   - HH1, HAZARDOUS, 90, Y, 40
   - HH2, ORGANIC, 70, N, 50
   - HH3, GENERAL, 40, N, 30
   - HH1, RECYCLABLE, 60, Y, 20
   - HH2, HAZARDOUS, 100, Y, 60
3. Choice `3` for the dashboard, then `4` to exit.

Expected results:

| Report | Score | Priority |
|---|---|---|
| R1 | 100 | HIGH |
| R2 | 55 | MEDIUM |
| R3 | 30 | LOW |
| R4 | 60 | MEDIUM |
| R5 | 100 (105 capped) | HIGH |

```
Trip 1: [ R1 R5 ]
Trip 2: [ R4 R2 R3 ]
Reports handled: 5  Trips: 2  Still pending: 0
```

### Input rules

- Phone numbers must be exactly 8 characters, and the name must not be empty.
- Waste types must be typed in capitals: `HAZARDOUS`, `ORGANIC`, `GENERAL` or `RECYCLABLE`.
- Blocked drain is answered with `Y` or `N` in capitals.
- Bin level must be 0 to 100, and waste volume must be more than 0 and no more than the truck capacity (100).
- Invalid input shows an error message and asks again.

### Notes on the Flowgorithm version

Flowgorithm has no constants, global variables or records, so the pseudocode was adapted:

- The constants are ordinary variables in `Main`: `limitHigh` (80), `limitMedium` (50), `bonusDrain` (25), `truckCap` (100) and `tripLimit` (5).
- Households and reports are stored in parallel arrays, such as `hhID[]` and `rScore[]`.
- Modules that change a count return the new count to `Main`.

## 6. Links to the Sustainable Development Goals

| SDG | How CleanSL supports it |
|---|---|
| **SDG 11: Sustainable Cities and Communities** | Better waste collection and cleaner neighbourhoods in Freetown |
| **SDG 3: Good Health and Well-being** | Hazardous waste is ranked first, which reduces exposure to harm |
| **SDG 6: Clean Water and Sanitation** | A blocked-drain bonus raises the priority of reports that affect drainage |
| **SDG 12: Responsible Consumption and Production** | Waste types are recorded, which supports separating recyclable waste |

## 7. Open source and Digital Public Goods

- **Open source:** the project is released under the MIT License, so anyone can use, copy, adapt and share it, including councils, community groups and other students.
- **Digital Public Goods:** the design is intended to follow the principles of the Digital Public Goods Standard: open licensing, a clear link to the SDGs, open documentation, and no hidden data collection. This is a student design and has not been submitted for DPG certification.
- **Privacy:** only a name, phone number and ward are stored. A real deployment would need consent and secure storage.

## 8. Limitations and future work

- Phone numbers are only checked for length, not for digits only or for duplicates.
- Data is kept in memory and is lost when the program closes. A real version would use a database.
- Routes are planned by capacity and priority only. They do not use distance, roads or ward locations.
- Flowgorithm is used to show the logic. A production version would need a mobile or USSD interface, since many households use basic phones.

## 9. Testing

The logic was checked with a sample session and with a case of seven full-truck reports. The dashboard stopped at 5 trips and left 2 reports pending, as designed. The sample results above come from that check. The checks were run on a script that follows the same steps as the `.fprg` file, so please also run the sample session in Flowgorithm to confirm it on your machine.

## 10. License

Released under the MIT License. Copyright (c) 2026 [Your Name].
