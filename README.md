# Nuclear-Throne-Tracker

**Author:** NoviceBarrier

A lightweight overlay that records your runs, statistics, and progress in *Nuclear Throne*. Export logs for analysis or sharing with the community.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Data Export](#data-export)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

*Nuclear-Throne-Tracker* runs alongside the game and displays real‑time information such as kills, deaths, time elapsed, and collected items. All data is saved locally and can be exported to CSV or JSON for further analysis.

---

## Features

- **Live overlay** – Shows key stats without leaving the game screen.
- **Run logging** – Automatically records each session with timestamps.
- **Progress tracking** – Cumulative totals for weapons, mutations, and achievements.
- **Export options** – Save logs as CSV or JSON files.
- **Cross‑platform** – Works on Windows and Linux (via Steam).
- **Open source** – Built with Rust for performance and Unity for the overlay layer.

---

## Installation

1. Download the latest release from the page below.
2. Extract the archive to a folder of your choice.
3. Run `Nuclear-Throne-Tracker.exe` (Windows) or the appropriate binary for Linux.

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>
</div>

---

## Usage

1. Launch *Nuclear Throne* first.
2. Start the tracker executable.
3. The overlay will appear in the corner of the game window.
4. Press **F9** to toggle visibility, **F10** to start/stop logging manually.

---

## Data Export

- Logs are written to the `logs` directory with filenames like `run_2024-11-30_14-23-05.csv`.
- Use the **Export** button in the overlay (accessible with **F11**) to generate a combined report for all recorded runs.

---

## Contributing

Contributions are welcome! Please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a Pull Request describing the improvement.

See `CONTRIBUTING.md` for detailed guidelines.

---

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Get%20Started-Now-green?style=for-the-badge" alt="Get Started"></a>
</div>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```