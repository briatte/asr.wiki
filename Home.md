## Datasets used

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

Entire repository ~ 50 MB
