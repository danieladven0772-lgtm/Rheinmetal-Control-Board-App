# Rheinmetall Control Board — User Guide

**Rheinmetall Control App** is the official Android companion app for the **Rheinmetall Control Board (RHV1 / RMXBP)**. Over a wireless Bluetooth connection, it lets you monitor real-time board temperature and input voltage, switch and customize USB PD output voltage levels, fine-tune PWM fan frequency and duty cycle, and control advanced 5V 3-pin addressable RGB lighting directly from your smartphone.

<p align="center">
  <img src="assets/05-dashboard-overview.jpg" alt="Rheinmetall Control App Main Dashboard" width="300" />
</p>

## Key Features

* **Live Telemetry Monitoring:** View real-time **Board temperature (°C)** and **Input Voltage (V)** directly on the dashboard.
* **4-Stage USB PD Output Control & Switch Mapping:** Switch between **Quiet (5V)**, **Balanced (9V)**, **Fast (12V)**, and **Boost (15V)**, or remap each level to cap maximum voltage for safer hardware compatibility.
* **Precision PWM Fan Tuning:** Adjust both **Actual duty cycle (0%–100%)** and **Fan PWM frequency (`Hz` / `kHz`)** to match your specific fan for quiet, smooth cooling.
* **Advanced 5V 3-Pin RGB Lighting Engine:** Full control over brightness, frame rate, active LED count (up to 22 LEDs), multiple animation modes, local phone presets, and 3 onboard memory slots with a customizable startup slot.

## Downloads & Resources

| Resource | Link | Notes |
| ----- | ----- | ----- |
| **Android App (APK)** | [Download Latest Release](https://github.com/danieladven0772-lgtm/Rheinmetal-Control-Board-App/releases/latest) | Official `.apk` installer for Android 8.0+ (API 26+) |
| **3D Board File** | [Download on Printables](https://www.printables.com/model/1903467-board-decoy-pd-trigger-5-15v-bp-v1) | 3D model for case/enclosure design |

## Technical Specifications & Requirements

| Parameter | Specification |
| ----- | ----- |
| **Supported Hardware** | Rheinmetall Control Board (`RHV1` / `RMXBP`, R1) |
| **Power Input** | USB Power Delivery (PD), **5–15V 3A** |
| **Output Voltage Levels** | Quiet (**5V**), Balanced (**9V**), Fast (**12V**), Boost (**15V**) — remappable via **Level Mapping** |
| **Peltier Output** | Dedicated high-current output pad; use **127-series (`TEC1-127xx`) or higher** to safely operate up to **15V** |
| **PWM (Fan) Output Limit** | **< 1A max** (never exceed 1A); match fan voltage rating to selected output level |
| **Recommended PWM Frequency** | **500 Hz – 5 kHz** (`0.5 – 5.0 kHz`); **do not exceed 20 kHz (`20,000 Hz`)** |
| **RGB Output** | **5V 3-pin** addressable RGB (`5V`, `Data`, `GND`), **< 1A max**, up to **22 Active LEDs** |
| **Mobile Compatibility** | Android **8.0+ (API 26+)** with Bluetooth & GPS/Location Services enabled |

## Safety Warnings

> **CRITICAL:** Read these precautions carefully before soldering, wiring, or powering on the board. **Always verify the specifications of every connected component to confirm full compatibility before applying power.**

* **Load Limit Warning:** **NEVER** connect a Peltier module or any heavy load exceeding **1A** to the **PWM (Fan)** or **RGB** outputs. High-current loads must only be connected to the dedicated **Peltier** output pads.
* **Component Compatibility & Voltage Rating Warning:** Always check the voltage and current ratings of every component (Peltier, fan, RGB LED, and USB PD adapter) before wiring or increasing voltage:
  * **Peltier Modules:** Use a **127-series (`TEC1-127xx`) or higher** Peltier module if you plan to run the board up to **Boost (15V)**. Lower-series Peltier modules rated for lower maximum voltages can overheat or fail at 15V.
  * **Cooling Fans:** Always use a fan rated for the voltage level you intend to run. If you connect a **12V (or lower) fan** and set the board to **Boost (15V)**, the fan's internal driver IC may not withstand the overvoltage and can be **permanently damaged or burn out**. *(Tip: Use **Level Mapping** below to cap maximum voltage if your components are rated 12V or lower.)*
* **PWM Frequency Heat Warning (Do Not Exceed 20 kHz):** The higher the PWM frequency, the harder the PWM IC works, which produces more heat. Keep your frequency within the recommended **500 Hz – 5 kHz (`0.5 – 5.0 kHz`)** starting range, and **NEVER set the PWM frequency above 20 kHz (`20,000 Hz`)**, as this greatly increases the risk of board overheating. Always monitor **Board temperature** in the app.
* **Polarity & RGB Voltage Check:** Double-check all positive (`+`) and negative (`-`) connections before applying power. Reverse polarity will permanently damage the board and connected components. The RGB output uses **5V 3-pin** LEDs only—do **not** connect 12V 4-pin RGB strips.
* **Power Off Before Wiring:** Always disconnect the USB PD cable before soldering or modifying connections, and inspect solder joints for bridges or shorts before powering on.
* **Peltier Thermal Management:** Never power a Peltier module without a properly mounted heatsink and cooling fan on its hot side.
* **Certified USB PD Adapter & Cable:** Use a USB PD adapter and USB-C cable rated for **5–15V 3A**. Standard 5V chargers will not trigger higher output levels (`Balanced`, `Fast`, or `Boost`).

> **DISCLAIMER (DWYOR — Do With Your Own Risk):** Any application, wiring configuration, component pairing, or usage outside the specifications and recommendations in this guide is strictly at your own risk (**DWYOR**). We are **not responsible or liable** for any hardware damage, burnout, overheating, or injury resulting from improper setup, incompatible components, or use outside our recommended limits.

## Hardware Output Pads Overview

Solder each component to its dedicated output pads on the board:

| Output Pad | Intended Component | Current Limit | Notes |
| ----- | ----- | ----- | ----- |
| **Peltier** | Peltier thermoelectric module (**127-series / `TEC1-127xx` or higher** for up to 15V) | Dedicated high-current | Verify `+` / `-` polarity and voltage rating; requires heatsink + fan |
| **Fan / PWM** | Cooling fan (voltage-matched to output level) | **Max 1A** | Do not run 12V (or lower) fans on **Boost (15V)**; controlled via duty cycle (`0%–100%`) and PWM frequency |
| **RGB** | **5V 3-pin** addressable RGB LED strip / ring (up to 22 LEDs) | **Max 1A** | **5V 3-pin (`5V`, `Data`, `GND`)** only; verify pin alignment before powering on |

## Installation & First-Time Setup

### Step 1: Solder Wiring & Power On
1. Disconnect all power, verify every component's voltage/current ratings, and solder each component to its dedicated output pads (**Peltier**, **Fan/PWM**, and **5V 3-pin RGB** separately). Double-check `+` / `-` polarities and ensure there are no solder bridges.
2. Connect the board to a **USB Power Delivery (PD)** adapter and USB-C cable rated for **5–15V 3A**.

### Step 2: Install the Android App (APK)
Download the latest `.apk` from [GitHub Releases](https://github.com/danieladven0772-lgtm/Rheinmetal-Control-Board-App/releases/latest) on your Android device (Android 8.0+), then follow the prompts below:

1. Open the downloaded `.apk` file and tap **Install**. *(If prompted by Android, allow **Install unknown apps** for your browser or file manager.)*
2. Because this app is installed outside the Google Play Store, **Google Play Protect** may show an *"App scan recommended"* popup. Tap **More details**.
3. Tap **Install without scanning** to complete installation.

| 1. Tap Install | 2. Tap More details | 3. Tap Install without scanning |
| :---: | :---: | :---: |
| <img src="assets/01-install-apk.jpg" alt="Step 1: Tap Install" width="230" /> | <img src="assets/02-play-protect-details.jpg" alt="Step 2: Tap More details" width="230" /> | <img src="assets/03-play-protect-install.jpg" alt="Step 3: Tap Install without scanning" width="230" /> |

### Step 3: Pair & Open Board Controls
1. Turn on both **Bluetooth** and **GPS / Location Services** on your smartphone (required by Android for Bluetooth scanning), and grant **Nearby Devices** permission if prompted.
2. Open the **Rheinmetall Control App** on the **Discover** tab. Once your board appears under **Available boards** (e.g., `RMXBP`), tap **Connect & add >**.

> **Note:** On first-time binding, the app may jump **directly into the board control menu** automatically once connected.

<p align="center">
  <img src="assets/04-discover-connect.jpg" alt="Discover and Connect Board" width="260" />
</p>

## App Dashboard & Controls

### 1. Board Control Overview
Once connected, the main dashboard gives you live status and quick access to every control on the board:

* **Device Header (`RMXBP` / Firmware & Status):** Displays the connected board name, firmware version, and live **Connected** indicator.
* **Board temperature (`°C`):** Real-time board temperature. Monitor this closely when running **Boost (15V)** or testing PWM settings.
* **Input Voltage (`V`):** Active USB PD voltage supplied to the board so you can confirm your selected output level is running.
* **Output control / Fan controls / Lighting:** Direct controls for voltage levels, level mapping, PWM fan tuning, and RGB effects.

### 2. Output Control & Physical Switch Level Mapping
Select one of four USB PD output voltage presets depending on your cooling and noise needs:

| Output Level | Default Voltage | Best Used For |
| ----- | ----- | ----- |
| **Quiet** | **5V** | Low power, minimal heat, quietest operation / standby cooling |
| **Balanced** | **9V** | Everyday cooling with a good balance of performance and thermal output |
| **Fast** | **12V** | Strong active cooling for heavier workloads (safe upper limit for standard 12V fans) |
| **Boost** | **15V** | Maximum cooling performance (requires a 15V-capable USB PD 3A charger, a **127-series or higher Peltier**, and a **15V-compatible fan**; monitor board temperature) |

> **COMPONENT VOLTAGE NOTICE:** Always check your component specifications before switching to **Boost (15V)**. Use a **127-series (`TEC1-127xx`) or higher** Peltier module and a fan rated to handle 15V. Running a **12V or lower fan** on **Boost (15V)** risks damaging or burning out the fan's internal driver IC.

#### Level Mapping (Physical Board Switch & Voltage Limiter)
You can also change voltage levels directly using the physical switch on the board:
* **1× Click:** Steps voltage **up** to the next level (`Level 1 → Level 2 → Level 3 → Level 4`).
* **2× Click:** Steps voltage **down** to the previous level (`Level 4 → Level 3 → Level 2 → Level 1`).

To customize what voltage each level triggers, tap **Mapping >** next to `Output level`. Tap any voltage (`5 V`, `9 V`, `12 V`, or `15 V`) under **Level 1–4** to apply it immediately—no save button is needed.

**Why use Level Mapping?** This feature works as a built-in **voltage limiter**. If your supporting components (such as a 12V fan or a lower-rated Peltier) **cannot safely handle 15V**, remap **Level 4** to **12V** or **9V** (as shown in the example below) so you can never accidentally push 15V into your hardware—even when clicking the physical switch on the board.

| 1. Tap Mapping > | 2. Assign Voltage per Level (1–4) |
| :---: | :---: |
| <img src="assets/06-open-level-mapping.jpg" alt="Open Level Mapping" width="270" /> | <img src="assets/07-level-mapping.jpg" alt="Level Mapping Menu" width="240" /> |

### 3. Fan Controls (PWM Duty Cycle & Frequency)
From the main dashboard, tap **Fan controls** (`100% >`) to open the PWM tuning panel.

| 1. Open Fan Controls | 2. PWM Tuning Panel |
| :---: | :---: |
| <img src="assets/08-open-fan-controls.jpg" alt="Open Fan Controls" width="250" /> | <img src="assets/09-fan-controls-pwm.jpg" alt="Fan Controls PWM Panel" width="360" /> |

#### Plain-Language Guide to PWM Controls
* **Actual duty cycle (`0% – 100%`):**
  * **What it does:** Controls your fan's speed.
  * **How it works (in simple terms):** Duty cycle "slices" the active power cycle—it decides what percentage of the time electricity stays **ON** versus **OFF** during each cycle. At **100%**, power is ON full-time (maximum fan speed); at **50%**, power is cut in half (ON half the time, OFF half the time, spinning roughly mid-speed); at **0%**, power is cut completely so the fan stops.
* **Fan PWM frequency (`Hz` / `kHz`):**
  * **What it does:** Sets how many times per second the board switches power to the fan ON and OFF.
  * **How it works (in simple terms):** Imagine flipping a light switch on and off hundreds or thousands of times every second. Because every fan motor is built differently, some fans buzz, whine, or stutter at certain switching speeds and run silently at others. Staying within **500 Hz – 5 kHz** gives most fans smooth, quiet control. Setting the frequency too high forces the PWM IC to switch much faster, increasing its workload and generating excess heat.

> **HEAT DISCLAIMER:** Use **500 Hz – 5 kHz (`0.5 – 5.0 kHz`)** as your recommended starting and operating range. Higher frequencies force the PWM IC to work harder and produce more heat—**setting the frequency above 5 kHz increases heat, and you must NEVER set it above 20 kHz (`20,000 Hz`)** due to a high risk of board overheating.

#### Switching Frequency Units (`Hz` ↔ `kHz`)
Tap **`Hz ▾`** inside the **Fan PWM frequency** input box to switch between **Hz** and **kHz**, pick your preferred unit, tap **Done**, then tap **Apply**.

| 1. Tap the `Hz ▾` Unit Selector | 2. Choose `Hz` or `kHz` & Tap Done |
| :---: | :---: |
| <img src="assets/10-pwm-unit-selector.jpg" alt="Tap Hz Unit Selector" width="320" /> | <img src="assets/11-pwm-unit-picker.jpg" alt="Choose Hz or kHz" width="300" /> |

Use this quick table as a rough reference when converting between **Hz** and **kHz** (`1 kHz = 1,000 Hz`):

| Hertz (Hz) | Kilohertz (kHz) | Quick Reference |
| ----- | ----- | ----- |
| **1 Hz** | `0.001 kHz` | 1 on/off cycle per second |
| **10 Hz** | `0.01 kHz` | 10 cycles per second |
| **100 Hz** | `0.1 kHz` | 100 cycles per second |
| **1,000 Hz** | `1 kHz` | Recommended starting range (**500 – 5,000 Hz** = **0.5 – 5 kHz**) |
| **10,000 Hz** | `10 kHz` | Higher PWM IC load & heat (**never exceed 20,000 Hz / 20 kHz**) |

#### How to Tune Your Fan Step-by-Step
Because **every fan model responds differently** to PWM signals, experiment within the safe range to find the best setting for your fan:
1. **Set a Starting Frequency:** Enter a value between **500 – 5,000 Hz** (or **0.5 – 5.0 kHz** if using `kHz` mode)—for example, start at **1,000 Hz (`1 kHz`)** or **2,000 Hz (`2 kHz`)**—and tap **Apply**.
2. **Test the Duty Cycle:** Slowly drag the **Actual duty cycle** slider upward from `0%` until the fan starts spinning smoothly. Note the minimum percentage your fan needs to start reliably (many fans require ~20%–40%).
3. **Fine-Tune for Noise & Smoothness:** If you hear whining/buzzing or the fan stutters at low speeds, test different frequencies within **500 Hz – 5 kHz** (tapping **Apply** each time) until it runs quietly and smoothly. Never exceed **20 kHz**.
4. **Check Board Temperature:** Confirm that **Board temperature** on the dashboard remains stable during sustained operation.

### 4. Lighting & Advanced RGB Controls
The RGB output supports **5V 3-pin addressable RGB** LED strips or rings (up to **22 LEDs**, max **1A**). Use the **Lighting** toggle on the main dashboard to turn LEDs ON/OFF, and tap **Effects and settings** (`>`) to open the **Advanced lighting** editor.

| 1. Tap Effects and settings | 2. Advanced Lighting Editor |
| :---: | :---: |
| <img src="assets/12-open-rgb-settings.jpg" alt="Open Effects and Settings" width="280" /> | <img src="assets/13-advanced-lighting.jpg" alt="Advanced Lighting Screen" width="240" /> |

#### Basic Settings (Applies to All Modes)

| Control | Function & Purpose | Recommendation |
| ----- | ----- | ----- |
| **Brightness (`0% – 100%`)** | Adjusts overall LED light intensity. | Use **40%–75%** for daily use to reduce heat, keep current draw well below the 1A limit, and extend LED lifespan. Use **100%** only when maximum visibility is needed. |
| **Frame rate (`fps`)** | Controls how many animation frames per second are rendered (e.g., `10 fps`). Higher values make motion smoother and faster. | Start around **10–20 fps** for smooth, low-overhead animations without jitter. |
| **Active LEDs (`1 – 22`)** | Sets how many LEDs on your connected 5V 3-pin strip or ring are active (up to 22 LEDs). | Set this to the **exact physical LED count** installed on your build so patterns like Rotation and Mirror align cleanly without dead gaps. |
| **Local works** | Opens presets saved locally on your smartphone so you can reload them anytime. | Use this to store a library of custom themes beyond the board's 3 onboard slots. |
| **Save locally** | Saves your current lighting configuration as a local preset on your phone. | Save your draft locally before experimenting with major changes so you can easily revert. |

#### Lighting Modes (1-by-1 Guide)

| Mode | Controls & Functions | Best Used For & Recommendations |
| ----- | ----- | ----- |
| **Global** (Solid Color) | **Color Wheel**, **Hue (`0°–360°`)**, **Saturation (`0%–100%`)**, **RGB (`0–255`)**, **HEX (`#RRGGBB`)**, and **Pastel colors** toggle (softens colors into lighter pastel shades). | Clean, static single-color lighting or matching an exact brand/setup color via HEX/RGB. Turn on **Pastel colors** for softer, less harsh ambient lighting. |
| **Breathing** | **Brightness step** (`Smooth` to `Strong` fade curve), **Color cycling** toggle (cycles through sequence automatically), **Color sequence (`1`–`7`)** slots, and per-slot **Hue** slider. | Relaxed pulsing ambient glow. Keep **Brightness step** toward **Smooth** (low value) for a gentle, natural fade; enable **Color cycling** with 2–4 complementary hues for subtle color shifts. |
| **Strobe** | **Flash count (`1`–`5`)** per burst, **Flash interval (`ms`)** between flashes, **Pause (`ms`)** between bursts, **Color count (`1`–`5`)**, and **Color sequence** + **Hue** per slot. | High-visibility alert or beacon effects. Start with a moderate **Flash interval** (`60–100 ms`) and a longer **Pause** (`2000–3000 ms`) so the effect looks crisp without being overly harsh on the eyes. |
| **Rotation** | **Interactive LED Ring & Color Wheel** (click LEDs to assign colors), **Direction** (`Stop` / `CW` / `CCW`), **Pastel colors** toggle, **Trail length (`5`–`9` LEDs)**, and **Turn off slot** (disables selected LED slot). | Spinning ring/comet effects on circular LED rings. Set **Trail length** to **6–7** for a balanced comet tail, and use **CW** or **CCW** to match your fan's rotation direction. |
| **Rainbow** | **Hue range (`0°–360°`)** dual slider (limits color spectrum), **Flow speed** (`Slow` to `Fast`), **Saturation** (`Soft` to `Vivid`, `0–255`), **Phase (`0°–359°`)** starting offset, **Mirror** toggle (symmetrical from center), and **Fade** toggle (soft brightness wave). | Classic flowing spectrum or custom 2-tone gradients. Narrow the **Hue range** (e.g., `180°–300°` for cyan-to-magenta) and enable **Mirror** for a sleek, modern dual-tone look instead of full rainbow. |

#### Lighting Slots (Saving to Board Memory)

To keep your RGB settings saved directly inside the control board after power-off:

* **Slots `0`, `1`, `2`:** Three onboard hardware memory slots. Tap a slot number to select where you want to store or load a preset.
* **Save:** Writes your current lighting configuration to the selected onboard slot (`0`, `1`, or `2`).
* **Set startup slot:** Sets the selected slot as the default lighting preset that automatically loads every time the board powers on.
* **Recommendation:** Save your three favorite everyday looks in Slots `0`, `1`, and `2` (for example: `0` = subtle solid color, `1` = breathing, `2` = rainbow/rotation), then tap **Set startup slot** on your preferred default so the board remembers it without needing to reconnect your phone.

## Troubleshooting

| Issue | Possible Cause | Recommended Fix |
| ----- | ----- | ----- |
| **Board does not appear in Bluetooth scan** | Bluetooth or Location Services disabled, or missing app permissions | Turn on **Bluetooth** and **GPS / Location Services**, grant **Nearby Devices** permission in Android Settings, and confirm the board is powered on. |
| **Play Protect warns "App scan recommended"** | Normal Android notice for sideloaded `.apk` files outside the Play Store | Tap **More details** → **Install without scanning** (see Installation Step 2 above). |
| **Cannot install the `.apk` file** | Android blocks sideloaded apps by default | Enable **Install unknown apps** for your browser or file manager in Android Settings, then open the `.apk` again. |
| **Balanced / Fast / Boost voltage does not activate** | Charger or cable does not support USB PD (5–15V 3A), or level is remapped | Switch to a certified USB PD adapter and USB-C cable rated for **5–15V 3A**, and check **Mapping >** to confirm each level's assigned voltage. |
| **Board gets unusually hot during fan operation** | PWM frequency set too high (above 5 kHz, or especially > 20 kHz) or heavy load on wrong pad | Lower **Fan PWM frequency** back into **500 – 5,000 Hz (`0.5 – 5.0 kHz`)** and tap **Apply** (never exceed **20 kHz**). Confirm no Peltier or >1A load is connected to the Fan/PWM or RGB pads. |
| **Fan stops working or smells burnt on Boost (15V)** | Fan rated 12V or lower was overvolted at 15V, damaging its driver IC | Disconnect power immediately. Replace with a 15V-compatible fan, or use **Level Mapping** to cap all levels at **12V** or lower. |
| **Peltier overheats or fails on Boost (15V)** | Peltier series below 127 (lower voltage rating) or insufficient heatsink | Disconnect power immediately. Use a **127-series (`TEC1-127xx`) or higher** Peltier module with a proper heatsink and fan for 15V operation. |
| **Fan whines, buzzes, or won't spin at low %** | Frequency mismatch or duty cycle below fan startup threshold | Test different frequencies within **500 Hz – 5 kHz** (tap **Apply** after each change) and raise **Actual duty cycle** slightly until startup is smooth. |
| **RGB LEDs do not light up or show wrong colors** | Wrong LED type (e.g., 12V 4-pin), reversed wiring, or wrong Active LEDs count | Confirm you are using a **5V 3-pin** addressable RGB LED (`5V`, `Data`, `GND`), verify solder joints, and match **Active LEDs** to your strip/ring. |
| **RGB settings reset after unplugging power** | Settings were not saved to an onboard slot or startup slot not set | Select Slot **0**, **1**, or **2**, tap **Save**, then tap **Set startup slot** while connected. |

## Disclaimer & Liability (DWYOR)

All wiring, modifications, component selections, and use cases performed outside the recommendations and specifications stated in this guide are strictly **Do With Your Own Risk (DWYOR)**. Rheinmetall and the author accept **no responsibility or liability** for any damage to the control board, connected components, power adapters, or surrounding property resulting from incompatible hardware, improper wiring, or operation beyond recommended limits.

## License & Usage Terms

**All Rights Reserved.**

The software (`.apk`) and documentation provided in this repository are strictly for personal use with official **Rheinmetall** hardware products. You may **not** modify, reverse-engineer, redistribute, or use these files for commercial purposes without explicit written permission from the author.
