# Survey Class

## Attributes

| Name                  | Data Type | Cardinality |
|-----------------------|-----------|-------------|
| field_id              | string    | 0..1        |
| observation_purpose   | string    | 0..1        |
| observation_technique | string    | 0..1        |
| calibration_type      | string    | 0..1        |

### observation_purpose Values

* Followup
* Survey
* Calibration

### observation_technique Values

* Sidereal Drift Scan
* Non-Sidereal Drift Scan
* Sidereal Stare
* Non-Sidereal Stare
* Track-And-Stack

### calibration_type Values

* Flat Field
* Dark
* Bias
* Fringe Correction

## Classes

* [[Image_Corners|Image_Corners_Class]]
* [[Limiting_Magnitudes|Limiting_Magnitudes_Class]]
* [[Rollover|Rollover_Class]]
