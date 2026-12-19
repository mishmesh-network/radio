# Radio project: chronological log

Newest entries at the top. Each dated topic has a folder `YYYY-MM-DD <topic>` in EN/ and PL/; programs and firmware live in `Files (firmware & software)/YYYY-MM-DD <topic>`.

## Workspace structure

- **EN/**: English documents (primary language)
- **PL/**: Polish documents (secondary language; working documents and ideas are Polish only)
- **Files (firmware & software)/**: downloaded programs, firmware, tools, with SHA256SUMS.txt and a sources README
- Root: Equipment sheet, the original prompt, the OpenGD77-on-DM-32 PDF
- `Radio-Archive` (separate folder next to Radio, formerly `_Archiwum duplikatów` inside it): archived duplicates
- GitHub [`mishmesh-network/radio`](https://github.com/mishmesh-network/radio): English-only summary

## 2026-12-12

- **Message update** (MishMesh Team): MishMesh is described first by privacy, no company control, no tracking, free use and shared ownership (offline use is an extra), and hardware as **any** unused router or phone, not "old". Manifesto draft 0.2; dated analyses get a note.

## 2026-12-10

- **Names unified**: "MMN" is retired. **MishMesh** is used in text and **MM** (`mm`) in technology (names under `*.mm.internal`, `mm-agent`, SSIDs `MM-xxxx`). Element names (Spot, Box, Node, Anchor, Gate, Bridge, Island, Region, Core) are English proper names in every language. Names, abbreviations, glossary and a white-label plan: Drive EN/MishMesh Network/2026-12-10 and PL/MishMesh Network/2026-12-10; glossary in [mishmesh-network/net](https://github.com/mishmesh-network/net/blob/main/docs/glossary.md).

## 2026-12-02

- **Project renamed**: MishMash Mesh is now **MishMesh Network** (short name MMN unchanged); main domain [mishmesh.network](https://mishmesh.network), GitHub organization [`mishmesh-network`](https://github.com/mishmesh-network), YouTube [@mishmesh.network](https://www.youtube.com/@mishmesh.network). The repository folder `docs/mishmash-mesh/` was moved to [docs/mishmesh/](docs/mishmesh/) and links were updated. Dated documents and older log entries keep the old name as history; the dated analyses carry a short rename note.

## 2026-12-01

- **Unused phones in MMN** (titled "old phones" at the time): analysis of three roles for unused smartphones (Phone Gate: controller of a LoRa or amateur radio; Phone Spot: local hotspot; Phone Box: phone instead of a Raspberry Pi next to a stock router), the "stronger external antenna" question, Android vs iOS, existing and proposed apps, and an estimate of about 1.0 billion usable old smartphones worldwide (range 0.35 to 2.7 billion, about twice the unused routers). Summary: [docs/mishmesh/2026-12-01-old-phones.md](docs/mishmesh/2026-12-01-old-phones.md). EN and PL documents in MishMash Mesh/2026-12-01 on Drive; new "Old phones" tab in the router estimate spreadsheet.

## 2026-11-27

- **DM-32UV firmware research**: report "Baofeng DM-32UV: firmware change, accessories, repeaters, alternatives" (EN/2026-11-27 DM-32UV, PL/2026-11-27 DM-32UV).
- **Downloads**: official Baofeng CPS and firmware, all stock firmware (ROW and HR Vocoder), all CPS versions 1.22–1.60, backup/flash tools (OpenUV008, VK3KYY, OpenDMR), mods, OpenDMR source → Files/2026-11-27 DM-32UV. Missing: OpenDM32/OpenGD77 binaries and OpenDMR release package (host blocked), large files over ~3 MB (in the Claude project Library).
- **MishMash Mesh (MMN) startup idea**: Manifesto (EN, PL), Analysis: similar projects, comparison tables, blockchain, opinion and questions (EN, PL), Working assumptions and ideas (PL only).
- **Duplicate clean-up**: two parallel MishMash Mesh structures on Drive were merged into one (EN, PL, Files). One canonical version was chosen per document, differences were merged in, and the copies were moved to `_Archiwum duplikatów` (nothing deleted). The canonical map is in [README.md](README.md#canonical-documents-on-google-drive).
- **Archive moved**: `_Archiwum duplikatów` was taken out of the Radio folder and renamed `Radio-Archive` (a separate folder next to Radio). File links still work.
- **Unused Wi-Fi routers estimate (MMN)**: about 520 M working routers unused worldwide (range 230-980 M), about 87% not flashable, 44% with USB, 56% from ISPs, about 50,000 ISPs worldwide. Summary: [docs/mishmesh/2026-11-27-unused-routers-estimate.md](docs/mishmesh/2026-11-27-unused-routers-estimate.md); spreadsheet and EN/PL documents on Drive in MishMash Mesh/2026-11-27.
- **MMN architecture and node hierarchy**: analysis of the "stock router + microcomputer" model (no flashing), security and law, node naming proposals (recommended: Core, Anchor, Node, Spot, Bridge, Gate, Island). Summary: [docs/mishmesh/2026-11-27-architecture-node-hierarchy.md](docs/mishmesh/2026-11-27-architecture-node-hierarchy.md).
- **Open to every open protocol (2026-12-13)**: comparison of about 45 LoRa and other mesh projects (licence, last release, verdict) in [net/docs/research/open-mesh-projects.md](https://github.com/mishmesh-network/net/blob/main/docs/research/open-mesh-projects.md); rule recorded: MishMesh accepts bridges to every protocol that is open source and still developed; Manifesto updated.
