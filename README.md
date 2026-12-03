---
publishDate: 2026-12-03T00:00:00Z
title: DiabCare - Smart Diabetic Mobility and Foot-Risk Monitoring
excerpt: A low-cost, ankle-worn wearable built only from MYOSA Mini kit parts that tracks walking patterns against each patient's own baseline and shares follow-up indicators with a clinician through a Flutter app.
image: DiabCare/diabcare-cover.jpg
tags:
- MYOSA
- ESP32
- Wearable
- Healthcare
- TinyML
- IoT
- Diabetes
- Gait Analysis
---

# DiabCare: Smart Diabetic Mobility and Foot-Risk Monitoring

<p align="center">
<img src="/assets/images/DiabCare/diabcare-cover.jpg" width="800"><br/>
<i>DiabCare worn on the lateral ankle with the OLED facing upward</i>
</p>

> A MYOSA-based ankle wearable that turns everyday walking into simple, traceable follow-up indicators for people with diabetes and their clinicians.

---

## Acknowledgements

DiabCare was developed by **Abdelrahman Wael, Ganna Khaled and Mariam Radwan** (Department of Biomedical and Electronics Engineering, Egypt Japan University of Science & Technology), funded by and carried out under the umbrella of **IEEE SIGHT E-JUST SBAG**. Thanks to the **MYOSA** team for the plug-and-play kit that made a full sensing-to-cloud prototype possible without any custom PCB.

Aligned with **UN SDG 3** (Good Health and Well-being) and **SDG 10** (Reduced Inequalities).

Source repository: <https://github.com/IEEE-SIGHT-E-JUST-SBAG/DiabCare-MYOSA-7.0>

---

## Overview

**What it does.** DiabCare is an ankle-worn wearable that measures how a person walks and how much they walk. An MPU6050 captures motion at 100 Hz, the MYOSA ESP32 analyses it on the device, the OLED gives immediate local feedback, and records are uploaded over Wi-Fi to a Firebase Realtime Database. A Flutter app shows a **patient view** and a **clinician view**.

**The problem.** Diabetic foot complications (ulceration, infection, amputation) are largely preventable, but routine gait and foot-loading assessment exists only in specialised clinics, at long intervals. Gait labs, pressure walkways and instrumented insoles are costly, need trained staff and capture short clinic episodes rather than daily life. Cloud-only wearables assume constant internet. In Egypt alone, about 13.2 million adults (20-79) live with diabetes (19.8% prevalence, IDF Diabetes Atlas 11th ed., 2024). Peripheral neuropathy lets the foot be overloaded repeatedly without the person noticing.

**Who it is for.** People with diabetes at risk of foot complications, and the clinicians who follow them, especially where specialist foot clinics are far away or crowded.

**How it works.** DiabCare compares each patient with *their own* baseline (first 7 days of use), so no labelled patient data are needed. It segments steps, classifies activity, extracts gait features and runs four analysis functions, ending in a transparent **Stable / Watch / Review** follow-up indicator. Everything safety-relevant runs on the ESP32 and never depends on the network.

> **Not a medical device.** DiabCare is an indicator-based awareness tool. It does **not** diagnose diabetic foot disease, does **not** measure plantar pressure or skin temperature, and loading features are an inertial proxy, relative to each patient.

**Key features:**

* 100% MYOSA Mini kit hardware: no external microcontroller, sensor or custom PCB
* On-device step detection, bout segmentation and gait-feature extraction
* TinyML activity classifier (Static / Walking / Other) with a threshold-rule fallback
* Personal-baseline analysis: asymmetry, foot-loading pattern, behaviour change, longitudinal indicator
* Offline-first: OLED feedback always works; flash store-and-forward uploads when Wi-Fi returns
* Flutter app with patient and clinician views, Firebase Auth and role-based security rules
* Built-in Demo Mode that replays 26 synthetic days to show Stable -> Watch -> Review

---

## Demo / Examples

### **Images**

<p align="center">
<img src="/assets/images/DiabCare/diabcare-hardware.jpg" width="800"><br/>
<i>MYOSA ESP32 motherboard, MPU6050, OLED and Li-Po battery inside the 3D-printed enclosure</i>
</p>

<p align="center">
<img src="/assets/images/DiabCare/diabcare-oled.jpg" width="800"><br/>
<i>OLED local feedback: activity, step count and follow-up status</i>
</p>

<p align="center">
<img src="/assets/images/DiabCare/diabcare-app.jpg.png" width="800"><br/>
<i>Flutter app: patient view and clinician trend view</i>
</p>

### **Videos**

**Live demonstration video (normal walking, simulated asymmetry, fault handling)**

<p align="center">
<a href="https://www.youtube.com/watch?v=DQapD-B9VgA" target="_blank">
<img src="https://img.youtube.com/vi/DQapD-B9VgA/maxresdefault.jpg" width="800" alt="Click to watch the DiabCare demo on YouTube">
</a><br/>
<i>Click to watch the DiabCare demo on YouTube</i>
</p>

---

## Features (Detailed)

### **1. System Architecture**

```mermaid
flowchart LR
    A["MPU6050<br/>ankle, 100 Hz"] -->|I2C| B["MYOSA ESP32"]
    B --> C["OLED<br/>local feedback, works offline"]
    B -->|"Wi-Fi station<br/>clinic / home / hotspot"| D[("Firebase<br/>Realtime Database")]
    D --> E["Flutter app<br/>patient view"]
    D --> F["Flutter app<br/>clinician view"]
```

Core 1 senses and analyses at 100 Hz; core 0 runs the network task, so uploads never disturb sampling.

| MYOSA module | Role in DiabCare |
|---|---|
| MPU6050 (accel. + gyro) | Steps, step timing, impact peaks, walking activity |
| ESP32 motherboard | Acquisition, on-device processing, TinyML inference, risk logic |
| ESP32 Wi-Fi (on-board) | IoT link to Firebase, with local buffering when offline |
| OLED display | Activity, steps, gait status, sensor errors |

### **2. Firmware Flowchart**

The complete on-device cycle. All feedback runs on the ESP32; cloud upload is optional (store-and-forward). The cycle repeats continuously.

```mermaid
flowchart TD
    S(["Power on"]) --> I["Initialize I2C, OLED, MPU6050<br/>load personal baseline"]
    I --> OK{"Sensor OK?"}
    OK -->|No| ERR["OLED: Sensor Error<br/>retry"]
    ERR --> I
    OK -->|Yes| ACQ["Acquire accel + gyro<br/>100 Hz"]
    ACQ --> PRE["Preprocess<br/>DLPF 44 Hz, gravity removal,<br/>2 s windows"]
    PRE --> ACT["TinyML activity classifier<br/>Static / Walking / Other"]
    ACT --> W{"Walking?"}
    W -->|Yes| STEP["Step detection, bout segmentation,<br/>gait feature extraction"]
    STEP --> AI["AI analysis layer<br/>asymmetry, foot-loading proxy,<br/>behaviour change"]
    W -->|"No: update static and daily timers only"| SUM
    AI --> SUM["Daily and weekly summary<br/>vs personal baseline"]
    SUM --> RISK["Longitudinal risk indicator<br/>Stable / Watch / Review"]
    RISK --> OLED["OLED local feedback<br/>status and message"]
    OLED --> WIFI{"Wi-Fi available?"}
    WIFI -->|Yes| UP["Upload to Firebase"]
    WIFI -->|No| BUF["Buffer records in flash<br/>retry when online"]
    UP --> APP["Flutter app<br/>patient and clinician views"]
    BUF --> ACQ
    APP --> ACQ
```

### **3. Sensing, Validation and Preprocessing**

* Reads 3-axis acceleration and angular velocity at **100 Hz** (foot-level gait events contain fast transients).
* A non-responding sensor or implausible value triggers **Sensor Error** on the OLED and a retry, so results are never based on missing or wrong data.
* MPU6050 internal DLPF at about 44 Hz (below the 50 Hz Nyquist frequency); gravity removed by subtracting a 1 s moving average of the acceleration magnitude `a_mag = sqrt(ax^2 + ay^2 + az^2)`.
* 2 s windows (N = 200, 50% overlap) with features:

```plaintext
RMS      = sqrt( (1/N) * sum( a_dyn[n]^2 ) )
variance = (1/N) * sum( (a_dyn[n] - mean(a_dyn))^2 )
```

### **4. Activity Recognition**

```mermaid
flowchart LR
    W["2 s window<br/>1 s stride"] --> F["Flatten block<br/>RMS, std, ..."]
    F --> M["TinyML int8 model"]
    M --> C{"Confidence<br/>high enough?"}
    C -->|Yes| L["Class: Static / Walking / Other"]
    C -->|No| R["Fallback: RMS and variance<br/>threshold rule"]
    R --> L
    L --> D{"Same class for<br/>3 consecutive windows?"}
    D -->|Yes| A["Accept class change"]
    D -->|No| K["Keep previous class"]
    A --> T["Daily totals:<br/>steps, walking time,<br/>longest static period"]
    K --> T
```

### **5. Step Detection and Gait Features**

```mermaid
flowchart TD
    G["Sagittal angular velocity w_s"] --> P["Peak detection in mid-swing<br/>min interval 0.3 s, min prominence"]
    P --> H["Heel strike = acceleration peak<br/>shortly after swing peak"]
    H --> B{"At least 10 steps with<br/>no pause longer than 2 s?"}
    B -->|Yes| BOUT["Walking bout"]
    B -->|No| DISC["Not a bout"]
    BOUT --> FE["Features per bout"]
    FE --> F1["Cadence (steps/min)"]
    FE --> F2["Stride time: mean, CV"]
    FE --> F3["Stride regularity<br/>(normalized autocorrelation)"]
    FE --> F4["Heel-strike peak a_hs"]
    FE --> F5["Loading-rate proxy<br/>max d|a|/dt near heel strike"]
```

`CV = 100 * sigma_T / mean_T`. Because the sampling rate limits how well sharp transients are captured, `a_hs` and the loading-rate proxy are **relative measures within one patient and device**, never absolute forces.

### **6. AI Analysis Layer (personal baseline)**

All four functions run on the ESP32 relative to the patient's own baseline, built from the first 7 days of use (or the first sessions in the prototype).

| Function | Method | Output |
|---|---|---|
| Gait asymmetry detection | Symmetry index between left- and right-leg recordings vs. baseline range | Asymmetry flag per feature |
| Abnormal foot-loading pattern | Mahalanobis distance of the bout feature vector (stride-time CV, regularity, `a_hs`, loading proxy) vs. baseline; cumulative loading index | Loading flag and daily index (inertial proxy, not plantar pressure) |
| Walking-behaviour change | z-scores of daily steps, walking minutes, bout count/length, cadence, longest static period | Behaviour-change flag |
| Longitudinal risk indicator | Count of active flags and weekly least-squares trend | Stable / Watch / Review |

```plaintext
Symmetry index :  SI = 100 * |X_L - X_R| / (0.5 * (X_L + X_R))      [%]
                  flag when SI exceeds the limit

Mahalanobis    :  D_M = sqrt( (x - mu)^T * Sigma^-1 * (x - mu) )
                  flag bout when D_M exceeds the limit

Cumulative load:  CLI = sum over all steps k of the day of a_hs,k

Behaviour z    :  z = (m_d - mu_b) / sigma_b
                  flag when |z| >= 2 on at least 2 consecutive days
```

With one sensor, `X_L` and `X_R` come from two sessions under the same protocol, so day-to-day variation also enters SI; the baseline range accounts for this. These quantities describe how the foot strikes the ground and are not plantar pressure: the system has no pressure sensor.

```mermaid
flowchart TD
    BF["Bout feature vector"] --> MD["Mahalanobis distance<br/>vs baseline mean and covariance"]
    MD --> FL1["Loading-pattern flag"]
    LR["Left and right leg recordings"] --> SI["Symmetry index per feature"]
    SI --> FL2["Asymmetry flag"]
    DM["Daily metrics"] --> Z["z-score vs baseline<br/>abs(z) >= 2 on 2+ days"]
    Z --> FL3["Behaviour-change flag"]
    FL1 --> CNT["Count active flags<br/>and weekly trend"]
    FL2 --> CNT
    FL3 --> CNT
    CNT --> LVL["Stable / Watch / Review"]
```

### **7. Follow-up Indicator Levels**

| Level | Rule | Response |
|---|---|---|
| **Stable** | At most 1 active flag over the last 7 days | Monitoring continues |
| **Watch** | 2 active flags, or a worsening weekly trend | Neutral OLED message; marked in clinician view |
| **Review** | 3+ active flags, or a flag persisting 7 days | OLED shows "Consider clinical follow-up"; highlighted in clinician view |

```mermaid
stateDiagram-v2
    [*] --> Learning
    Learning --> Stable: baseline complete
    Stable --> Watch: 2 flags or worsening trend
    Watch --> Review: 3+ flags or flag persists 7 days
    Review --> Watch: flags fall
    Watch --> Stable: flags fall
    note right of Watch
        A level change is applied only after
        3 consecutive evaluation cycles
    end note
```

The output is a **follow-up prioritisation indicator, not a diagnosis**. The weekly trend is the slope of a least-squares line through the weekly means.

### **8. Offline-First Operation and Cloud**

* All analysis and OLED feedback run on-device.
* Bouts and daily summaries are queued in flash (300 records, oldest dropped) and uploaded in order when Wi-Fi returns; live status (every 5 s while walking) is best-effort.
* Firebase Realtime Database under a pseudonymous patient node; per-device authentication; security rules with a role map (devices / patientUsers / clinicians). No names or direct identifiers are stored in the cloud.
* MQTT with a broker is an equivalent alternative for the same data flow.

```mermaid
sequenceDiagram
    participant S as Sensing core (core 1)
    participant N as Network task (core 0)
    participant Q as Flash ring buffer (300 records)
    participant F as Firebase
    participant A as Flutter app
    S->>N: Live status (every 5 s while walking)
    S->>Q: Bout and daily summary records
    alt Wi-Fi available
        N->>F: Upload queued records in order
        F-->>A: Real-time update
    else Wi-Fi lost
        N->>Q: Keep records (oldest dropped past 300)
        Note over S: OLED feedback continues offline
    end
    N->>F: Resume and flush queue when Wi-Fi returns
```

### **9. Flutter App**

* **Patient view:** activity, steps, simple status.
* **Clinician view:** trend graphs of gait indicators, baseline comparison and follow-up level.
* Firebase Auth and Realtime Database, updated in real time.

### **10. Demo Mode**

Triggered from the app switch or serial `d`. Replays **26 synthetic days** on a *separate* analysis instance (it never touches the real baseline) and uploads under `patients/<id>/demo/`. It is labelled as synthetic on the OLED, in the app and in the data. Simulated asymmetry (heel lift) is a proof of function, not pathological gait.

```mermaid
flowchart LR
    T["Trigger: app switch or serial d"] --> SEP["Separate analysis instance<br/>real baseline untouched"]
    SEP --> RP["Replay 26 synthetic daily summaries"]
    RP --> UPD["Upload to patients/id/demo/"]
    UPD --> LB["Labelled synthetic<br/>OLED, app, data"]
    LB --> VIEW["Clinician view moves<br/>Stable -> Watch -> Review"]
```

### **11. Intended Live Demonstration**

```mermaid
flowchart LR
    S1["Stage 1<br/>Normal operation<br/>sit, stand, walk"] --> S2["Stage 2<br/>Gait asymmetry<br/>heel lift (simulation)"]
    S2 --> S3["Stage 3<br/>Longitudinal view<br/>Demo Mode"]
    S3 --> S4["Stage 4<br/>Fault handling<br/>sensor unplug, network off"]
```

1. **Normal operation:** sit, stand, walk; OLED shows activity, steps and Stable while the app shows live data.
2. **Gait asymmetry:** walk with a small heel lift on one side; asymmetry and loading flags rise (simulation, stated as such).
3. **Longitudinal view:** Demo Mode moves the clinician view from Stable to Watch to Review.
4. **Fault handling:** disconnect the sensor to see Sensor Error and retry; turn off the network to see buffering and later upload.

### **12. Hardware and Placement**

A lightweight 3D-printed enclosure holds the motherboard, MPU6050, OLED and Li-Po battery, worn on the lateral ankle with an elastic strap. It keeps the sensor in a constant orientation so it records limb motion, not device slippage. Foot-mounted inertial sensors observe the swing and heel-strike events used for step detection. If the MPU6050 is connected by the kit's JST cable instead, the motherboard can sit on the shin; reduce the I2C clock to 100 kHz if readings drop out.

### **13. Methodology**

The project follows a design-first, validate-later workflow. Safety-relevant logic is built and unit-tested before any hardware or patient data are involved.

```mermaid
flowchart TD
    M1["1. Requirements<br/>problem, users, SDG 3 and 10"] --> M2["2. Hardware selection<br/>MYOSA kit only, no custom PCB"]
    M2 --> M3["3. Firmware and gait engine<br/>step detection, features, baseline analysis"]
    M3 --> M4["4. Host unit tests on PC<br/>pure-logic modules"]
    M4 --> M5["5. IoT layer<br/>Firebase, rules, store-and-forward, Flutter app"]
    M5 --> M6["6. Data collection<br/>scripted tasks, 100 Hz, Edge Impulse"]
    M6 --> M7["7. TinyML training and export<br/>split by session"]
    M7 --> M8["8. Placement validation<br/>ankle strap vs shoe mount"]
    M8 --> M9["9. Threshold calibration<br/>after placement is fixed"]
    M9 --> M10["10. Demonstration and later<br/>ethics-approved clinical study"]
```

**Data collection protocol (planned).** Team members wear the unit on the ankle and stream accelerometer data at 100 Hz over USB serial to Edge Impulse during scripted tasks: sitting or standing still, normal-speed walking, slow walking, brisk walking, and simulated asymmetry (small heel lift or light ankle weight on one side).

| Parameter | Value |
|---|---|
| Participants | 3 team members |
| Conditions | 4 |
| Sessions per condition | 3 |
| Duration per session | 2 minutes |
| Planned total | 3 x 4 x 3 x 2 = 72 minutes |
| Sampling rate | 100 Hz |
| Labelling | By task |
| Windowing | 2 s window, 1 s stride |
| Features | Edge Impulse flatten block (incl. RMS, standard deviation) |
| Model | Small neural network, int8 quantised, exported as C++ library |
| Split | Train/test **by recording session** (overlapping windows from one session are not independent) |
| Metrics | Accuracy, per-class precision and recall, confusion matrix, memory footprint, inference time on ESP32 |

```mermaid
flowchart LR
    R["Record tasks<br/>100 Hz over USB serial"] --> LB["Label by task"]
    LB --> WN["Window 2 s, stride 1 s"]
    WN --> FB["Flatten block"]
    FB --> TR["Train small NN"]
    TR --> Q8["Quantize int8"]
    Q8 --> EX["Export Arduino library<br/>DiabCare_inferencing"]
    EX --> EV["Evaluate on held-out sessions<br/>and measure on ESP32"]
```

**Placement validation (planned).** Two mounts, lateral ankle strap and shoe-mounted, are compared with the same participant and tasks on: (i) repeatability of step detection across sessions, (ii) stability of the heel-strike peak, (iii) activity classification accuracy, (iv) comfort and movement restriction. Thresholds are calibrated only after the mount is chosen.

### **14. Results**

> **SYNTHETIC VALUES - NOT MEASURED.** The numbers in the tables marked *synthetic* are illustrative placeholders generated for demonstration. They are **not** real measurements, no patients were involved, and they must not be read as evidence of clinical or technical performance. Replace them with measured values after data collection. Only the "Verified" table below reflects real work. Simulated asymmetry is a proof of function, not pathological gait.

**Verified so far (software, on PC - real)**

| Component | Result |
|---|---|
| Step detection | Host test passes |
| Bout segmentation | Host test passes |
| Symmetry index | Host test passes |
| Mahalanobis distance | Host test passes |
| Personal baseline | Host test passes |
| Demo Mode timeline (26 synthetic days) | Host test passes; the timeline drives the indicator Stable -> Watch -> Review |

Run them with `g++ -std=c++17 -I firmware/DiabCare tests/test_logic.cpp -o t && ./t`.

**Synthetic TinyML evaluation (held-out sessions, 1,440 windows)**

| Metric | Synthetic value |
|---|---|
| Overall accuracy | 95.6% |
| Static precision / recall | 97.1% / 97.9% |
| Walking precision / recall | 95.5% / 96.2% |
| Other movement precision / recall | 93.8% / 91.7% |

*Synthetic confusion matrix (rows = true class, columns = predicted):*

| True \ Predicted | Static | Walking | Other |
|---|---|---|---|
| Static | 470 | 6 | 4 |
| Walking | 5 | 577 | 18 |
| Other | 9 | 21 | 330 |

**Synthetic hardware, placement and calibration values**

| Metric | Synthetic value |
|---|---|
| Model flash / RAM footprint on ESP32 | about 42 KB / 7 KB |
| Inference time on ESP32 | about 3 ms per window |
| Step-count repeatability across sessions (CV) | 2.1% |
| Heel-strike peak stability, ankle strap vs. shoe mount (CV) | 6.8% vs. 9.4% |
| Activity accuracy, ankle strap vs. shoe mount | 95.6% vs. 93.1% |
| Chosen mount | Lateral ankle strap (better stability and accuracy) |
| Symmetry index of stride-time CV, baseline vs. heel lift | 4.2% (sd 1.8) vs. 14.6% |
| Mahalanobis distance, baseline vs. heel lift | 2.1 (sd 0.6) vs. 4.8 |
| Calibrated limits (SI / D_M / swing-peak prominence) | 10% / 3.5 / 40 deg/s |
| Asymmetry and loading flags during heel-lift walking | Both raised in the synthetic scenario |

**Interpretation limits.** All thresholds remain provisional design values until set from real recordings. Clinical validity requires a later study with ethics approval and informed consent.


---

## Usage Instructions

**1. Set up Firebase** by following `docs/FIREBASE_SETUP.md` (rules, users, access map).

**2. Flash the firmware.** Copy `secrets.example.h` to `secrets.h`, then **verify `GYRO_SAGITTAL_AXIS` and `GYRO_SIGN` in `config.h`** for your ankle mount and upload `firmware/DiabCare`.

Serial monitor (115200 baud):

| Key | Action |
|---|---|
| `l` / `r` | Select instrumented leg (left / right) |
| `d` | Toggle Demo Mode |

For bench tests, set `BASELINE_DAYS` to 1-2.

**3. Run the app.**

```bash
cd flutter_app
flutter create .
flutterfire configure
flutter pub get
flutter run
```

**4. No hardware? Simulate a patient.**

```bash
python tools/simulate_patient.py ...
```

Then open the app as clinician.

**5. Train the TinyML model (optional).**

```plaintext
1. Flash firmware/DataCollection (streams ax, ay, az in g at 100 Hz)
2. edge-impulse-data-forwarder --frequency 100
3. Record Static / Walking / Other (including slow, brisk, heel-lift)
4. Edge Impulse: 2 s window, 1 s stride, flatten block, int8
5. Export Arduino library named DiabCare_inferencing
6. Uncomment USE_EDGE_IMPULSE in the firmware
```

Split train/test **by session**, not by window.

**6. Run host tests.**

```bash
g++ -std=c++17 -I firmware/DiabCare tests/test_logic.cpp -o t && ./t
```

**OLED behaviour:** activity, steps, asymmetry/loading status and *Learning / Stable / Watch / Review*. Review shows "Consider clinical follow-up". Sensor Error with retry appears on sensor failure.

---

## Tech Stack

* **MYOSA Mini kit:** ESP32 motherboard, MPU6050, OLED, on-board Wi-Fi
* **Firmware:** C/C++ (Arduino, ESP32 core 2.x/3.x), dual-core FreeRTOS tasks
* **TinyML:** Edge Impulse (int8 quantised neural network)
* **Cloud:** Firebase Realtime Database and Firebase Auth
* **App:** Flutter (patient and clinician views)
* **Tools:** Python simulator, C++ host unit tests

---

## Requirements / Installation

**Hardware (MYOSA kit only):** MYOSA ESP32 motherboard, MYOSA MPU6050, MYOSA OLED, Li-Po battery, 3D-printed enclosure and elastic ankle strap.

**Arduino libraries:**

```plaintext
Adafruit SSD1306
Adafruit GFX
ArduinoJson (v7)
```

**Software:**

```bash
# FlutterFire CLI
dart pub global activate flutterfire_cli

# Edge Impulse data forwarder (optional, for TinyML)
npm install -g edge-impulse-cli

# Simulator dependencies (see tools/simulate_patient.py)
pip install requests
```

---

## File Structure (Optional)

```
/DiabCare-MYOSA-7.0
├─ firmware/
│  ├─ DiabCare/              # main sketch: gait engine, baseline analysis, OLED, Firebase client
│  └─ DataCollection/        # streams ax, ay, az @100 Hz for Edge Impulse
├─ flutter_app/              # patient + clinician app
├─ firebase/
│  └─ database.rules.json    # security rules (devices / patientUsers / clinicians)
├─ tests/
│  └─ test_logic.cpp         # host tests
├─ tools/
│  └─ simulate_patient.py    # fake device writing the Demo layout to Firebase
├─ docs/
│  ├─ FIREBASE_SETUP.md
│  └─ IMPLEMENTATION_NOTES.md  # paper -> code map + open decisions
└─ README.md
```

---

## Limitations and Honesty Notes

* The numbers in the Results section marked *synthetic* are placeholders, not measurements; replace them before relying on them.
* Pure-logic modules (gait, analysis, Demo timeline) are unit-tested on a PC and pass. The Arduino hardware paths, Firebase REST client and Flutter app have **not** been fully run on a real board/device by the author of this scaffold; expect small fixes (library versions, axis/sign, I2C).
* All thresholds are **provisional** and must be calibrated from recordings. No patient data are used; clinical validity requires an ethics-approved study with informed consent.
* One sensor means one leg at a time; real-time two-sided analysis needs a second sensor.
* The prototype uses `setInsecure()` TLS. Pin the Google root CA before any real use, and test the rules in the Firebase Rules Playground.
* Cloud sync depends on connectivity; local feedback does not.
* **Future work:** second sensor, clinical validation study with ethics approval, longer-term personalisation, foot-temperature or plantar-pressure sensing.

---

## License (Optional)

Add your chosen open-source license here (for example MIT) and include a `LICENSE` file in the repository.

---

## Contribution Notes (Optional)

Issues and pull requests are welcome. Please keep pure-logic changes covered by `tests/test_logic.cpp`, never commit `secrets.h` or Firebase credentials, and keep any new threshold clearly marked as provisional until validated.

### References

1. International Diabetes Federation, *IDF Diabetes Atlas*, 11th ed.
2. Armstrong, Boulton, Bus, "Diabetic foot ulcers and their recurrence," *N. Engl. J. Med.*, vol. 376, no. 24, 2017.
3. IWGDF Guidelines on the prevention of foot ulcers in persons with diabetes.
4. Tao et al., "Gait analysis using wearable sensors," *Sensors*, vol. 12, no. 2, 2012.
5. Moe-Nilssen and Helbostad, "Estimation of gait cycle characteristics by trunk accelerometry," *J. Biomech.*, vol. 37, no. 1, 2004.
6. Bao and Intille, "Activity recognition from user-annotated acceleration data," *Pervasive Computing*, LNCS 3001, 2004.
7. Mannini and Sabatini, "Machine learning methods for classifying human physical activity from on-body accelerometers," *Sensors*, vol. 10, no. 2, 2010.
8. Warden and Situnayake, *TinyML*, O'Reilly, 2019.
9. Hymel et al., "Edge Impulse: An MLOps platform for tiny machine learning," MLSys 2023.
