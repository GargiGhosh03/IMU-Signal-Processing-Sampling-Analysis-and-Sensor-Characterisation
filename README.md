# IMU Characterisation: Static and Dynamic Sensor Analysis

## Overview

This project focuses on the characterisation and signal processing of Inertial Measurement Unit (IMU) sensor data under both static and dynamic conditions.

An IMU is a sensor system that measures linear acceleration and angular velocity using an accelerometer and a gyroscope, respectively.

The objective of this project is to analyse raw IMU measurements, understand sensor behaviour, quantify sensor characteristics, and investigate the effects of filtering and resampling on the acquired signals.

The project is divided into two main parts:

- **Part A – Dynamic IMU Characterisation:** Analysis of IMU measurements collected during motion.
- **Part B – Static IMU Characterisation:** Analysis of stationary IMU measurements to evaluate sensor bias, noise, and stability.

## Project Objectives

- Analyse raw accelerometer and gyroscope measurements.
- Understand the behaviour of IMU sensors under static and dynamic conditions.
- Estimate the sampling frequency using timestamp information.
- Detect irregular sampling intervals and missing samples.
- Calculate acceleration and gyroscope magnitudes.
- Estimate sensor bias and noise characteristics.
- Apply digital low-pass filtering to reduce high-frequency noise.
- Resample signals to standard frequencies of 120 Hz and 60 Hz.
- Compare raw and filtered signals.
- Evaluate differences between two independent datasets.

## Dataset Description

The project uses four CSV datasets.

| Dataset | Type | Description |
|---|---|---|
| `Data_1.csv` | Dynamic | Dynamic IMU measurements – Dataset 1 |
| `Data_2.csv` | Dynamic | Dynamic IMU measurements – Dataset 2 |
| `Static_Data_1.csv` | Static | Stationary IMU measurements – Dataset 1 |
| `Static_Data_2.csv` | Static | Stationary IMU measurements – Dataset 2 |

### Dataset Structure

The datasets contain the following sensor measurements:

| Column | Description | Unit |
|---|---|---|
| `timestamp_ms` | Measurement timestamp | Milliseconds |
| `acc_x` | Acceleration along X-axis | m/s² |
| `acc_y` | Acceleration along Y-axis | m/s² |
| `acc_z` | Acceleration along Z-axis | m/s² |
| `gyro_x` | Angular velocity around X-axis | rad/s |
| `gyro_y` | Angular velocity around Y-axis | rad/s |
| `gyro_z` | Angular velocity around Z-axis | rad/s |

## Methodology

### Part A: Dynamic IMU Characterisation

Dynamic characterisation investigates how the accelerometer and gyroscope respond to movement.

The following processing steps are performed:

1. **Data Loading:** Import both dynamic datasets and inspect their structure, dimensions, and sensor channels.

2. **Timestamp Analysis:** Examine timestamp differences to determine the nominal sampling interval and estimate the sampling frequency.

3. **Data Quality Assessment:** Identify irregular timestamp intervals and investigate potential missing samples.

4. **Signal Visualisation:** Plot accelerometer and gyroscope measurements against time to understand their behaviour during motion.

5. **Signal Filtering:** Apply a fourth-order Butterworth low-pass filter with a 10 Hz cutoff frequency to reduce high-frequency noise.

6. **Signal Resampling:** Resample the filtered signals to 120 Hz and 60 Hz using polyphase resampling.

7. **Comparative Analysis:** Compare the original and processed signals to investigate the effects of filtering and resampling.

### Part B: Static IMU Characterisation

Static characterisation evaluates sensor behaviour when the IMU is stationary.

The following processing steps are performed:

1. **Data Loading:** Load both static datasets and inspect the sensor measurements.

2. **Timestamp Analysis:** Calculate timestamp differences and estimate the actual sampling frequency.

3. **Data Quality Assessment:** Examine sampling irregularities and identify potential missing samples.

4. **Magnitude Calculation:** Calculate the magnitude of acceleration and angular velocity.

5. **Bias Estimation:** Calculate the mean sensor readings along each axis to evaluate sensor bias.

6. **Noise Analysis:** Calculate standard deviation and investigate measurement fluctuations.

7. **Signal Filtering:** Apply a fourth-order Butterworth low-pass filter with a 20 Hz cutoff frequency using zero-phase filtering (`filtfilt()`).

8. **Signal Resampling:** Resample the signals to 120 Hz and 60 Hz using `resample_poly()`.

9. **Comparative Analysis:** Compare the two static datasets using sensor statistics, plots, and bias measurements.

###  Resampling

The signals are resampled to:

- 120 Hz
- 60 Hz

Polyphase resampling is performed using `scipy.signal.resample_poly()`.

This method incorporates appropriate anti-alias filtering during resampling.

## Sampling Frequency Analysis

The timestamp-based sampling frequency estimates obtained during the analysis are:

| Dataset | Estimated Sampling Frequency |
|---|---:|
| Static Dataset 1 | 201.84 Hz |
| Static Dataset 2 | 199.61 Hz |
| Dynamic Dataset 1 | 99.81 Hz |
| Dynamic Dataset 2 | 100.92 Hz |

The nominal sampling frequencies are approximately 200 Hz for static measurements and 100 Hz for dynamic measurements.

## Static Dataset Results

The following acceleration and gyroscope magnitude averages were obtained:

| Measurement | Static Dataset 1 | Static Dataset 2 |
|---|---:|---:|
| Mean Acceleration Magnitude (m/s²) | 9.693 | 9.886 |
| Mean Gyroscope Magnitude (rad/s) | 4.412 | 3.522 |

The acceleration magnitude is close to gravitational acceleration, as expected under stationary conditions.

The gyroscope magnitude reflects the combined contribution of the three measured axes, including sensor bias.

## Signal Processing and Visualisation

The project includes visual comparisons to understand the effects of each processing stage.

The analysis covers:

- Raw accelerometer signals.
- Raw gyroscope signals.
- Acceleration and angular velocity magnitudes.
- Static sensor bias comparisons.
- Sensor noise and standard deviation comparisons.
- Raw versus filtered signal comparisons.
- Dynamic signal behaviour.
- Resampled signals at 120 Hz and 60 Hz.
- Sampling interval and data quality analysis.

These visualisations help assess sensor stability, measurement variability, and the effects of signal processing.

## Technologies and Libraries

The project uses Python and scientific computing libraries.

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Numerical computations |
| Pandas | Dataset loading and manipulation |
| Matplotlib | Data visualisation |
| SciPy | Digital filtering and signal processing |
| Jupyter Notebook | Interactive analysis |

## Project Workflow

```text
          IMU CSV Datasets
                  |
                  v
             Data Loading
                  |
                  v
          Timestamp Analysis
                  |
                  v
          Data Quality Checks
                  |
                  v
          Signal Visualisation
                  |
                  v
       Static / Dynamic Analysis
                  |
                  v
        Magnitude & Bias Analysis
                  |
                  v
           Noise Analysis
                  |
                  v
          Butterworth Filtering
                  |
                  v
             Resampling
             /        \
            v          v
         120 Hz      60 Hz
            \          /
             v        v
          Comparative Analysis
                  |
                  v
           Results & Report
```

## Expected Deliverables

The project deliverables include:

- Processed static and dynamic IMU datasets.
- Sampling frequency and timestamp analysis.
- Sensor bias and noise characterisation.
- Accelerometer and gyroscope magnitude calculations.
- Raw versus filtered signal comparisons.
- Resampled datasets at 120 Hz and 60 Hz.
- Comparative plots and statistical tables.
- Final technical report.
- Python and MATLAB implementation files, as required by the project specification.

## Installation and Usage

Clone the repository:

```bash
git clone <repository-url>
cd IMU-Characterisation
```

Install the required dependencies:

```bash
pip install numpy pandas matplotlib scipy jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Load the CSV datasets and execute the analysis notebooks or Python scripts in the appropriate order.

## Conclusion

This project provides a systematic approach to IMU sensor characterisation through static and dynamic signal analysis.

By examining sampling frequency, sensor bias, noise, signal magnitude, filtering, and resampling, the analysis provides insight into the behaviour and reliability of inertial measurement data.

The comparison of two independent datasets further helps evaluate differences in sensor measurements and performance.

---

**Project:** IMU Characterisation – Static and Dynamic Signal Processing  
**Language:** Python  
**Domain:** Signal Processing | Sensor Characterisation | Inertial Measurement Units (IMU)
