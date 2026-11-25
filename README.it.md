<p align="center"><img src="assets/banner.svg" alt="OsmoTetra" width="100%"></p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-F2C94C?style=flat-square" alt="Active">
  <img src="https://img.shields.io/badge/category-SDR%20%26%20RADIO-22D3EE?style=flat-square" alt="SDR and radio">
  <img src="https://img.shields.io/badge/stack-Python-8B949E?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/licence-GPL--3.0-2EA043?style=flat-square" alt="GPL 3.0">
</p>

> Ricevitore e ambiente di analisi TETRA per Ubuntu: installazione guidata, avvio semplificato e strumenti diagnostici.

<p align="center"><a href="docs/manual.it.md"><strong>Manuale completo</strong></a> · <a href="SECURITY.md">Sicurezza</a> · <a href="LICENSE">Licenza</a></p>

---

## Funzionalità principali

- installazione e configurazione guidate;
- interfaccia di ricezione e diagnostica;
- gestione controllata delle configurazioni;
- log, risoluzione dei problemi e disinstallazione documentati.

## 🗺️ Diagramma dell’architettura

```mermaid
flowchart TD
    accTitle: Architettura di OsmoTetraUbuntu
    accDescr: L’operatore può aprire la sola vista dello spettro. La modalità monitor usa lo stesso ricevitore GNU Radio e invia la sua uscita al decoder TETRA e a telive.
    cmd["osmotetra"] --> panel["Pannello di controllo PyQt5"]
    cmd --> start["avvia.sh"]
    hw["Ricevitore SDR"] --> flow["GNU Radio · osmotetra_rx.py"]
    start --> flow
    flow --> spectrum["Vista dello spettro"]
    flow --> decode["Decoder TETRA"]
    decode --> mon["Monitor telive"]

    classDef core fill:#23313a,stroke:#7193a7,color:#f4f7f8;
    classDef output fill:#2b3035,stroke:#8b959e,color:#f4f7f8;
    class start,flow,decode core;
    class spectrum,mon output;
```

L’operatore può aprire la sola vista dello spettro. La modalità monitor usa lo stesso ricevitore GNU Radio e invia la sua uscita al decoder TETRA e a telive.

## Avvio rapido

```bash
git clone https://github.com/chiaraberti13/OsmoTetraUbuntu.git
cd OsmoTetraUbuntu
chmod +x install.sh
./install.sh
```

Consulta il [manuale completo](docs/manual.it.md) per requisiti, comandi, legenda dell’interfaccia e troubleshooting.

## Uso responsabile

Utilizza il progetto esclusivamente nel rispetto della normativa e su sistemi, hardware e segnali per i quali possiedi un’autorizzazione valida.

## Comunità e collaborazione

- [Come contribuire](CONTRIBUTING.md)
- [Codice di condotta](CODE_OF_CONDUCT.md)
- [Segnalazioni di sicurezza](SECURITY.md)
- [Accessibilità e limiti delle verifiche](ACCESSIBILITY.md)
- [Segnalare un problema o proporre un miglioramento](https://github.com/chiaraberti13/OsmoTetraUbuntu/issues/new/choose)
- [Licenza del progetto](LICENSE)
