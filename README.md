# Aviation Accident Analysis

## Overview

This project analyzes aviation accident data to identify professionally built airplane manufacturers and specific make/model combinations associated with comparatively favorable outcomes when accidents occur.

The analysis was conducted for a hypothetical airline/aircraft insurer interested in two primary safety outcomes:

1. The likelihood that an aircraft is completely destroyed during an accident.
2. The fraction of occupants who are seriously or fatally injured during an accident.

The project also investigates operational factors that may be associated with accident severity.

The original dataset contains aviation accident records spanning 1948–2023. Because the client is interested in aircraft that could potentially still be active, the analysis is restricted to professionally built airplanes involved in accidents from **1983 onward**, corresponding to the specified maximum 40-year aircraft lifetime.

> **Important limitation:** This analysis measures outcomes **conditional on an accident occurring**. It does not measure the probability that an aircraft will experience an accident. Fleet size, flight hours, departures, and other exposure measures are not available in the dataset.

---

## Business Questions

The analysis addresses four primary questions:

- Which aircraft manufacturers exhibit relatively low serious/fatal injury rates when accidents occur?
- Which specific make/model combinations exhibit favorable passenger injury outcomes?
- Which manufacturers exhibit relatively low aircraft destruction rates?
- What operational or environmental factors are associated with accident severity?

Because the client requested different recommendations for small and large passenger aircraft, aircraft are analyzed separately using an estimated occupant threshold of **20 occupants**.

Statistical robustness is also considered throughout the analysis. Manufacturer- and model-level comparisons use minimum sample thresholds so that recommendations are not driven primarily by aircraft represented by only a handful of accidents.

---

## Repository Structure

```text
dsc-course0-m8-lab/
│
├── data/
│   ├── AviationData.csv
│   ├── USState_Codes.csv
│   └── AviationData_cleaned.csv
│
├── Aviation_Accidents_Cleaning.ipynb
├── Aviation_Accidents_Data_Analysis.ipynb
├── README.md
└── LICENSE
```

### Notebooks

**`Aviation_Accidents_Cleaning.ipynb`**

Loads, inspects, filters, cleans, and transforms the original aviation accident dataset. It produces the cleaned CSV used by the analysis notebook.

**`Aviation_Accidents_Data_Analysis.ipynb`**

Performs exploratory data analysis, manufacturer and aircraft-model comparisons, visualizations, safety recommendations, and analysis of additional factors associated with accident severity.

---

## Dataset

The project uses aviation accident data containing information about accident events, aircraft characteristics, occupant injuries, aircraft damage, weather conditions, engine configuration, purpose of flight, and other operational variables.

The original dataset contains approximately **88,889 records and 31 columns**.

The analysis focuses on variables including:

- `Event.Date`
- `Aircraft.Category`
- `Amateur.Built`
- `Make`
- `Model`
- `Aircraft.damage`
- `Total.Fatal.Injuries`
- `Total.Serious.Injuries`
- `Total.Minor.Injuries`
- `Total.Uninjured`
- `Weather.Condition`
- `Number.of.Engines`
- `Engine.Type`
- `Purpose.of.flight`
- `Broad.phase.of.flight`

---

## Data Cleaning and Preparation

Several cleaning and transformation steps were required before analysis.

### Aircraft and Event Filtering

The dataset was restricted to records that:

- occurred from **1983 onward**;
- involved the `Airplane` aircraft category; and
- involved professionally built aircraft rather than amateur-built aircraft.

This aligns the analytical population with the client's request for professionally manufactured airplanes that could potentially remain relevant within a 40-year service-life assumption.

After the primary cleaning and filtering process, the dataset contained approximately **19,923 records**.

---

### Injury Metrics

Four occupant outcome fields were used:

- fatal injuries;
- serious injuries;
- minor injuries;
- uninjured occupants.

Missing injury-count values were treated as zero reported occupants in that injury category.

An estimated total occupant count was then constructed:

```text
Total Occupants =
Fatal Injuries
+ Serious Injuries
+ Minor Injuries
+ Uninjured
```

The primary human-safety measure was:

```text
Serious/Fatal Injury Fraction =
(Fatal Injuries + Serious Injuries) / Total Occupants
```

Records with no estimated occupants cannot produce a meaningful injury fraction and were excluded from comparisons requiring this measure.

---

### Aircraft Destruction

Aircraft damage categories were inspected and standardized.

A binary `Aircraft.Destroyed` measure was created to distinguish accidents in which the aircraft was reported as destroyed from accidents in which it was not.

This provides the second primary outcome requested by the client.

---

### Manufacturer Cleaning

The `Make` field contained inconsistent capitalization and naming conventions.

For example, manufacturers appeared under variations such as:

```text
CESSNA
Cessna
```

Manufacturer names were standardized to uppercase and stripped of unnecessary whitespace.

To improve statistical reliability, manufacturer-level comparisons were restricted to makes with a reasonable number of observations, generally using a minimum threshold of **50 records**.

---

### Model Cleaning

Missing model values were removed.

Model names alone were not sufficient to uniquely identify aircraft because identical model labels could occur under different manufacturers.

A combined identifier was therefore constructed:

```text
Plane.Type = Make + " | " + Model
```

Examples include:

```text
BOEING | 777
CESSNA | 172SP
PIPER | PA-20
```

For specific aircraft comparisons, only make/model combinations with at least **10 valid observations** were used.

---

### Other Variables

Additional variables were inspected and cleaned for later exploratory analysis:

- Engine Type
- Weather Condition
- Number of Engines
- Purpose of Flight
- Broad Phase of Flight

Equivalent unknown labels such as `UNK`, `Unk`, and `Unknown` were standardized where appropriate.

Columns with extremely high missingness and limited analytical value were removed from the cleaned dataset.

The resulting cleaned dataset was saved as:

```text
data/AviationData_cleaned.csv
```

---

# Exploratory Data Analysis

## Small vs. Large Aircraft

Aircraft were divided according to estimated occupant count:

- **Small aircraft:** fewer than 20 occupants
- **Large aircraft:** 20 or more occupants

The cleaned analytical data contained approximately:

- **18,077 small-aircraft accident records**
- **559 large-aircraft accident records**

This imbalance is important when interpreting the results, particularly for individual large-aircraft models.

---

# Manufacturer-Level Findings

## Small-Aircraft Manufacturers

Manufacturer comparisons considered both:

- mean serious/fatal injury fraction; and
- fraction of aircraft destroyed.

Several small-aircraft manufacturers appeared favorably across both measures.

Notable candidates included:

- **Stinson**
- **Aeronca**
- **Aviat Aircraft Inc**
- **Maule**
- **Bellanca**

Luscombe had the lowest observed aircraft destruction fraction among the qualifying small-aircraft makes, followed by Stinson, Taylorcraft, Aeronca, and Ercoupe.

The injury distributions also demonstrated why averages alone should not determine recommendations. Many manufacturers had accident outcomes concentrated near zero serious/fatal injuries while still containing isolated high-severity events.

Manufacturers performing well on **both** destruction and occupant-injury measures were therefore given greater consideration than manufacturers performing well on only one metric.

---

## Large-Aircraft Manufacturers

Among qualifying large-aircraft manufacturers, **Bombardier Inc** and **Bombardier** had the lowest observed aircraft destruction fractions, followed by **Embraer** and **McDonnell Douglas**.

**Embraer** also demonstrated relatively favorable serious/fatal injury outcomes.

**Boeing** had a comparatively favorable injury profile and was represented by a larger accident sample than several competing manufacturers, providing greater support for its estimated injury performance, although its observed destruction fraction was higher than several other qualifying manufacturers.

Manufacturer-name variations such as Bombardier/Bombardier Inc should be considered when interpreting these results because they may represent related manufacturer records recorded under different labels.

### Aircraft Destruction Rates by Manufacturer

![Aircraft destruction rates for small and large aircraft makes](images/make_destruction_rates.png)

---

# Specific Aircraft Recommendations

To avoid unstable comparisons based on very small numbers of accidents, individual make/model combinations were required to have at least **10 valid observations**.

## Large Aircraft

Only six large-aircraft make/model combinations met the minimum sample requirement.

| Aircraft | Mean Serious/Fatal Injury Fraction | Observations |
|---|---:|---:|
| Boeing 777 | 0.002 | 12 |
| Embraer EMB-145LR | 0.015 | 10 |
| Boeing 767 | 0.085 | 17 |
| Boeing 737 7H4 | 0.087 | 11 |
| Boeing 737 | 0.175 | 75 |
| Airbus A320 | 0.301 | 10 |

### Large-Aircraft Recommendation

The **Boeing 777** had the lowest observed mean serious/fatal injury fraction at approximately **0.2%**, followed by the **Embraer EMB-145LR** at approximately **1.5%**.

The Boeing 777 accident observations were also concentrated near zero serious/fatal injury fraction.

The standard Boeing 737 had a higher mean serious/fatal injury fraction, but its **75 qualifying observations** provide a substantially larger evidence base than the other large-aircraft models.

Based on accident injury outcomes, the **Boeing 777 and Embraer EMB-145LR** are the strongest preliminary large-aircraft candidates identified by this analysis.

These recommendations remain subject to the limitations of relatively small samples for several large-aircraft types.

### Large Aircraft Serious/Fatal Injury Outcomes

![Mean serious and fatal injury fraction for qualifying large aircraft types](images/large_plane_injury_rates.png)

---

## Small Aircraft

The ten qualifying small-aircraft types with the lowest mean serious/fatal injury fractions were:

| Aircraft | Mean Serious/Fatal Injury Fraction | Observations |
|---|---:|---:|
| Diamond Aircraft DA 20 C1 | 0.000 | 10 |
| Maule M-5-210C | 0.000 | 11 |
| Cessna 172SP | 0.000 | 12 |
| Schweizer G-164B | 0.000 | 10 |
| Stinson 108-1 | 0.022 | 15 |
| Cessna 180H | 0.035 | 33 |
| Cessna 180J | 0.040 | 25 |
| Cessna A185E | 0.041 | 17 |
| Piper PA-20 | 0.042 | 24 |
| Beech B19 | 0.044 | 15 |

Four qualifying models had no serious/fatal occupant injuries represented in the calculated mean:

- Diamond Aircraft DA 20 C1
- Maule M-5-210C
- Cessna 172SP
- Schweizer G-164B

These zero observed means should **not** be interpreted as evidence of zero risk because each is based on only 10–12 qualifying accident observations.

The **Cessna 180H** is particularly noteworthy. Its mean serious/fatal injury fraction was approximately **3.5%**, but that estimate was supported by **33 observations**, providing a larger evidence base than the models with observed means of zero.

### Small-Aircraft Recommendation

The **Cessna 172SP, Diamond Aircraft DA 20 C1, Maule M-5-210C, and Schweizer G-164B** demonstrated the lowest observed injury outcomes among qualifying models.

The **Cessna 180H** should also receive strong consideration because it combines a relatively low injury fraction with a substantially larger supporting sample.

---

# Additional Safety Factors

Two additional variables were investigated for relationships with both occupant injury severity and aircraft destruction:

1. Weather condition
2. Number of engines

Groups with insufficient observations were excluded from comparisons where appropriate.

---

## Factor 1: Weather Condition

Weather condition demonstrated one of the strongest associations with accident severity in the analysis.

| Weather | Accident Count | Mean Serious/Fatal Injury Fraction | Aircraft Destruction Rate |
|---|---:|---:|---:|
| VMC | 16,728 | 0.247 | 0.078 |
| IMC | 1,027 | 0.639 | 0.377 |
| Unknown | 223 | 0.544 | 0.441 |

### Interpretation

Accidents occurring under **Visual Meteorological Conditions (VMC)** had a mean serious/fatal injury fraction of approximately **24.7%**.

Under **Instrument Meteorological Conditions (IMC)**, the corresponding value increased to approximately **63.9%**.

Aircraft destruction showed an equally substantial difference:

- VMC: approximately **7.8%**
- IMC: approximately **37.7%**

Both comparisons are supported by substantial sample sizes.

Among accidents contained in this dataset, IMC accidents were therefore associated with considerably more severe occupant outcomes and a substantially greater probability of aircraft destruction than VMC accidents.

This is an **association**, not proof that IMC itself causes greater accident severity. Aircraft type, flight phase, pilot characteristics, mission, and other operational variables may contribute to the observed relationship.

### Weather and Accident Severity

![Serious and fatal injury fraction and aircraft destruction rate by weather condition](images/weather_safety_outcomes.png)

---

## Factor 2: Number of Engines

The two engine-count groups with sufficient samples were single-engine and twin-engine aircraft.

| Number of Engines | Accident Count | Mean Serious/Fatal Injury Fraction | Aircraft Destruction Rate |
|---:|---:|---:|---:|
| 1 | 15,616 | 0.268 | 0.082 |
| 2 | 2,417 | 0.323 | 0.195 |

### Interpretation

Single-engine aircraft had a mean serious/fatal injury fraction of approximately **26.8%**, compared with approximately **32.3%** for twin-engine aircraft.

Aircraft destruction occurred in approximately:

- **8.2%** of single-engine accident records
- **19.5%** of twin-engine accident records

Twin-engine aircraft therefore showed somewhat greater occupant injury severity and more than twice the observed destruction rate within this accident dataset.

This **does not mean that a second engine makes an aircraft less safe**.

Engine count is related to many other aircraft and operational characteristics, including aircraft size, mission, performance, passenger capacity, and operating environment. The observed relationship should therefore be viewed as a factor worthy of further investigation rather than a causal effect.

---

# Key Recommendations

Based on the accident outcomes represented in this dataset:

### Smaller Aircraft

Strong candidates include:

- **Cessna 172SP**
- **Diamond Aircraft DA 20 C1**
- **Maule M-5-210C**
- **Schweizer G-164B**
- **Cessna 180H**, particularly because of its larger supporting sample

At the broader manufacturer level, **Stinson, Aeronca, Aviat Aircraft Inc, Maule, and Bellanca** showed favorable combinations of occupant-injury and destruction outcomes.

### Larger Aircraft

The strongest model-level candidates are:

- **Boeing 777**
- **Embraer EMB-145LR**

The Boeing 767 and Boeing 737 7H4 also demonstrated comparatively favorable injury outcomes.

At the manufacturer level, **Bombardier/Bombardier Inc and Embraer** demonstrated favorable aircraft-destruction results, while **Boeing** provided a comparatively strong injury profile supported by a larger accident sample.

### Operational Considerations

**Weather condition appears highly relevant to accident severity.**

IMC accidents were associated with substantially higher serious/fatal injury fractions and aircraft destruction rates than VMC accidents.

**Engine count was also associated with different accident outcomes**, although this result should not be interpreted causally because aircraft with different engine configurations may differ systematically in many other ways.

---

# Limitations

Several limitations are important when interpreting this analysis.

### Accident Data Is Not Exposure Data

The dataset contains accidents rather than the total population of flights.

It therefore cannot determine:

```text
probability of accident = accidents / total flights
```

without additional exposure information.

A model with more recorded accidents may simply have more aircraft in service or accumulate substantially more flight hours.

For that reason, this project evaluates **severity conditional on an accident**, not overall accident probability.

### Sample Size

Some individual aircraft types have relatively few qualifying observations.

A minimum threshold of 10 accidents was used for model-level comparisons and larger thresholds were used for manufacturer/factor comparisons, but estimates based on 10–12 observations remain less stable than those based on dozens or thousands of observations.

### Missing Data

Several fields in the original dataset contain substantial missingness. Some variables therefore provide much stronger analytical coverage than others.

For example, `Broad.phase.of.flight` had extensive missing data after filtering, making it less suitable for robust comparison than weather condition or number of engines.

### Observational Relationships

Associations identified in this project should not automatically be interpreted as causal.

Aircraft design, age, operator, flight purpose, pilot experience, weather, terrain, flight phase, passenger capacity, and other factors may interact with accident outcomes.

---

# Conclusion

The analysis identifies meaningful differences in accident outcomes across aircraft manufacturers, specific aircraft types, and operating conditions while accounting for sample size and data limitations.

For smaller aircraft, several models showed extremely low observed serious/fatal injury fractions, with the **Cessna 180H** providing a particularly useful balance between favorable performance and a larger sample.

For larger aircraft, the **Boeing 777** and **Embraer EMB-145LR** produced the most favorable serious/fatal injury outcomes among models meeting the minimum sample requirement.

Weather was also strongly associated with accident severity. IMC accidents had substantially higher serious/fatal injury and aircraft-destruction rates than VMC accidents.

These findings can help an aircraft insurer identify aircraft and operating conditions worthy of additional consideration. However, a complete insurance risk model should supplement this accident dataset with exposure measures such as **fleet size, flight hours, departures, aircraft age, and utilization** before drawing conclusions about overall accident risk.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git
- GitHub

---

## Project Workflow

1. Load and inspect the raw aviation dataset.
2. Evaluate missingness and data types.
3. Filter records according to the client's business requirements.
4. Clean manufacturer, model, injury, damage, and operational fields.
5. Construct serious/fatal injury and aircraft-destruction metrics.
6. Save a reusable cleaned dataset.
7. Separate small and large aircraft.
8. Compare manufacturers using aggregated safety outcomes.
9. Compare specific make/model combinations with minimum sample thresholds.
10. Examine distributions rather than relying only on averages.
11. Analyze weather and engine count as additional safety factors.
12. Develop evidence-based recommendations while documenting statistical limitations.

