# Guide - Tremor Detection on STM32 Nucleo-F401RE

This guide walks through building a tremor-detection project using an MPU-9255 IMU wired to an STM32 Nucleo-F401RE over SPI, with live readings viewable over serial.

---

## 1. Requirements

### Hardware
- STM32 Nucleo-F401RE (or any board built around the STM32F401RE MCU)
- MPU-9255 module with SPI pins exposed
- USB cable (connects to the onboard ST-Link)
- Breadboard and jumper wires
- No external power supply needed — the Nucleo's 3.3V rail is sufficient for the MPU-9255

### Software
- STM32CubeIDE (free download from ST's website)
- A serial terminal — either CubeIDE's built-in Serial Monitor, or an external tool like PuTTY or Tera Term

---

## 2. Create the Project in STM32CubeIDE

1. Open STM32CubeIDE.
2. Go to File → New → STM32 Project.
3. In the part-number search field, type `F401RE` and select **NUCLEO-F401RE** from the results.
4. Click Next, name the project (e.g. `TremorDetector`), then click **Finish**.

This opens the CubeMX peripheral configuration view.

---

## 3. Configure Peripherals

### SPI1 (for the MPU-9255)
1. In the left-hand tree, go to Connectivity → SPI1.
2. Set Mode to `Full-Duplex Master`.
3. Leave NSS disabled — chip select will be handled manually via GPIO.
4. Confirm the auto-assigned pins:
   - SCK → PA5
   - MISO → PA6
   - MOSI → PA7

### GPIO (chip select and optional interrupt)
1. Click on pin PA4 in the pinout diagram → set mode to `GPIO_Output` → rename the label to `MPU_CS`.
2. (Optional, for interrupt-driven reads): click PA0 → set mode to `GPIO_EXTI0` → label it `MPU_INT`.

### USART2 (for debug output over serial)
1. Go to Connectivity → USART2 → set Mode to `Asynchronous`.
2. Pins: TX → PA2, RX → PA3.
3. Baud rate: `115200` (default is fine).

### System Clock
1. Open the Clock Configuration tab.
2. The Nucleo default (SYSCLK ≈ 84 MHz) works fine — CubeIDE typically sets this automatically. Leave as-is unless you have a specific reason to change it.

### Generate the Project
1. Click Project → Generate Code (or the code-generation button in the toolbar).
2. If prompted, confirm the project type as "STM32CubeIDE".

CubeIDE will now scaffold the project and open it for editing.

---

## 4. Add the MPU-9255 Driver Files

1. Right-click Core/Inc → New → File → name it `mpu9255.h` → paste in the header code.
2. Right-click Core/Src → New → File → name it `mpu9255.c` → paste in the source code.

---

## 5. Update main.c

Open `Core/Src/main.c` and add the tremor-detection logic to the main loop — call `mpu9255_init()` before entering the sampling loop.

> Don't remove or modify the CubeMX-generated setup calls: `SystemClock_Config()`, `MX_GPIO_Init()`, `MX_SPI1_Init()`, and `MX_USART2_UART_Init()`. These need to stay intact for the peripherals to initialize correctly.

---

## 6. Build and Flash

1. Click the Build (hammer) icon. If you hit errors:
   - `M_PI` undefined → add `#define _USE_MATH_DEFINES` before including `math.h`, or just use `3.14159f` directly.
   - Missing `mpu9255.h` → right-click the project in Project Explorer and select Refresh.
2. Plug the Nucleo into your PC via USB.
3. Click Run (or Debug) — via the green Run button or Run → Run As → STM32 MCU Application.

CubeIDE will flash the firmware and start execution automatically.

---

## 7. View Output on the Serial Monitor

1. Open the **Serial Monitor** / **Terminal** panel at the bottom of CubeIDE.
2. Select the **ST-LINK VCOM** port (should appear automatically in the port list).
3. Set: **115200 baud, 8 data bits, No parity, 1 stop bit** (8N1).
4. Expected output looks like:

   === Tremor Detector Started ===
   RMS=0.0132g  --> NORMAL
   RMS=0.0471g  --> MILD

If nothing shows up:
- Double-check USART2 is mapped to PA2/PA3 and `MX_USART2_UART_Init()` was actually generated.
- Confirm ST-Link VCP drivers are installed (available from ST's site).
- Some Nucleo boards require VCP to be explicitly enabled — check your board's documentation.

---

## 8. Quick Functional Test

- Sensor resting on a flat surface → should read `NORMAL`.
- Light tap or shake → should read `MILD` or `MODERATE`.
- Normal handheld movement → may register false positives at this stage; this gets addressed with filtering/labeling later.

---

## 9. Collecting Labeled Data for Classification

To build a more accurate classifier, you'll need labeled training data.

**Workflow:**
1. Modify the firmware to stream raw accelerometer values with timestamps over UART in CSV format: `timestamp,ax,ay,az,label`.
2. Record separate sessions and manually label each as `NORMAL`, `TREMOR_MILD`, or `TREMOR_SEVERE`.
3. Save the logged data to your PC and use it to train a classifier (a Python-based workflow works well here).
4. Once trained, either export the model or simplify it into threshold rules / a lightweight decision tree suitable for running on the MCU.

---

## 10. Troubleshooting

| Issue | Likely Fix |
|---|---|
| SPI reads return garbage | Verify CS is wired to PA4 and pulled high before init. Lower the SPI clock prescaler (e.g. 16 or 32) in CubeMX while debugging. |
| Build error: `hspi1` or `huart2` undefined | Confirm CubeMX generated `spi.c` and `usart.c`, and that handle names weren't changed. |
| No serial output at all | Check that `_write()` (printf retarget) points to `huart2`. Confirm ST-Link VCP driver is installed. |
| Sensor won't respond / wake | Write `0x80` to `PWR_MGMT_1` to reset, wait briefly, then write `0x00` to wake it. |
