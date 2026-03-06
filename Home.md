## Datasets used



| Tutorial | Class example   | Data                         | Format             | Exercise | Data                           | Format                   |
|----------|-----------------|------------------------------|--------------------------|----------|--------------------------------|--------------------------------|
| 1        | Cholera 1854    | John Snow                    | CSV                      | Ukraine  | Eurobarometer                  | DTA, zipped + GeoPackage       |
| 2        | Sharia law      | WVS                          | CSV, XLSX, DTA           | BMI      | U.S. NHIS                      | DTA, zipped                    |
| 3        | Life expectancy | WB-WDI + QOG         | TSV + GeoJSON            | BMI      | U.S. NHIS + BRFSS              | DTA, zipped + TSV + shapefiles |
| 4        | Colonial origin | WB-WDI + QOG (same as Class 3) | TSV (same as Tutorial 3) | id.      | same as Class 4                |                                |
| 5        | Torture         | ESS                          | DTA, zipped              | id.      | same as Class 5                |                                |
| 6        | Fertility       | World Bank WDI + Barro & Lee | TSV                      | id.      | same as Class 6                |                                |
| 7        | Torture         | ESS (Class 5 subset)   | DTA, zipped              | --       | --                           |                                |
| 8        | (Mock exam)     | QOG                          | DTA                      | BMI      | U.S. NHIS (same as Exercises 2 and 3) | DTA, zipped                    |

## Examples

| Tutorial | Class   | Exercise |
|----------|-----------------|----------|
| 1        | Cholera 1854    | Ukraine  |
| 2        | Sharia law      | Obesity      |
| 3        | Life expectancy | Obesity      |
| 4        | Colonial origin | id.      |
| 5        | Torture         | id.      |
| 6        | Fertility       | id.      |
| 7        | Torture         | --       |
| 8        | (Mock exam)     | Obesity      |

## Datasets

- 4 different examples of __survey data__ -- U.S. NHIS (thrice), ESS (twice), WVS, Eurobarometer
  - NHIS is used thrice, ESS twice, others once
  - survey examples make up 8 of the 15 demos
  - all data are in Stata format, sometimes zipped
  - largest files are WVS (DTA, 1.2 MB), Eurobarometer (1.5 MB, zipped)
- 4 examples of __country-level data__ -- World Bank (WDI), QOG, Barro & Lee
  - country-level examples make up 7 of the 15 demos
  - data in either TSV or DTA format
- as bonuses, 4 examples of spatial data
  - largest file is GeoJSON (5 MB)

| Tutorial | Class                        | Format                   | Exercise                       | Format/Size                    |
|----------|------------------------------|--------------------------|--------------------------------|--------------------------------|
| 1        | John Snow                    | CSV                      | Eurobarometer                  | DTA, zipped + GeoPackage       |
| 2        | WVS                          | CSV, XLSX, DTA           | U.S. NHIS                      | DTA, zipped                    |
| 3        | World Bank WDI + QOG         | TSV + GeoJSON            | U.S. NHIS + BRFSS              | DTA, zipped + TSV + shapefiles |
| 4        | World Bank WDI + QOG         | TSV (same as Tutorial 3) | same as Class 4                |                                |
| 5        | ESS                          | DTA, zipped              | same as Class 5                |                                |
| 6        | World Bank WDI + Barro & Lee | TSV                      | same as Class 6                |                                |
| 7        | ESS (subset of Tutorial 5)   | DTA, zipped              | none                           |                                |
| 8        | QOG                          | DTA                      | U.S. NHIS (same as Exercise 2) | DTA, zipped                    |

Entire repository ~ 50 MB