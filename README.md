# Autonomous Deep-Space Cosmic Navigation System (AI-EKF Fusion Core)

[!\[Live Demo](https://img.shields.io/badge/Demo-GitHub%20Pages-0ea5e9?style=for-the-badge&logo=github)](https://madanreddy39.github.io/autonomous-cosmic-navigation/)
[!\[License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
\[!\[Tech](https://img.shields.io/badge/Stack-ES%20Modules%20%7C%20HTML5%20Canvas%20%7C%20Tailwind-38bdf8?style=for-the-badge)]()

An interactive, browser-based deep-space autonomous navigation simulator combining a **7-State Extended Kalman Filter (EKF)** with a lightweight **Online AI Residual Neural Core** to fuse **Fermi 3PC Millisecond Pulsars (XNAV)**, **Hipparcos Star Tracker** bearings, and **Quantum Inertial Measurement Unit (QIMU)** data in real time—complete with a live parallel **AI-EKF vs. Pure EKF Baseline** error comparison chart.

\---

## Repository Structure

```text
autonomous-cosmic-navigation/
├── .github/workflows/deploy.yml   # Automated GitHub Pages deployment
├── index.html                     # Entry markup \\\& telemetry UI
├── styles.css                     # Glassmorphism styling \\\& canvas rules
├── js/
│   ├── math.js                    # Physical constants, randn(), 7x7 Mat library
│   ├── aiCore.js                  # Online 5->8->3 AIResidualCore neural corrector
│   ├── ekf.js                     # 7-state Extended Kalman Filter (EKF7State)
│   ├── sensors.js                 # Fermi 3PC, Hipparcos, planets \\\& SensorSuite
│   ├── telemetryChart.js          # Live HiDPI AI-EKF vs Pure EKF error graph
│   └── main.js                    # Closed-loop simulation, dual-filter runner \\\& Canvas renderer
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
└── README.md
```

\---

## Key Features

* **Parallel Dual-Filter Benchmarking:** Runs the **AI-EKF** and a **Baseline Pure EKF** side by side on identical initial states and noisy sensor streams, plotting both errors and live RMSE reduction in `js/telemetryChart.js`.
* **7-State Extended Kalman Filter (`js/ekf.js`):** Estimates 2D position, 2D velocity, X/Y QIMU accelerometer biases, and onboard atomic clock bias across 36-hour XNAV photon integration windows and continuous QIMU/star-tracker ticks.
* **Online AI Residual Core (`js/aiCore.js`):** A compact `5 -> 8 -> 3` Multi-Layer Perceptron (`tanh` activations) trained live via SGD on smoothed EKF innovations (`emaInnovX`, `emaInnovY`, `emaInnovCb`, `vx`, `vy`) to cancel persistent drift without offline pre-training datasets.
* **Interactive Sensor Fault Injection:** Toggle **Pulsar XNAV**, **Hipparcos Star**, **Quantum IMU**, and **AI Residual Core** mid-flight to observe filter covariance growth, marker separation, and real-time error curves.
* **Full Solar System Sandbox:** Real orbital radii and periods for all 8 planets, Main Asteroid Belt, Kuiper Belt, 12 AU deep-space waypoint, and click-to-place custom launch coordinates.

\---

## System Architecture

```text
  \\\[Ground-Truth Spacecraft Dynamics]
                  │
                  ▼
       \\\[Virtual Sensor Suite]
   ┌──────────────┼──────────────┐
   ▼              ▼              ▼
Quantum IMU   Fermi 3PC      Hipparcos
(Accel+Bias)  Pulsar XNAV   Star Bearing
   │              │              │
   ├──────────────┴──────────────┼──────────┐
   ▼                             ▼          ▼
\\\[AI-EKF Predict \\\& Update]   \\\[Pure EKF Baseline]
   │   ▲                         │
   ▼   │                         │
\\\[AI Residual Core]               │
   │                             │
   ▼                             ▼
\\\[Autonomous Guidance]    \\\[TelemetryChart Live RMSE]
```

### State Vector

$$\\mathbf{x}*k = \\begin{bmatrix} p\_x \& p\_y \& v\_x \& v\_y \& b*{ax} \& b\_{ay} \& c\_{\\text{bias}} \\end{bmatrix}^T$$

\---

## Quick Start

Because this project uses native browser ES Modules (`<script type="module">`), serve the directory over HTTP rather than double-clicking `index.html`:

```bash
git clone https://github.com/madanreddy39/autonomous-cosmic-navigation.git
cd autonomous-cosmic-navigation
python3 -m http.server 8000
```

Open `http://localhost:8000` in any modern browser.

\---

## References

1. D. A. Smith et al. (Fermi-LAT Collaboration), *"The Third Fermi Large Area Telescope Catalog of Gamma-Ray Pulsars"*, The Astrophysical Journal, Vol. 958, No. 2, p. 191, 2023. DOI: `10.3847/1538-4357/acee67`.
2. European Space Agency (ESA), *The Hipparcos and Tycho Catalogues*, ESA SP-1200, 1997.

\---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

