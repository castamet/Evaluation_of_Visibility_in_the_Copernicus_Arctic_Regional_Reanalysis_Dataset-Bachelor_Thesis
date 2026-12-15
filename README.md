# Evaluation-of-Visibility-in-the-Copernicus-Arctic-Regional-Reanalysis-Dataset---Bachelor-Thesis
This repository contains the code used for the analysis presented in my bachelor thesis. Data sources are referenced where neccessary.

## Code Modules  
### Model data download  
Final_Model_download.ipynb (Jupyter notebook)  
> [!NOTE]
>The output of this notebook was shortened in this repository for better readability.  
- Reads in ship coordinates with timestamps and projects these into native model grid.
  - Tracking files:
    - arctic_tracking.csv: Contains all coordinates of RV Polarstern from timestamps where there is data in visiometer measurement datasets and SYNOP observations (Used for download of CARRA reanalysis visibility data).
    - midday_modified_tracking.csv: Same as arctic_tracking.csv but only where timestamp is 12:00 UTC (Used for download of CARRA forecast visibility data).  
    - ship_radio.csv: Contains coordinates of RV Polarstern from timestamps where model and SYNOP observation visibilities mismatched and the temporal distance of there timestamps to a radiosonde launch is 90 minutes or smaller (Used for download of CARRA relative humidity data).  
- Checks if coordinates lie within coverage of CARRA domains.  
- Writes API requests to Copernicus server (10.24381/cds.e3c841ad, 10.24381/cds.713858f6) for timestamps where ship was within CARRA coverage.  
- Downloads chosen (variable, times) model data from Climate Data Store (https://cds.climate.copernicus.eu/)  
- Cuts downloaded data into subsets containing ship positions with buffer of ~20 km around ship position.  
- Saves subsets.  
- Writes csv file with CARRA grid-cell model values closest to position of ship.
- Applies haversine-distance calculation to subsets to save visibility minimum within radius for each timestep into another csv file.  

### Data preparation of observation data  
#### Visibility data
Analysis_Obs_data.ipynb (Jupyter notebook)  
- Reads in observations (SYNOP reports) and measurement data (visiometer measurements) taken onboard RV Polarstern.
  - SYNOP observations are downloaded from:
    - 10.1594/PANGAEA.987506  
  - Visiometer measurements are downloaded from:  
    - 10.1594/PANGAEA.995326  
- Removes unphysical values from datasets.
- Filters for polar data.  
- Applies SYNOP code visibility binning to visiometer data.  
- Sets maximum visibility to 10 km in both datasets.  
- Downsamples visiometer data to 10 minute minimum values.  
- Matches SYNOP observations and visiometer via timestamp comparisons to only keep datapoints from timestamps
   included in both datasets.  
  - Save these as filtered datasets for latter comparison with model data.  
- Saves ship tracks containing timestamps and coordinates for model download.
#### Radiosonde soundings
Radiosondes-Copy1.ipynb (Jupyter notebook)  
- Reads in Radiosonde measurement data:  
  - Radiosonde sounding data are downloaded from:  
    - 10.1594/PANGAEA.974766  
    - 10.1594/PANGAEA.974768  
- Writes csv file where measurements are:  
  - limited to 12 km as maximum height  
  - only Arctic data are included  
  - only data at times where CARRA and SYNOP visibilities mismatched are included  
- Writes csv file with coordinates and timestamps of abovementiones filtered radiosonde data to use for CARRA download of
  relative humidity (RH) and temperature data.  
RH_analysis-Radiosondes_CARRA.ipynb (Jupyter notebook)  
- Reads radiosonde measurements and model data (RH, temperature).
  - model_pressure_levels_rh_t_matched.csv: RH and temperature values on multiple pressure levels in CARRA for grid-cell closest to RV Polarstern's position at the time of launch  
  - merged_model_mismatch_soundings1.csv: Sounding measurement data from radiosonde launches onboard RV Polarstern, filtered as described in the Radiosondes-Copy1.ipynb section.  
- Bins radiosonde data to pressure levels in CARRA.  
- Transforms RH in Radiosonde measurements to account for RH with respect to ice depending on the temperature.  
- Averages RH with respect to pressure layers.  
- Applies four approaches of matching RHs in CARRA and radiosonde data for anaylis, plots these.  

### Comparison of Visibility data from measurements and manual observations on RV Polarstern and CARRA model data 
Model_analysis.ipynb (Jupyter notebook)  
- Reads model and observational data from csv files:  
  - arctic_continuous.csv: visiometer measurements  
  - arctic_merged.csv: SYNOP observations  
  - matched_model_values.csv: CARRA visibility as model grid-cell value closest to the position of the ship  
  - area_model.csv: CARRA visibility as minimum visibility value of 5km radius  
  - ship_with_carrastats_radius10km.csv: CARRA visibility as minimum visibility value of 10km radius  
  - ship_with_carrastats_radius20km.csv: CARRA visibility as minimum visibility value of 20km radius  
  - binned_ship_with_carrastats_radius10km.csv: CARRA visibility as minimum visibility value of 10km radius, binned to SYNOP binning before calculation statistics (variance)  
  - 2matched_forecast_values.csv: CARRA forecast visibility as model grid-cell value closest to the position of the ship
- Applies SYNOP code visibility binning to model data.  
- Sets maximum visibility to 10 km in all.  
- Matches SYNOP observations, visiometer measurements and CARRA data via timestamp comparisons to only keep datapoints from timestamps included in all datasets.  
- Plots SYNOP data on map.  
- Plots overviews of occurrences of observation hours, months, 'Present Weather' codes and Present Weather with respect to observed visibilities.  
- Creates pivot tables and uses these to create colormesh plosts/heatmaps (partly row-normalized) to compare visibilities from different data sources (model, observations, measurements).  

## Data file overview
Datasets contained in this repository and mentioned above:  
- arctic_tracking.csv: Contains all coordinates of RV Polarstern from timestamps where there is data in visiometer measurement datasets and SYNOP observations (Used for download of CARRA reanalysis visibility data).
- midday_modified_tracking.csv: Same as arctic_tracking.csv but only where timestamp is 12:00 UTC (Used for download of CARRA forecast visibility data).  
- ship_radio.csv: Contains coordinates of RV Polarstern from timestamps where model and SYNOP observation visibilities mismatched and the temporal distance of there timestamps to a radiosonde launch is 90 minutes or smaller (Used for download of CARRA relative humidity data).
- arctic_continuous.csv: visiometer measurements  
- arctic_merged.csv: SYNOP observations  
- matched_model_values.csv: CARRA visibility as model grid-cell value closest to the position of the ship  
- area_model.csv: CARRA visibility as minimum visibility value of 5km radius  
- ship_with_carrastats_radius10km.csv: CARRA visibility as minimum visibility value of 10km radius  
- ship_with_carrastats_radius20km.csv: CARRA visibility as minimum visibility value of 20km radius  
- binned_ship_with_carrastats_radius10km.csv: CARRA visibility as minimum visibility value of 10km radius, binned to SYNOP binning before calculation statistics (variance)  
- 2matched_forecast_values.csv: CARRA forecast visibility as model grid-cell value closest to the position of the ship
- model_pressure_levels_rh_t_matched.csv: RH and temperature values on multiple pressure levels in CARRA for grid-cell closest to RV Polarstern's position at the time of launch  
>[!NOTE]
> The following csv is not included in the repository as it exceeds GitHubs upload size limit. However, it can be created using after downloading the radiosonde data from Pangaea (DOIs see above) and running Radiosondes-Copy1.ipynb  
- merged_model_mismatch_soundings1.csv: Sounding measurement data from radiosonde launches onboard RV Polarstern, filtered as described in the Radiosondes-Copy1.ipynb section.  
