# Madrid Rental Market: Segmentation and Rent Modeling

An end-to-end analysis of **2,070 rental listings in Madrid (2026)**. The listings are cleaned, reduced to three latent factors, grouped into five market segments, and then modeled with segment-specific regressions that estimate fair rent and flag underpriced listings.

All the work is in [`madrid_rent_analysis.ipynb`](madrid_rent_analysis.ipynb).

![Segments in factor space](figures/segments_factor_space.png)

## Pipeline

**1. Data cleaning**
- Parsed listing type (flat, studio, penthouse, duplex, detached, terraced) out of the Spanish address text.
- Imputed missing bedrooms: 0 for studios, otherwise the median within listing type × size band.
- Imputed floor, elevator and exterior-facing flags. Houses get structural defaults. For flats, a Mann–Whitney test first checked whether missingness relates to rent, then floor got the district median and the flags got the mode, with an indicator column kept for each imputation.
- Removed duplicates and data-entry errors, found with log rent-per-m² z-scores *within each district*.
- Engineered `log_Rent`, `log_SqMt`, `Rent_m2`, a district price index, and Periphery / Mid / Prime zones.

**2. Exploratory analysis**: rent distributions, correlations, and rent by property type, district, floor and orientation.

**3. Dimension reduction (factor analysis)**
- Bartlett's test (p < 0.001), KMO and VIF checks, then scree plot and Kaiser criterion → **3 factors** (54% communality):
  **Size**, **Location premium**, **Building height/modernity**.
- Compared against a solution without `Outer`, plus varimax and oblimin rotations.

**4. Segmentation**
- Compared factor scores against raw z-scored, MinMax-scaled and house-type-augmented inputs, using Ward hierarchical clustering and K-means.
- Final model: **K-means, k = 5** (silhouette 0.37). It is stable across seeds (ARI ≥ 0.98) and agrees reasonably with Ward (ARI 0.65).
- Profiled the segments with ANOVA and standardized-mean heatmaps:

| Segment | n | Median rent | Median €/m² | Median m² |
|---|---|---|---|---|
| Walk-up flats | 187 | €851 | 14.9 | 60 |
| Compact central flats | 736 | €1,435 | 20.2 | 75 |
| Outer-district flats | 559 | €1,182 | 13.8 | 86 |
| Large prime family flats | 490 | €2,963 | 15.2 | 195 |
| Houses & chalets | 95 | €4,073 | 9.8 | 400 |

**5. Rent regression (compact central vs. outer-district flats)**
- Log-log OLS per segment, with a train / test / 10% held-out split.
- Linear and log-log specifications compared on residual skew and Breusch–Pagan tests.
- Feature selection: RFECV, then backward elimination on robust p-values (district dummies kept as a block).
- Final models use HC3 robust standard errors and are checked for influential points with Cook's distance.

| Held-out 10% | MAE | RMSE | MAPE | R² |
|---|---|---|---|---|
| Compact central flats | €334 | €500 | 19.3% | 0.42 |
| Outer-district flats | €148 | €203 | 12.1% | 0.74 |

Key effects: the size elasticity of rent is **0.66** (central) and **0.56** (outer), each floor adds about **2.3%**, and district premiums range from −25% (Tetuán vs. Centro) to +26% (Moncloa vs. Fuencarral).

**6. Opportunity finder**: listings priced more than 1.5 residual SDs below their predicted rent are flagged as potential deals (59 listings).

## Figures

| | |
|---|---|
| ![Rent per m² by district](figures/rent_m2_by_district.png) | ![Cluster profiles](figures/cluster_profiles.png) |
| ![Silhouettes](figures/silhouettes.png) | ![Real vs predicted](figures/real_vs_predicted.png) |

## Data

The dataset is a snapshot of 2,070 Madrid rental listings collected from [Idealista](https://www.idealista.com/), Spain's main property portal. It was provided as course material, so the original scrape date and collection method are not documented.

**The data is not included in this repository** because the listings belong to Idealista. Every result, table and chart can still be seen in the rendered notebook. To re-run the analysis, place a file named `Houses for rent in Madrid_2026.xlsx` in the repository root with these columns: `Id, District, Address, Number, Area, Rent, Bedrooms, Sq.Mt, Floor, Outer, Elevator, Penthouse, Cottage, Duplex, Semidetached`.

## Repository contents

| File | Description |
|---|---|
| `madrid_rent_analysis.ipynb` | Full analysis notebook, with outputs. Also writes `Houses_segmented.xlsx` and `Regression_results.xlsx` when run |
| `figures/` | Saved plots |

## Running it

```bash
pip install -r requirements.txt
jupyter notebook madrid_rent_analysis.ipynb
```

Tested with Python 3.13. `kaleido` is only needed to export the Plotly figures as PNG.
