## Dataset Contents

The complete simulation dataset is provided in the Excel file:

`data/groundwater_evaporation_simulation_data.xlsx`

The dataset contains 393,216 simulation records and 11 variables. Each record represents one numerical simulation scenario.

### Data Description

| Variable | Description | Unit / Format |
|---|---|---|
| city | City representing the climatic condition | Categorical |
| P | Annual precipitation | cm |
| PE | Annual potential evaporation | cm |
| mat1 | Soil texture of the first layer | Categorical |
| mat2 | Soil texture of the second layer | Categorical |
| mat3 | Soil texture of the third layer | Categorical |
| mat4 | Soil texture of the fourth layer | Categorical |
| mat5 | Soil texture of the fifth layer | Categorical |
| mat6 | Soil texture of the sixth layer | Categorical |
| GWTD | Groundwater table depth | cm |
| Kgw | Groundwater evaporation coefficient | Dimensionless (-) |

### Soil Texture Codes

Each soil profile consists of six layers with thicknesses of 20, 40, 80, 120, 200, and 240 cm from top to bottom.

The soil texture variables use the following abbreviations:

- S: Sand
- L: Loam
- SI: Silt
- C: Clay

The variables `mat1`–`mat6` represent the soil textures assigned to the first through sixth soil layers, respectively.

### Climatic Conditions

Six cities were selected to represent different climatic environments:

| City | Climatic Classification |
|---|---|
| Guangzhou | Humid |
| Wuhan | Humid |
| Kunming | Semi-humid |
| Harbin | Semi-humid |
| Shijiazhuang | Semi-arid |
| Korla | Arid |

The annual precipitation (P) and potential evaporation (PE) values are included in the dataset for each climatic condition.

### Groundwater Table Depths

Sixteen groundwater table depths (GWTDs) were considered:

10, 20, 30, 40, 50, 70, 90, 120, 150, 200, 250, 300, 400, 500, 600, and 700 cm.

### Simulation Scenario Design

The dataset covers 393,216 combinations:

16 groundwater table depths × 6 climatic conditions × 4⁶ soil texture combinations = 393,216 scenarios.

