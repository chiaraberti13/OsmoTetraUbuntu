<p align="center"><img src="assets/project-icon.svg" alt="OsmoTetraUbuntu project icon" width="48"></p>
<p align="center"><sub>Icon: <a href="https://fontawesome.com/">Font Awesome Free</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> · color adapted</sub></p>

<p align="center"><img src="assets/banner.svg" alt="OsmoTetra" width="100%"></p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-F2C94C?style=flat-square" alt="Active">
  <img src="https://img.shields.io/badge/category-SDR%20%26%20RADIO-22D3EE?style=flat-square" alt="SDR and radio">
  <img src="https://img.shields.io/badge/stack-Python-8B949E?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/licence-GPL--3.0-2EA043?style=flat-square" alt="GPL 3.0">
</p>

> A TETRA receiver and analysis environment for Ubuntu with guided installation, simplified startup and diagnostic tooling.

<p align="center"><a href="docs/manual.en.md"><strong>Complete guide</strong></a> · <a href="SECURITY.md">Security</a> · <a href="LICENSE">Licence</a></p>

---

## Key features

- guided installation and configuration;
- reception and diagnostic interface;
- controlled configuration management;
- documented logs, troubleshooting and uninstall flow.

## 🗺️ Architecture Diagram

```mermaid
flowchart TD
    accTitle: Architecture of OsmoTetraUbuntu
    accDescr: The operator can open the spectrum display on its own. Monitor mode uses the same GNU Radio receiver and passes its output to the TETRA decoder and telive.
    cmd["osmotetra"] --> panel["PyQt5 control panel"]
    cmd --> start["avvia.sh"]
    hw["SDR receiver"] --> flow["GNU Radio · osmotetra_rx.py"]
    start --> flow
    flow --> spectrum["Spectrum display"]
    flow --> decode["TETRA decoder"]
    decode --> mon["telive monitor"]

    classDef core fill:#23313a,stroke:#7193a7,color:#f4f7f8;
    classDef output fill:#2b3035,stroke:#8b959e,color:#f4f7f8;
    class start,flow,decode core;
    class spectrum,mon output;
```

The operator can open the spectrum display on its own. Monitor mode uses the same GNU Radio receiver and passes its output to the TETRA decoder and telive.

## Quick start

```bash
git clone https://github.com/chiaraberti13/OsmoTetraUbuntu.git
cd OsmoTetraUbuntu
chmod +x install.sh
./install.sh
```

See the [complete guide](docs/manual.en.md) for requirements, commands, the interface legend and troubleshooting.

## Responsible use

Use the project only in compliance with applicable law and on systems, hardware and signals for which you hold valid authorization.

## Community and collaboration

- [Contributing](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security reports](SECURITY.md)
- [Accessibility and verification limits](ACCESSIBILITY.md)
- [Report a problem or propose an improvement](https://github.com/chiaraberti13/OsmoTetraUbuntu/issues/new/choose)
- [Project license](LICENSE)
