======================================================================
 MERIDIAN  -  Maritime Intelligence & Geospatial Analytics Platform
 AIS Vessel Destination & ETA Prediction (Streamlit Frontend)
======================================================================

1. PROJECT OVERVIEW
-------------------
Meridian is a Streamlit web application built on top of a Machine Learning
project that predicts, from a single AIS position report:

  * the destination cluster of a vessel   (classification, 8 classes)
  * the estimated time of arrival, in hours (regression, capped at 72 h)

The application runs entirely offline on historical AIS records. It does
NOT use a live AIS feed or any external API. Every prediction is produced
by running the saved scikit-learn pipelines (.joblib files) - nothing is
hard-coded, random, or rule-based.

Final models (selected on validation data, evaluated on the held-out,
vessel-grouped test split):

  Destination classifier : XGBoost (XGB-2)
      Accuracy 0.9984 | Macro Precision 0.9985 | Macro Recall 0.9983
      Macro F1 0.9984 | Weighted F1 0.9984

  ETA regressor          : Random Forest (RF-3)
      MAE 0.9386 h | RMSE 3.1202 h | R2 0.9784


2. APPLICATION PAGES
--------------------
  1. Overview                - dataset summary, large map, target charts
  2. Vessel Explorer         - filter/select a record, edit inputs, or build
                               a hypothetical vessel
  3. Destination Intelligence- predict the destination cluster + probabilities
  4. ETA Prediction          - predict ETA in hours and days/hours/minutes
  5. Scenario Lab            - save, compare, sweep and export what-if scenarios
  6. Geospatial Analytics    - position map, density, cluster geography, lat/lon
  7. Model Insights          - saved test metrics, pipelines, integrity checks
  8. Data Explorer           - column selection, filters, missing values,
                               statistics and distributions


3. REQUIREMENTS
---------------
  * Python 3.10 or newer
  * About 2 GB of free RAM (the ETA model alone needs ~1.2 GB when loaded)
  * Packages listed in requirements.txt
  * IMPORTANT: scikit-learn is pinned to the version used when the models
    were saved. If you re-save the models from a different environment,
    change the scikit-learn line in requirements.txt to that version.
    (Check with:  python -c "import sklearn; print(sklearn.__version__)")


4. FOLDER STRUCTURE
-------------------
  meridian/
  |-- app.py                       Entry point (layout, navigation, header)
  |-- requirements.txt
  |-- README.txt
  |-- .streamlit/config.toml       Dark theme settings
  |-- assets/logo.svg
  |-- data/
  |     `-- train.csv              <- place the training split here
  |-- models/
  |     |-- best_destination_classifier.joblib   <- place here
  |     `-- best_eta_regressor.joblib            <- place here
  |-- src/                         Backend logic
  |     |-- config.py              Paths, feature schema, saved test metrics
  |     |-- data.py                Dataset loading and summaries
  |     |-- features.py            Input validation + feature engineering
  |     |-- models.py              Model loading and inference
  |     |-- labels.py, state.py, components.py, panels.py, maps.py, ui.py
  |-- views/                       One file per page
  `-- tests/                       Automated checks


5. INSTALLATION (VS Code terminal, inside the meridian folder)
--------------------------------------------------------------
Windows (PowerShell):
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install -r requirements.txt

If PowerShell blocks the activation script, run once:
    Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

macOS / Linux:
    python3 -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

Then copy the three project files into place:
    train.csv                              -> data/
    best_destination_classifier.joblib     -> models/
    best_eta_regressor.joblib              -> models/


6. RUNNING THE APPLICATION
--------------------------
    streamlit run app.py

The browser opens at http://localhost:8501. The first visit to the ETA
page loads the large regressor and takes about 20-30 seconds; after that
it is cached and instant.


7. HOW TO TEST THE PREDICTIONS
------------------------------
  1. Open "Vessel Explorer", pick any row from the table.
  2. Click "Open in Destination Intelligence", then "Predict destination".
     You will see the predicted cluster, the eight class probabilities and
     the exact 18-feature row sent to the model.
  3. Open "ETA Prediction" and click "Predict ETA".
  4. Open "Scenario Lab", save two scenarios with different speeds and
     compare them in the Comparison and Sensitivity sweep tabs.

Automated checks (optional):
    python tests/test_core.py      schema, feature round-trip, inference,
                                   missing values, input validation
    python tests/test_pages.py     every page renders; Predict / Save /
                                   Remove flows execute


8. UPDATING THE MODELS OR METRICS
---------------------------------
If you retrain and save new models (notebook section "Save Best Models"):
  a) Replace the two .joblib files inside the models/ folder, keeping the
     same file names.
  b) The new models must use the same 18 input features in the same order
     (LAT, LON, SOG, cog_sin, cog_cos, heading_sin, heading_cos, Length,
     Width, Draft, hour, minute, second, day_of_week, VesselType, Status,
     Cargo, TransceiverClass). The app checks this at load time.
  c) Update the numbers in src/config.py (CLASSIFIER_METRICS and
     REGRESSOR_METRICS). The Model Insights page reads them from there.
  d) Restart the app. In the browser press Ctrl+Shift+R to refresh.

The ETA page's "Forest agreement" chart assumes the ETA model is a Random
Forest. If you deploy a different ETA algorithm, remove that tab.


9. DATA AND MODEL NOTES
-----------------------
  * Model inputs (18): LAT, LON, SOG, cog_sin, cog_cos, heading_sin,
    heading_cos, Length, Width, Draft, hour, minute, second, day_of_week,
    VesselType, Status, Cargo, TransceiverClass.
  * Excluded to prevent leakage: MMSI, dest_cluster, ETA_hours, ETA_min,
    dest_lat, dest_lon, dist_km.
  * Missing heading, course and vessel dimensions are left blank and are
    imputed inside the saved pipelines, exactly as during training.
  * ETA predictions are clipped to 0-72 hours, as in the notebook. A value
    of 72 means "72 hours or more", not an exact arrival time.
  * Cluster markers on maps are the average position of historical
    records in each cluster. The dataset contains no destination names
    or port coordinates, so none are shown.
  * All map points are historical records, not live vessel positions.
  * MMSI is shown only as a "Vessel ID" field; it is never a model input
    and is not verified against any real vessel.


10. TROUBLESHOOTING
-------------------
  Blank map area
      You are offline. Switch off "Basemap tiles" - points still plot on a
      dark canvas.
  "Model file not found" / "Dataset not found"
      Check the file names and folders in section 4.
  Version warning on the Model Insights page
      Install the scikit-learn version the models were saved with.
  Application is slow or runs out of memory
      Close other programs; the ETA model needs about 1.2 GB.
  ModuleNotFoundError
      Activate the virtual environment, then run pip install -r
      requirements.txt again.
  Port already in use
      streamlit run app.py --server.port 8502


11. DATA SOURCE
---------------
AIS vessel tracking data with derived destination clusters and ETA:
https://www.kaggle.com/code/lindda/ais-ship-tracking-vessel-dynamics-eta-data

======================================================================
