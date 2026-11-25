# GeoAI-mapping

Open-pit mine mapping with Google Satellite Embedding and Random Forest.
Test area: Mae Moh mine, Lampang, Thailand (year 2023).

## What this project does
Draw points on a map (mine / not mine), train a Random Forest, and map mines across a study area.
No satellite image downloading or cloud masking needed.

## Data
- Google Satellite Embedding (annual, 10 m, 64 bands A00-A63), in Google Earth Engine:
  `GOOGLE/SATELLITE_EMBEDDING/V1/ANNUAL`
- Training points: drawn by hand on a satellite basemap.
  - Mine points: [about N]
  - Not-mine points: [about N] (forest, farmland, villages, water, roads, bare land)

## How to run (Google Colab)
1. Open `ee_api_colab_setup.ipynb` in Google Colab.
2. Get a free Earth Engine account (noncommercial) and a Google Cloud project.
3. Replace the project ID in `ee.Initialize(project="YOUR_PROJECT_ID")`.
4. Run the cells in order. Draw mine points first, then count them (`n_mine`),
   then draw not-mine points on the SAME map. Do not re-run the map cell, it clears all points.
5. Train the model, then map the result.

## Results (Mae Moh, 2023)
| Run | Accuracy | Kappa | Mine area |
|---|---|---|---|
| First | 87.5% | 0.74 | 48.2 km2 |
| After adding more not-mine points | 93.3% | 0.86 | 39.4 km2 |

Test area 2 ([name/coordinates]): the model gave 3.77 km2 in a 23.1 km2 box.
It marked pit edges and bare ground but not water-filled pits.

## Known limits (please read)
- Accuracy uses a random test split, so it is probably too high (nearby points leak between train and test).
  A spatial split is needed for a fair number.
- Labels are hand-drawn, not an official mine boundary.
- Water-filled pits are missed, because the model was trained on mostly dry pits.
- Trained on one mine type (lignite, Mae Moh). Other mine types (gold, tin, small-scale mining) need new labels.
- 10 m pixels are too coarse for very small pits.

## Next steps
- Add training points from the second area and re-train.
- Spatial train/test split.
- Compare with a U-Net on Sentinel-2.
- Detect artisanal and small-scale mining (ASM) with deep learning.

## Credits
Google Satellite Embedding dataset, produced by Google and Google DeepMind (CC BY 4.0).
Author: Manasit Sinsanthitet, Chiang Mai University.
