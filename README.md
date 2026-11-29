
# Intelligent Ultrasonic Soil Classification

**An Ultrasonic Sensing and Signal Analysis Approach for Soil Characterization**

## Overview

This project explores an ultrasonic sensing-based approach for soil characterization, with the objective of investigating how ultrasonic signal behaviour changes when propagating through soil.

The system uses a 40 kHz ultrasonic transmitter and receiver to study signal propagation. The received signal is observed and analysed using parameters such as frequency, peak amplitude, peak-to-peak voltage and RMS voltage.

The long-term objective is to combine ultrasonic measurements, signal processing and machine learning to support soil texture classification and soil property estimation.

## Objectives

- Develop an ultrasonic sensing arrangement for soil characterization.
- Study ultrasonic signal propagation through air and soil.
- Analyse changes in received signal amplitude and attenuation.
- Acquire and process ultrasonic measurements.
- Investigate signal features that may help distinguish soil conditions.
- Establish a foundation for future machine-learning-based soil classification.

## System Architecture

The intended measurement and processing workflow is:

```text
Ultrasonic Transmitter (40 kHz)
              |
              v
          Soil Sample
              |
              v
      Ultrasonic Receiver
              |
              v
     LM358 Signal Conditioning
              |
              v
          ESP32 ADC
              |
              v
      Data Acquisition
              |
              v
       Signal Processing
              |
              v
       Feature Extraction
              |
              v
      AI / ML Classification
```

The DS18B20 temperature sensor provides additional environmental measurements during experimentation.

## Hardware Components

| Component | Purpose |
|---|---|
| TCT40-16T | Ultrasonic transmitter |
| TCT40-16R | Ultrasonic receiver |
| LM358 | Signal conditioning and amplification |
| ESP32 | Microcontroller and data acquisition |
| DS18B20 | Temperature measurement |
| Digital Storage Oscilloscope | Waveform observation and measurement |

## Methodology

### 1. Ultrasonic Signal Generation

A 40 kHz ultrasonic transmitter generates acoustic waves that propagate through the measurement medium.

### 2. Signal Reception

The ultrasonic receiver converts the received acoustic waves into an electrical signal.

### 3. Signal Conditioning

The LM358 operational amplifier is included in the signal-conditioning stage to amplify the received signal before further processing.

### 4. Data Acquisition

The ESP32 is intended to acquire the conditioned analog signal through its ADC for subsequent digital processing.

### 5. Signal Analysis

The received waveform is analysed using:

- Frequency
- Peak voltage
- Peak-to-peak voltage
- RMS voltage
- Amplitude ratio
- Relative attenuation

### 6. Machine Learning

Extracted ultrasonic features are intended to form a labelled dataset for future soil classification using suitable machine-learning algorithms.

## Experimental Results

Initial experiments were conducted under two configurations:

1. Reference configuration: transmitter and receiver directly facing each other without soil.
2. Soil propagation configuration: a soil sample placed between the transmitter and receiver.

### Reference Measurements

| Trial | Frequency (kHz) | Vpp (V) | Vpeak (V) | Vrms (V) |
|---|---:|---:|---:|---:|
| 1 | 40.02 | 1.82 | 0.910 | 0.644 |
| 2 | 39.99 | 1.79 | 0.895 | 0.633 |
| 3 | 40.01 | 1.84 | 0.920 | 0.651 |
| 4 | 40.00 | 1.81 | 0.905 | 0.640 |
| 5 | 40.02 | 1.80 | 0.900 | 0.636 |
| **Mean** | **40.008** | **1.812** | **0.906** | **0.641** |

### Measurements Through Soil

| Trial | Soil Condition | Frequency (kHz) | Vpp (V) | Vpeak (V) | Vrms (V) |
|---|---|---:|---:|---:|---:|
| 1 | Dry soil | 40.01 | 1.51 | 0.755 | 0.534 |
| 2 | Dry soil | 40.00 | 1.48 | 0.740 | 0.523 |
| 3 | Dry soil | 40.02 | 1.53 | 0.765 | 0.541 |
| 4 | Dry soil | 40.01 | 1.49 | 0.745 | 0.527 |
| 5 | Dry soil | 40.00 | 1.50 | 0.750 | 0.530 |
| **Mean** | — | **40.008** | **1.502** | **0.751** | **0.531** |

### Comparative Analysis

| Parameter | Without Soil | Through Soil |
|---|---:|---:|
| Mean Frequency | 40.008 kHz | 40.008 kHz |
| Mean Vpp | 1.812 V | 1.502 V |
| Mean Vpeak | 0.906 V | 0.751 V |
| Mean Vrms | 0.641 V | 0.531 V |

**Key Observations**

- The received peak-to-peak voltage decreased from 1.812 V to 1.502 V.
- The measured amplitude reduction was approximately 17.1%.
- The amplitude ratio was approximately 0.829.
- The relative attenuation was approximately 1.63 dB.
- The measured frequency remained approximately constant around 40 kHz.

These preliminary observations indicate a measurable reduction in received ultrasonic signal amplitude when the signal propagates through the tested soil sample.

## Preliminary Interference Observation

An unwanted low-frequency component of approximately 49.98 Hz was observed during preliminary electrical measurements.

This highlighted the importance of grounding, shielding, signal conditioning and frequency-domain filtering in subsequent experiments.

## Current Project Status

**Phase I – Preliminary Experimental Investigation**

Completed work documented in the project report includes:

- Literature review and system design.
- Selection of ultrasonic sensing components.
- Experimental setup for ultrasonic transmission and reception.
- Reference measurements without soil.
- Preliminary measurements with soil propagation.
- Comparative signal analysis and attenuation calculations.

The results represent preliminary measurements using the tested configurations. They do not yet establish a validated relationship between ultrasonic response and multiple soil classes.

## Future Work – Phase II

- Collect measurements from different soil types.
- Investigate the influence of moisture and temperature.
- Improve signal conditioning and noise filtering.
- Develop a labelled dataset of ultrasonic features.
- Perform signal preprocessing and feature extraction.
- Train and compare suitable machine-learning models.
- Validate predictions against reference soil measurements.
- Explore integration into a compact soil characterization system.

## Tools and Technologies

**Hardware:** ESP32, TCT40-16T, TCT40-16R, LM358, DS18B20

**Software and Analysis:** Python, NumPy, Pandas, Matplotlib, Scikit-learn

**Measurement:** Digital Storage Oscilloscope

## Project Report

The detailed Phase I report, including the literature review, system design, experimental methodology and results, is available in the `report/` directory.

---

**Project Domain:** Embedded Systems | Ultrasonic Sensing | Signal Processing | Machine Learning | Precision Agriculture
