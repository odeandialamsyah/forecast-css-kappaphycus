# Short-term forecasting of environmental suitability for *Kappaphycus alvarezii* in Indonesia

Code for the manuscript "How Far Can Machine Learning Beat Climatology? Short-Term Forecasting of
Environmental Suitability for Kappaphycus alvarezii Cultivation in Indonesia".
Authors: Ode Andi Alamsyah and Syafrial Fachri Pane.

## Contents
- `notebooks/forecast_css_v3.ipynb`: full pipeline, with outputs
- `data/`: data sources and attribution
- `results/`: result tables
- `requirements.txt`: dependencies

## Running
The notebook was written for Google Colab with Google Drive. Set `BASE_DIR` to your data folder, which needs:

    Marikultur_Indonesia/dataset_marikultur_2015_2025.parquet
    Bathymetry_GEBCO/gebco_2026_n6.0_s-11.0_w95.0_e141.0.nc
    EEZ_Indonesia/*.shp   (with the accompanying .shx, .dbf, .prj)

Run the cells in order. Results are written to `BASE_DIR/forecast_css_v3/`. The random seed is 42.
