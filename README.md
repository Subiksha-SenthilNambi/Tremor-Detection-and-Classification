# Tremor Detection and Classification using STM32 and MPU-9255

## Overview

This project implements a tremor detection and classification system using an MPU-9255 IMU connected to an STM32 Nucleo-F401RE development board.

The MPU-9255 provides motion data to the STM32 through an SPI interface. The system performs initial tremor detection on the embedded platform and also supports collection of labeled accelerometer data for machine-learning-based classification.

The machine-learning workflow processes raw accelerometer data, divides it into fixed-length windows, extracts features, trains a lightweight classification model, converts the trained model to TensorFlow Lite, and deploys it to the STM32 using X-CUBE-AI.

The project combines embedded sensor interfacing, signal processing, machine learning, model conversion, and embedded AI deployment.

---

## System Architecture

```text
                    MPU-9255 IMU
                         |
                         | SPI
                         v
              +---------------------------+
              |     STM32 Nucleo          |
              |        F401RE             |
              |                           |
              |   MPU-9255 Driver         |
              |   Tremor Detection        |
              +-------------+-------------+
                             |
                             | UART
                             | 115200 baud
                             v
                        +---------+
                        |   PC    |
                        +----+----+
                             |
                             v
                Raw Accelerometer Data
                             |
                             v
                      Data Windowing
                             |
                             v
                    Feature Extraction
                             |
                             v
                      Model Training
                             |
                             v
                     Model Conversion
                             |
                             v
                    Quantized TFLite
                             |
                             v
                        X-CUBE-AI
                             |
                             v
                Embedded AI Inference
                             |
                             v
                Tremor Classification
```

---

## Hardware

- STM32 Nucleo-F401RE
- MPU-9255 IMU module
- USB cable
- Breadboard
- Jumper wires

---

## Software

- STM32CubeIDE
- Python 3.10+
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- TensorFlow
- PySerial
- X-CUBE-AI
- Serial terminal (Tera Term, PuTTY, or the STM32CubeIDE Serial Monitor)

---

## Sensor Interface

The MPU-9255 is connected to the STM32 Nucleo-F401RE using SPI.

| MPU-9255 | STM32 Nucleo-F401RE | Function            |
|----------|----------------------|---------------------|
| VCC      | 3V3                  | Power               |
| GND      | GND                  | Ground              |
| SCLK     | PA5                  | SPI1 Clock          |
| MOSI     | PA7                  | SPI1 MOSI           |
| MISO     | PA6                  | SPI1 MISO           |
| CS       | PA4                  | Chip Select         |
| INT      | PA0                  | Optional interrupt  |
| FSYNC    | —                     | Not connected       |

Chip select is controlled manually via GPIO. The INT connection is optional and only required for interrupt-driven data-ready operation.

---

## STM32 Configuration

### SPI1

- Mode: Full-Duplex Master
- NSS: Disabled
- Chip Select: Manually controlled through GPIO

```text
SCK  → PA5
MISO → PA6
MOSI → PA7
CS   → PA4
```

### USART2

Used for serial communication with the PC.

```text
TX        → PA2
RX        → PA3
Baud Rate → 115200
Format    → 8N1
```

The project uses the ST-LINK Virtual COM Port for serial output.

---

## Tremor Detection

The embedded application initializes the MPU-9255 and continuously reads accelerometer measurements.

The system provides tremor-related output over the serial interface. A basic functional test categorizes sensor activity into the following levels:

```text
NORMAL
MILD
MODERATE
SEVERE
```

A stationary sensor is expected to produce `NORMAL`, while light tapping or shaking may produce `MILD` or `MODERATE`.

**Example serial output:**

```text
=== Tremor Detector Started ===
RMS=0.0132g  --> NORMAL
RMS=0.0471g  --> MILD
```

---

## Machine Learning Pipeline

The project includes a complete workflow for developing a machine-learning-based tremor classifier.

```text
Raw Accelerometer Data
          |
          v
     Data Logging
          |
          v
    Data Windowing
          |
          v
   Feature Extraction
          |
          v
     Model Training
          |
          v
      Keras Model
          |
          v
   Quantized TFLite
          |
          v
      X-CUBE-AI
          |
          v
   C Code Generation
          |
          v
 STM32 Embedded Inference
          |
          v
  Tremor Classification
```

The ML workflow streams raw accelerometer data from the STM32, converts it into labeled training windows, trains a lightweight classifier, and deploys the resulting model back to the Nucleo using X-CUBE-AI.

---

## Data Acquisition

Raw accelerometer measurements are streamed from the STM32 through USART2.

**Serial data format:**

```text
ax,ay,az
```

**Sample rate:** approximately 200 Hz

```c
HAL_Delay(5);
```

**Serial connection settings:**

```text
115200 baud
8 data bits
No parity
1 stop bit
No flow control
```

---

## Labeled Dataset

Accelerometer data is collected for the following tremor classes:

```text
NORMAL
MILD
MODERATE
SEVERE
```

Each recording session is saved as a CSV file containing accelerometer measurements associated with the corresponding class.

**Example filename:**

```text
normal_01.csv
```

---

## Data Processing

### 1. Windowing

Raw accelerometer data is divided into fixed-length windows.

```text
Window duration: 1 second
Samples per window: 200
Sampling rate: ~200 Hz
```

**Output:**

```text
windows.npz
```

### 2. Feature Extraction

Two approaches are supported:

**Feature-Based Model**
A set of summary features is extracted from each one-second window. This produces a smaller input representation and is easier to deploy on the microcontroller. *(Recommended starting point.)*

**Raw-Signal 1D CNN**
Uses the raw signal directly as input to a 1D convolutional neural network. Often more accurate, but heavier to deploy.

### 3. Model Training

The processed features and labels are used to train a lightweight Keras model.

**Output:**

```text
keras_model.h5
```

**Script:**

```text
py/train_model.py
```

### 4. TensorFlow Lite Conversion

The trained model is converted into a quantized TensorFlow Lite model using INT8 quantization.

**Script:**

```text
py/convert_tflite.py
```

**Output:**

```text
tremor_model_int8.tflite
```

---

## Embedded AI Deployment

The trained model is deployed to the STM32 using **X-CUBE-AI**.

**Target:**

```text
STM32F401RE
```

The model is imported into STM32CubeIDE through the X-CUBE-AI / AI Core configuration.

**Deployment settings:**

```text
Target: STM32F401RE
Optimization: Memory
Input type: int8
```

X-CUBE-AI generates the C source files, headers, model weights, and wrapper functions required for embedded inference.

---

## On-Device Inference

After code generation, the AI model is integrated into the STM32 firmware. The inference application initializes the neural network along with its input/output buffers.

Preprocessing performed on the STM32 must match the preprocessing used during training:

```text
normalized = (x - mean) / std
```

The mean and standard deviation values from training are embedded into the firmware to ensure consistent preprocessing during inference.

---

## Running the Embedded Application

### Step 1 — Create the STM32 Project

Open STM32CubeIDE and create a project for:

```text
NUCLEO-F401RE
```

Configure:

```text
SPI1
USART2
GPIO
```

(See the SPI and USART configuration above.)

### Step 2 — Add the MPU-9255 Driver

Add the following files to the project:

```text
mpu9255.c
mpu9255.h
```

Initialize the MPU-9255 before starting the sampling loop.

### Step 3 — Build and Flash

Build the project in STM32CubeIDE, connect the Nucleo via USB, and flash the firmware using the STM32 MCU application configuration.

### Step 4 — Monitor Serial Output

Open the Serial Monitor and configure:

```text
Baud Rate: 115200
Data Bits: 8
Parity:    None
Stop Bits: 1
```

The ST-LINK Virtual COM Port is used for serial communication.

---

## Running the Machine Learning Pipeline

Install Python 3.10+ and create a virtual environment:

```bash
python -m venv venv
```

Activate the environment and install required packages:

```bash
pip install --upgrade pip
pip install numpy pandas scipy matplotlib scikit-learn tensorflow pyserial
```

**Generate windows:**

```bash
python py/make_windows.py
```

**Extract features:**

```bash
python py/make_features.py
```

**Train the model:**

```bash
python py/train_model.py
```

**Convert the model:**

```bash
python py/convert_tflite.py
```

The resulting TensorFlow Lite model can then be imported into STM32CubeIDE through X-CUBE-AI.

---

## Key Technologies

- STM32 Nucleo-F401RE
- MPU-9255 IMU
- SPI
- UART
- STM32CubeIDE
- Python
- TensorFlow
- TensorFlow Lite
- X-CUBE-AI
- Machine Learning
- Embedded AI
- Sensor Data Processing
- Tremor Classification

---

## Key Concepts Demonstrated

```text
Embedded Systems
      +
IMU Sensor Interfacing
      +
SPI Communication
      +
UART Data Acquisition
      +
Signal/Data Processing
      +
Machine Learning
      +
TensorFlow Lite
      +
X-CUBE-AI
      +
Embedded AI Inference
```

---

## Contributors

This project was collaboratively developed by:

- **Subiksha**
- **Harshini S**
- **H Akshaya**
- **Varsha V**