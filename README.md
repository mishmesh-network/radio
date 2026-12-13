# Radio

Notes, research and tooling on radio receivers and transceivers (FM/AM, CB, PMR, DMR), modifications, amateur radio, mesh networks and related technologies.

The mesh network notes belong to [MishMesh Network](https://mishmesh.network) (formerly MishMash Mesh; technical label MM); they live in [docs/mishmesh/](docs/mishmesh/).

The main workspace (with Polish translations, working notes and downloaded binaries) lives on Google Drive. This repository holds the English summaries only.

## Contents

| Date | Topic | Document |
|---|---|---|
| 2026-11-27 | Baofeng DM-32UV: firmware change (stock, OpenGD77/OpenDM32, OpenDMR), accessories, repeaters, alternative radios, radio/internet/mesh bridges | [docs/2026-11-27-dm-32uv/report.md](docs/2026-11-27-dm-32uv/report.md) |
| 2026-11-27 | DM-32UV downloaded files: sources and SHA256 checksums (binaries are not stored in git) | [files/2026-11-27-dm-32uv/](files/2026-11-27-dm-32uv/) |
| 2026-11-27 | MishMesh Network: public manifesto | [docs/mishmesh/MANIFESTO.md](docs/mishmesh/MANIFESTO.md) |
| 2026-11-27 | MishMesh Network: analysis of similar projects, comparison tables, blockchain ideas, pros/cons, open questions | [docs/mishmesh/2026-11-27-analysis.md](docs/mishmesh/2026-11-27-analysis.md) |
| 2026-11-27 | MishMesh Network: estimate of unused Wi-Fi routers worldwide (technology, vendors, flashability, USB, ISP lock, number of ISPs) | [docs/mishmesh/2026-11-27-unused-routers-estimate.md](docs/mishmesh/2026-11-27-unused-routers-estimate.md) |
| 2026-12-01 | MishMesh Network: any unused (including old) phone as a node, radio controller and antenna station; Android/iOS apps; estimate of unused phones worldwide | [docs/mishmesh/2026-12-01-old-phones.md](docs/mishmesh/2026-12-01-old-phones.md) |

See [PROJECT_LOG.md](PROJECT_LOG.md) for the chronological log.

## Canonical documents on Google Drive

Each document has exactly one current version. Older copies were moved to the `_Archiwum duplikatów` folder on 2026-11-27; that folder now lives outside the Radio folder as a separate `Radio-Archive` folder. Archived copies should not be edited. The Drive workspace has one structure: `EN/`, `PL/`, `Files (firmware & software)/`.

| Document | English (EN/) | Polish (PL/) |
|---|---|---|
| MishMesh manifesto | [MishMesh Network Manifesto](https://docs.google.com/document/d/1qsYk5HEpyoXXvBmaePOwq6WL0KkZLCXShTyOjpgBqkI/edit) | [Manifest MishMesh Network](https://docs.google.com/document/d/1V-3Xy-Md2uAZ6FfoRPLf6Nya-DSbbAlrhpNPkNJB2_Q/edit) |
| MishMesh working assumptions and ideas | (Polish only by design) | [MishMesh – Założenia i pomysły](https://docs.google.com/document/d/1esSNRfnlg_Xv7fQ9B7EUS916asu9p5oNgTBWGgd2HAk/edit) |
| MishMesh analysis, opinion and questions | [2026-11-27 MishMesh Analysis](https://docs.google.com/document/d/1qYDQ8aZbJZI_6jpjiBL3fB1ujfPH4HaaD-FZhcqHvEE/edit) | [2026-11-27 Analiza MishMesh](https://docs.google.com/document/d/1haj_G2wX_vG_0lf0I8rMpSdoEFVAamCIrlQopT9by4E/edit) |
| MishMesh research: mesh networks | [Research – mesh networks](https://docs.google.com/document/d/1v0lk22NbJA9MnmzqaxED_6jf0sp8csLb5lCYSqmZ65A/edit) | [Research – sieci mesh](https://docs.google.com/document/d/1g4Wes6VoDwlh2zX2XwuNDmEIZ4w8GtOGDLE2u16tZq8/edit) |
| MishMesh token, monetisation, legal | [Token, monetisation and legal risks](https://docs.google.com/document/d/1ePH7NfySYegH8ZkzCBAVDJPbK7nucfNj-z7wNP79nkc/edit) | [Token, monetyzacja i ryzyka prawne](https://docs.google.com/document/d/1p4CULNHIE1MUepyHOQWs0a-UX5Xi3BisRGBAAB5vGgQ/edit) |
| MishMesh unused routers estimate (doc and spreadsheet) | [Unused Wi-Fi routers worldwide: estimate](https://docs.google.com/document/d/1CwVSLFvLTLeaBx-r2Y7mXRBBJ5dMzFZTcmTYvWsgKVc/edit), [estimate model](https://docs.google.com/spreadsheets/d/18IXAK-AL6SkNswFpWij04_VIuez-GZylh4jE8JyALT8/edit) | [Nieużywane routery Wi-Fi na świecie: szacunek](https://docs.google.com/document/d/12TEWIJ-AWpgiGGRcexfq6LW7EV-s12GbPTbaQt0LBs0/edit), [model szacunkowy](https://docs.google.com/spreadsheets/d/1VsJnsEQrWZmswMKKx-DjRDyzfolddWvGCkQRdNpixm4/edit) |
| DM-32UV report | [Baofeng DM-32UV report](https://docs.google.com/document/d/1oVhfB1xnGUIu9Pp6tdlyoj1qRtL9X89_gjjGNTa4BxY/edit) | [Raport DM-32UV](https://docs.google.com/document/d/15NpMLLYadY98E209LlAjnpK7BZCOYfujARosbaA8dME/edit) |
| DM-32UV files: sources and checksums | [README – sources, checksums, missing files](https://docs.google.com/document/d/10wAiW5PQU011OghQswOgQtKbjsr_02DYJ38rERLlvnc/edit) (Files/) | |
| MishMesh unused phones, old ones included (analysis and estimate) | [MishMesh – Old phones as network nodes, radio controllers and antenna stations](https://docs.google.com/document/d/1CcQG83xgM2hVY8gzcKgrLkfjQ6vPcr-WkTILdL6v9FY/edit) | [MishMesh – Stare telefony jako węzły sieci, sterowniki radiostacji i stacje z anteną](https://docs.google.com/document/d/1M7-o6wOzxgKXgrG0o26YWHrJo1w09qN8lb5JddUmqdk/edit) |
| Project log | [Project log](https://docs.google.com/document/d/1Tnqaq-iAXWi76ym8H6JYt4FIasM5HEVj0_DGkKyHO-Q/edit) | [Dziennik projektu](https://docs.google.com/document/d/10PAtDlK6nKm6ZzjluoDHg1NRiaMOM7HS1OBZlyJpkUU/edit) |

## Safety

Flashing radio firmware can brick the device. Always back up both flash chips first. Transmitting requires the appropriate licence; respect band plans and local regulations.

## Related projects

MishMesh Network aims to work with open projects such as [Reticulum](https://reticulum.network/), [Meshtastic®](https://meshtastic.org/), [MeshCore](https://meshcore.io/), [Yggdrasil](https://yggdrasil-network.github.io/), [OpenWrt](https://openwrt.org/), [LibreMesh](https://libremesh.org/), [B.A.T.M.A.N. advanced](https://www.open-mesh.org/), [WireGuard®](https://www.wireguard.com/) and [Matrix](https://matrix.org/), and is open to every communication protocol that is open source and still developed (comparison of LoRa and other mesh projects: [net/docs/research/open-mesh-projects.md](https://github.com/mishmesh-network/net/blob/main/docs/research/open-mesh-projects.md)). MishMesh is an independent community project and is not affiliated with or endorsed by them. Full list with licences and trademark notices: [net/docs/related-projects.md](https://github.com/mishmesh-network/net/blob/main/docs/related-projects.md).

<sub>Meshtastic® is a registered trademark of Meshtastic LLC. OpenWrt is a registered trademark of Software Freedom Conservancy. "WireGuard" and the "WireGuard" logo are registered trademarks of Jason A. Donenfeld. Matrix is a trademark of The Matrix.org Foundation. LoRa® is a trademark of Semtech Corporation. Raspberry Pi is a trademark of Raspberry Pi Ltd.</sub>

## License

Text and documents in this repository are licensed under [Creative Commons Attribution-ShareAlike 4.0](LICENSE) (CC BY-SA 4.0). Third-party files, firmware and trademarks referenced here belong to their owners and are not covered by this license.

Contributing, code of conduct, security policy and support: see the organization defaults in [mishmesh-network/.github](https://github.com/mishmesh-network/.github).
