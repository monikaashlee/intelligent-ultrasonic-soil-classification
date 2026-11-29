
# Intelligent Ultrasonic Soil Classification

**Ultrasonic Sensing | Signal Processing | Embedded Systems | Machine Learning**

## Overview

Soil texture and physical characteristics influence moisture retention, water movement and plant growth. This project investigates the use of ultrasonic waves to study soil characteristics through changes in the received signal after propagation through a soil sample.

The experimental system uses a 40 kHz ultrasonic transmitter (TCT40-16T) and receiver (TCT40-16R). The received waveform is observed and analysed using parameters such as frequency, peak amplitude, peak-to-peak voltage and RMS voltage.

The long-term objective is to combine ultrasonic measurements, signal processing and machine learning to investigate soil texture classification and the suitability of different soils for vegetation growth.

The current work focuses on Phase I: hardware development, preliminary experimental validation and ultrasonic signal analysis.

## Objectives

- Study the characteristics of ultrasonic wave propagation through soil.
- Develop an ultrasonic sensing arrangement using TCT40-16T and TCT40-16R transducers.
- Explore signal conditioning using the LM358 operational amplifier.
- Investigate ESP32-based signal acquisition.
- Measure and analyse received waveform characteristics.
- Obtain repeatable measurements from identified soil samples.
- Explore the use of extracted signal features for soil texture classification.
- Establish a foundation for future machine-learning-based analysis.

## Hardware Components

| Component | Function |
|---|---|
| TCT40-16T | 40 kHz ultrasonic transmitter |
| TCT40-16R | 40 kHz ultrasonic receiver |
| LM358 | Signal conditioning and amplification |
| ESP32 | Microcontroller and data acquisition interface |
| DS18B20 / temperature sensor | Environmental temperature measurement |
| Digital Storage Oscilloscope | Waveform observation and voltage measurement |
| Breadboard | Circuit assembly |

## System Architecture

The intended system workflow is:

```text
       Ultrasonic Transmitter
             TCT40-16T
                  |
                  v
             Soil Sample
                  |
                  v
        Ultrasonic Receiver
             TCT40-16R
                  |
                  v
       Signal Conditioning
              LM358
                  |
                  v
       Data Acquisition
              ESP32
                  |
                  v
        Signal Processing
                  |
                  v
        Feature Extraction
                  |
                  v
       Machine Learning
                  |
                  v
       Soil Classification
```

*The architecture represents the intended system workflow. The complete ESP32 acquisition and machine-learning pipeline remains part of further development.*

## Experimental Methodology

### 1. Ultrasonic Signal Generation

The TCT40-16T transmitter generates ultrasonic waves at a nominal operating frequency of approximately 40 kHz.

### 2. Signal Propagation

Two experimental configurations are considered:

- **Reference configuration:** Transmitter and receiver directly facing each other without soil.
- **Soil-propagation configuration:** A soil sample is introduced between the transmitter and receiver.

### 3. Signal Reception

The TCT40-16R receiver converts the received ultrasonic waves into electrical signals.

### 4. Signal Conditioning and Observation

The LM358-based circuit is included in the signal-conditioning design. A digital storage oscilloscope is used to observe the received waveform and measure its voltage characteristics.

### 5. Data Acquisition and Processing

The ESP32 is intended to support signal acquisition. The acquired measurements can subsequently be processed to extract useful time-domain and frequency-domain features.

### 6. Future Classification

The extracted features will be organised into a labelled dataset and used to investigate suitable machine-learning algorithms for soil texture classification.

## Experimental Setup

The preliminary experimental setup used for ultrasonic signal transmission and reception is shown below.

![Ultrasonic Experimental Setup](hardware/experimental_setup.png)

## Experimental Results

Preliminary measurements were recorded for the reference configuration and the soil-propagation configuration.

### Reference Configuration — Without Soil

| Trial | Frequency (kHz) | Vpp (V) | Vpeak (V) | Vrms (V) |
|---|---:|---:|---:|---:|
| 1 | 40.02 | 1.82 | 0.910 | 0.644 |
| 2 | 39.99 | 1.79 | 0.895 | 0.633 |
| 3 | 40.01 | 1.84 | 0.920 | 0.651 |
| 4 | 40.00 | 1.81 | 0.905 | 0.640 |
| 5 | 40.02 | 1.80 | 0.900 | 0.636 |
| **Mean** | **40.008** | **1.812** | **0.906** | **0.641** |

### Soil-Propagation Configuration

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
| Amplitude Ratio | 1.000 | 0.829 |
| Relative Attenuation | 0 dB | -1.63 dB |

### Key Observations

- The mean peak-to-peak voltage decreased from 1.812 V to 1.502 V.
- The received signal showed an approximate amplitude reduction of 17.1%.
- The amplitude ratio was approximately 0.829.
- The relative attenuation was approximately -1.63 dB.
- The measured frequency remained approximately constant around 40 kHz.

These observations indicate a measurable change in the received ultrasonic signal when soil was introduced into the propagation path.

### Result Visualisations

![Amplitude Comparison](amplitude_comparison.png)

*Comparison of received signal amplitude under reference and soil-propagation conditions.*

![Frequency Comparison](frequency_comparison.png)

*Comparison of measured ultrasonic frequency across experimental trials.*

## Initial Interference Observation

During preliminary electrical measurements, a low-frequency component close to the laboratory mains frequency was observed.

| Parameter | Observed Value |
|---|---:|
| Interference Frequency | 49.98 Hz |
| Observed Amplitude | 223.74 mV |

This observation highlights the importance of proper grounding, shielding, signal conditioning and frequency-domain filtering in subsequent experiments.

## Phase I Progress

The current phase establishes the experimental foundation for intelligent ultrasonic soil characterization.

Work documented in the Phase I report includes:

- Literature survey and identification of the research problem.
- Selection of ultrasonic sensing components.
- Hardware design and experimental setup.
- Reference measurements without soil.
- Preliminary measurements through a dry soil sample.
- Comparative waveform and attenuation analysis.
- Identification of measurement considerations for further experimentation.

## Limitations

- The preliminary measurements cover a reference condition and a dry-soil propagation condition.
- Measurements across multiple identified soil texture classes are still required.
- Moisture, compaction, sample preparation and transducer alignment may influence the received signal.
- A single soil condition is insufficient to establish a reliable relationship between ultrasonic response and soil texture.
- A validated machine-learning classification model has not yet been established.

## Future Work — Phase II

- Collect ultrasonic measurements from different soil types.
- Investigate the influence of moisture content and temperature.
- Standardise soil sample preparation and experimental conditions.
- Improve signal conditioning and noise filtering.
- Develop a labelled dataset containing ultrasonic measurements and reference soil properties.
- Perform signal preprocessing and feature extraction.
- Train and compare suitable machine-learning algorithms.
- Validate predictions against reference soil-testing methods.
- Explore the integration of sensing and prediction into a compact system.

## Software and Tools

**Hardware:** ESP32, TCT40-16T, TCT40-16R, LM358, temperature sensor.

**Programming and Analysis:** Python, NumPy, Pandas, Scikit-learn, XGBoost.

**Measurement:** Digital Storage Oscilloscope.

## Repository Structure

```text
intelligent-ultrasonic-soil-classification/
│
├── README.md
│
├── hardware/
│   └── experimental_setup.png
│
├── report/
│   └── Phase_I_Report.pdf
│
├── results/
│   ├── reference_measurements.csv
│   └── soil_measurements.csv
│
├── amplitude_comparison.png
└── frequency_comparison.png
```

## Project Report

The detailed Phase I report is available here:

[View Phase I Report](report/Phase_I_Report.pdf)

---

**Project Domain:** Electronics and Communication Engineering | Embedded Systems | Ultrasonic Sensing | Signal Processing | Machine Learning | Precision Agriculture
