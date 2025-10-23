
# Radwatch Air Monitor - Code Flow and XYLIB Usage Analysis

## Overview
This document provides a comprehensive analysis of the code execution flow for the Radwatch Air Monitor project and identifies where the xylib package is used.

---

## Visual Overview

![Code Execution Flow Chart](https://raw.githubusercontent.com/alihanks/radwatch-airmonitor/master/code_flow_chart.png)
**Figure 1:** Complete code execution flow. Highlights where xylib is used for spectrum parsing.

---

## Execution Flow

### 1. Entry Point: `cron_job.sh`
The main executable bash script that orchestrates the entire analysis pipeline.

**Key Actions:**
- Changes directory to `/home/dosenet/radwatch-airmonitor/image_scripts/analysis/`
- Executes two Python scripts in sequence:
  1. `raw_analysis.py` - Data collection and processing
  2. `h5_analysis.py` - Analysis and visualization
- Performs image conversion using ImageMagick
- Moves output files to a temporary directory

---

## 2. First Stage: `raw_analysis.py` (Data Collection & Processing)

### Purpose
Collects spectrum data from .CNF files, matches it with weather data, and creates an HDF5 database.

### Execution Steps

#### Step 1: Import Dependencies
```python
from image_scripts import weather_utils
from image_scripts import sample_collection
```

#### Step 2: Define Input Paths
- **Spectrum Directory**: `/home/dosenet/Dropbox/UCB Air Monitor/Data/Roof/current/temp_test_folder`
- **Weather CSV**: `/home/dosenet/Dropbox/UCB Air Monitor/Data/Weather/weatherhawk.csv`
- **ROI Data**: `/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roi.dat`

#### Step 3: Resort Weather Data
```python
weather_utils.resort_weather_timestamps(weat_csv, weat_csv_sorted)
```
Sorts the weather CSV file by timestamp to ensure chronological order.

#### Step 4: Create Sample Collection
```python
col = sample_collection.SampleCollection()
```
Initializes an empty collection object to store spectrum samples.

#### Step 5: Build Collection ⭐ **XYLIB USED HERE** ⭐
```python
col.build_collection(spec_dir, weat_csv_sorted)
```

**This is where XYLIB is used!** The `build_collection()` method:
1. Searches for all `.CNF` files in the spectrum directory
2. For each `.CNF` file:
   - **Calls `spectra_utils.parse_spectra()`** which uses **xylib.load_file()** to read the spectrum
   - Extracts timestamp, energy calibration, counts data
   - Matches the spectrum timestamp with weather data
   - Creates a `Sample` object with both spectrum and weather data
   - Adds the sample to the collection

**Processing details:**
- Processes files matching pattern: `spec_dir + '*/*.CNF'`
- Handles last 10,000 files in the directory
- Parses weather CSV with multiple parameters (temperature, pressure, solar, humidity, wind, rain)
- Matches weather data to spectrum timestamps using time windows

#### Step 6: Rebin Data
```python
col.rebin(datetime.timedelta(hours=1.0))
```
Combines multiple samples into 1-hour time bins to reduce data volume and noise.

#### Step 7: Write HDF5 Database
```python
col.write_hdf('rebin.h5')
```
Saves the processed collection to HDF5 format with datasets for:
- Timestamps
- Spectra (count data)
- Weather data
- Spectra metadata (live time, real time, calibration)

#### Step 8: Export Last Spectrum
```python
col.collection[-1].write_spe('./last_spectrum/rep.spe')
col.collection[-1].write_last_update_image("last_update.png")
```
Writes the most recent spectrum in .spe format and creates an update image.

---

## 3. Second Stage: `h5_analysis.py` (Analysis & Visualization)

### Purpose
Reads the HDF5 database, performs analysis on isotope peaks, and generates visualization plots.

### Execution Steps

#### Step 1: Import Dependencies
```python
import h5py
import matplotlib
from image_scripts import sample_collection
from image_scripts import weather_utils
from image_scripts import time_utils
```

#### Step 2: Load HDF5 Data
```python
file = h5py.File('./rebin.h5', 'r')
tmstmps = file['/2014/timestamps']
spectra = file['/2014/spectra']
weather = file['/2014/weather_data']
```
Reads the processed data from the HDF5 file created by `raw_analysis.py`.

#### Step 3: Load ROI Definitions
```python
col.add_roi('/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roi_simple.dat')
col_comp.add_roi('/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roi.dat')
```
Loads Region of Interest (ROI) definitions that specify:
- Energy ranges for specific isotopes
- Isotope names (e.g., Bi-214, Pb-212, K-40, Cs-137, Cs-134)
- Background regions for each peak

#### Step 4: Set Efficiency Calibration
```python
col.set_eff('/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roof.ecc')
```
Loads detector efficiency calibration to correct count rates for detector response.

#### Step 5: Generate Energy Axis
Uses calibration parameters to convert channel numbers to energy (keV):
```python
for x in range(0, len(spec)):
    ax.append((x+1)*cals[1, 3]+cals[1, 2])
```

#### Step 6: Calculate ROI Counts
Extracts counts from each ROI for all spectra:
```python
for el in col.rois:
    res[k, :] = el.get_counts(spec)
```

#### Step 7: Generate Plots

**A. Most Recent Spectrum**
- File: `most_recent_spectra.png`
- Shows gamma spectrum with isotope annotations
- Semi-log plot from 0-3000 keV

**B. Wind Roses**
- Files: `rose_One_Day.png`, `rose_One_Week.png`, `rose_One_Month.png`, `rose_One_Year.png`
- Shows wind direction and speed distribution

**C. Isotope Time Series**
- Files: `iso_One_Day.png`, `iso_One_Week.png`, `iso_One_Month.png`, `iso_One_Year.png`
- Three-panel plots showing:
  - Temperature and barometric pressure
  - Count rates for selected isotopes (Bi-214, K-40, Cs-134, Cs-137)
  - Rainfall and solar radiation

**D. Trimmed Plots**
- Files: `trimmed_One_Day.png`, etc.
- Focused view of just the count rate panel

**E. Cumulative Rainfall**
- File: `out.png`
- Shows total accumulated rainfall over time

#### Step 8: Write CSV Output
```python
with open('weather.csv', 'w') as out_file, 
     open('weather_bq.csv', 'w') as out_file_bq:
```
Exports time series data for:
- Bi-214 (natural radon progeny)
- K-40 (natural potassium)
- Cs-134 (artificial, nuclear accidents/weapons)
- Cs-137 (artificial, nuclear accidents/weapons)

Both raw counts and efficiency-corrected activity (Bq) are saved.

---

## 4. XYLIB Package Usage Details

### Location
**File**: `spectra_utils.py`  
**Function**: `parse_spectra(file_name, sample, format_hint="")`

### Code
```python
def parse_spectra(file_name, sample, format_hint: str = ""):
    path = Path(str(file_name))
    if not path.is_file():
        print(f"File does not exist: {path}")
        return sample

    try:
        ds = xylib.load_file(str(path), format_hint or "", "")
    except Exception as e:
        print(f"Failed to load dataset for {path}: {e}")
        return sample

    xs, ys, meta = _read_first_block_xy(ds)
    
    # Attach results to sample object
    setattr(sample, "x", xs)
    setattr(sample, "y", ys)
    setattr(sample, "meta", meta)
    
    return sample
```

### What XYLIB Does

1. **Format Detection**: `xylib.load_file()` can auto-detect spectrum file formats
2. **File Reading**: Reads Canberra .CNF files (and many other formats)
3. **Data Extraction**: Extracts:
   - X values (energy or channel numbers)
   - Y values (counts)
   - Metadata (acquisition time, calibration, detector info)

### When It's Called

XYLIB is invoked during `sample_collection.py → build_collection()` method:

```python
# Line 354 in sample_collection.py
sa = spectra_utils.parse_spectra(fil, sa)
```

This happens for every `.CNF` file found in the spectrum directory (potentially thousands of files).

### Supported Format
The code primarily uses Canberra CNF format, which is a proprietary binary format for gamma spectroscopy data. XYLIB has built-in support for this format.

---

## 5. Supporting Modules

### `sample_collection.py`
**Classes:**
- `ROI`: Represents a Region of Interest in a spectrum
  - `get_counts(spec)`: Calculates net counts in peak region minus background
- `Sample`: Represents a single spectrum acquisition with associated weather data
- `SampleCollection`: Manages a collection of samples
  - `add_roi()`: Loads ROI definitions
  - `set_eff()`: Loads efficiency calibration
  - `build_collection()`: Main data collection method (uses XYLIB)
  - `rebin()`: Time-bins samples
  - `write_hdf()`: Saves to HDF5 format

### `weather_utils.py`
**Functions:**
- `resort_weather_timestamps()`: Sorts weather CSV by timestamp
- `parse_weather_data()`: Reads and parses weather CSV
- `discard_data_before_time()`: Finds data index for a given time
- `draw_windrose()`: Creates wind rose plots
- `rebin()`: Rebins data into time windows

**Weather Parameters Extracted:**
- Temperature (°C)
- Barometric pressure (kPa)
- Relative humidity (%)
- Solar radiation (W/m²)
- Wind speed (m/s)
- Wind direction (degrees)
- Rainfall (mm)

### `time_utils.py`
**Purpose**: Defines time windows for analysis

**Time Windows:**
- One Day
- One Week
- One Month
- One Year

**Variables:**
- `beginning_date`: Start date for analysis (2015-08-19)
- `right_now`: Current datetime
- `time_wins`: List of datetime objects for each window
- `time_wins_str`: String labels for each window

---

## 6. Data Files

### Input Files

#### Spectrum Files
- **Format**: Canberra .CNF (binary)
- **Location**: `/home/dosenet/Dropbox/UCB Air Monitor/Data/Roof/current/temp_test_folder/*/*.CNF`
- **Content**: Gamma ray spectrum counts vs. channel number
- **Reader**: **XYLIB package**

#### Weather Data
- **Format**: CSV
- **Location**: `/home/dosenet/Dropbox/UCB Air Monitor/Data/Weather/weatherhawk.csv`
- **Content**: Time-stamped weather station measurements

#### ROI Definitions
- **Files**: `roi.dat`, `roi_simple.dat`
- **Location**: `/home/dosenet/radwatch-airmonitor/image_scripts/analysis/`
- **Content**: Energy ranges and isotope identifications

#### Efficiency Calibration
- **File**: `roof.ecc`
- **Location**: `/home/dosenet/radwatch-airmonitor/image_scripts/analysis/`
- **Content**: Detector efficiency vs. energy

### Intermediate Files
- **`weather_sorted.csv`**: Weather data sorted by timestamp
- **`rebin.h5`**: HDF5 database with processed spectra and weather data

### Output Files

#### Images
- `most_recent_spectra.png`: Latest gamma spectrum
- `iso_One_Day.png`, `iso_One_Week.png`, `iso_One_Month.png`, `iso_One_Year.png`: Time series plots
- `rose_One_Day.png`, `rose_One_Week.png`, `rose_One_Month.png`, `rose_One_Year.png`: Wind roses
- `trimmed_*.png`: Focused count rate plots
- `out.png`: Cumulative rainfall
- `last_update.png`: Status image

#### Data Files
- `weather.csv`: Count rates for key isotopes
- `weather_bq.csv`: Activity (Bq/m³) for key isotopes
- `rep.spe`: Most recent spectrum in .spe format

---

## 7. Summary: Where XYLIB is Used

**Single Point of Usage:**

```
cron_job.sh
  └── raw_analysis.py
      └── sample_collection.SampleCollection.build_collection()
          └── spectra_utils.parse_spectra()  ⭐ USES XYLIB HERE ⭐
              └── xylib.load_file(filename, format, options)
```

**Purpose**: Read binary Canberra .CNF gamma spectrum files and extract:
- Energy/channel data
- Count data  
- Metadata (timestamps, calibration parameters)

**Frequency**: Called once per spectrum file (potentially thousands of times per execution)

**Critical Role**: XYLIB is the only component that can read the proprietary Canberra CNF binary format. Without it, the entire pipeline cannot function.

---

## 8. Dependencies on ROI Files

Based on the code analysis:

### `roi.dat` and `roi_simple.dat`

**Usage in `h5_analysis.py`:**
```python
# Line 73-76
col.add_roi('/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roi_simple.dat')
col_comp.add_roi('/home/dosenet/radwatch-airmonitor/image_scripts/analysis/roi.dat')
```

**Relative Path**: 
- The scripts run from `/home/dosenet/radwatch-airmonitor/image_scripts/analysis/`
- The ROI files are in the same directory (absolute paths are used)
- If you're looking for them, check the analysis directory alongside the Python scripts

**Expected Format**: Text files containing:
- Isotope name
- Peak energy range (start channel, end channel)
- Background regions
- Origin information (natural/artificial)

**Isotopes Tracked:**
- Bi-214 (natural, radon progeny)
- Pb-212 (natural, thoron progeny)
- K-40 (natural, potassium)
- Cs-137 (artificial, Chernobyl/Fukushima)
- Cs-134 (artificial, Chernobyl/Fukushima)
- Tl-208 (natural, thoron progeny)

---

## Conclusion

The code implements a sophisticated gamma spectroscopy analysis pipeline that:
1. Reads thousands of spectrum files using **XYLIB**
2. Matches spectral data with weather conditions
3. Performs time-series analysis of natural and artificial isotopes
4. Generates comprehensive visualizations
5. Tracks environmental radioactivity over multiple time scales

The **xylib package** is essential and irreplaceable in this pipeline as it provides the only mechanism to read the proprietary Canberra CNF spectrum file format.
