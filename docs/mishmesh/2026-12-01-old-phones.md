# MishMesh: old phones as network nodes, radio controllers and antenna stations (2026-12-01)

> **Note (2026-12-12):** the project now says **any unused phone** (a spare, replaced or old one) instead of "old phones". This dated study keeps its original wording; its estimates count usable unused phones, most of which are old.

*Status: analysis and order-of-magnitude estimate. Labels: DATA = published figure with a source, EST = our estimate. App facts were checked on 2026-12-01; app stores change quickly, so re-check before a pilot.*

## 1. Short answer

- **Yes, it makes sense.** An unused smartphone already has what a MishMesh Box needs: a battery that works as a built-in UPS, Wi-Fi, Bluetooth LE, GPS, a screen, a camera for QR setup, and an ARM processor stronger than a Raspberry Pi Zero. It costs nothing and it is already in the drawer.
- **There are more usable old phones than old routers.** GSMA estimates 5 to 10 billion dormant phones worldwide (DATA). After removing feature phones, dead units and phones too old for current apps, about **1.0 billion** (range **0.35 to 2.7 billion**) old smartphones could still run MishMesh software (EST). That is about **twice** the 520 million unused routers from our router study.
- **Best roles, in order of realism:**
  1. **Phone Gate (controller of a bigger radio):** the phone is the screen, brain and internet/Wi-Fi uplink of a LoRa node, an amateur radio TNC or an SDR receiver. The antenna sits on the radio, not on the phone. Works on Android and iOS today with existing apps.
  2. **Phone Spot (local access point with services):** an Android phone opens a local Wi-Fi network and serves chat, a map and offline Wikipedia. Works on stock Android with limits; does not work on iPhone.
  3. **Phone Box (full MishMesh node):** an Android phone with root or postmarketOS (Linux) does the job of the MishMesh Box. Only a small share of phones (about 2 to 5%, EST) can be unlocked and run full Linux.
- **"Phone + stronger external antenna"** is mostly a dead end for the phone itself: phones have no antenna socket and opening them breaks waterproofing and warranties. The practical version is a phone connected (Bluetooth or USB) to a radio that has the big antenna, or a USB Wi-Fi card with an external antenna on a rooted or Linux phone.
- **iPhone** is useful as a client and as a controller of LoRa radios over Bluetooth (Meshtastic, MeshCore), but it cannot be an access point without a mobile data plan and cannot run background servers. MishMesh node software should target **Android first**, iOS as a client.

## 2. Starting point: mishmesh.netlify.app

The project's research notes describe a 2022 concept by Nicholas Parisi for refugee camps. Version 1 used a Raspberry Pi 4B; **version 2 used an old Google Pixel 3 smartphone as the central unit**, with LoRaWAN hardware and solar, wind and kinetic power. The project stopped at the prototype stage. The note suggests using its ideas in MishMesh: old phones instead of a Raspberry Pi, portable off-grid field nodes, and pictogram/voice-first UX. This document develops the first two ideas.

## 3. Why a phone is a good node

| What the phone has | Why it matters for MishMesh |
|---|---|
| Battery (2,000 to 5,000 mAh) | Built-in UPS: the node keeps working for hours in a blackout. A Raspberry Pi needs a separate power bank. |
| Wi-Fi (2.4 and often 5 GHz) | Access point, client, Wi-Fi Direct and on Android 8+ Wi-Fi Aware. |
| Bluetooth LE | Standard link to LoRa radios (Meshtastic, MeshCore, RNode) and Bluetooth TNCs. |
| USB-C or micro-USB with OTG (Android) | USB Ethernet, USB LoRa boards, RTL-SDR receivers, audio interfaces. |
| Screen, camera, speaker, microphone | Local setup by QR code, status display, voice messages, push-to-talk. |
| GPS and sensors | Node position for the map, time without internet. |
| Mobile modem (LTE/5G) | Optional internet bridge for an island when a SIM is present. |
| Price: 0 | Already owned. Avoids e-waste. |

Power use: a phone with the screen off draws about 1 to 3 W (EST), roughly 10 to 25 kWh per year, compared with 7 to 17 W for a router plus Box.

## 4. The roles in detail

### 4.1 Phone Gate: controller of a bigger radio (recommended first)

The phone does not transmit far itself. It controls a radio that does, and it bridges that radio into MishMesh over Wi-Fi.

| Radio | Link to phone | Existing app (Android / iOS) | Notes |
|---|---|---|---|
| Meshtastic LoRa node (Heltec, LilyGO T-Beam, RAK) | BLE, USB, Wi-Fi | Meshtastic (Google Play, F-Droid / App Store, iOS 16.6+) | Node can sit on a mast with a big antenna, phone stays indoors. Licence-free ISM band. |
| MeshCore LoRa companion | BLE (USB/Wi-Fi in some clients) | Community clients such as ArcScope (Google Play) / official MeshCore app (App Store), PommeCore | Check meshcore.io for the current official Android client. |
| RNode (Reticulum LoRa) | BLE, USB | Sideband (APK from GitHub or F-Droid via the author's repo) / no official iOS app; community "Reticulum Mobile App" (sideload) | Reticulum's licence keeps it out of main F-Droid. MishMesh stays "compatible with", not "based on". |
| Amateur VHF/UHF radio, APRS | Bluetooth TNC (e.g. Mobilinkd) or audio cable | APRSdroid / limited | Requires an amateur licence. No encryption allowed on amateur bands. |
| DMR, D-STAR, YSF via internet reflectors | Phone as hotspot to reflector networks | BlueDV, DroidStar (Google Play) / DroidStar via TestFlight | Requires an amateur licence. |
| RTL-SDR receiver (receive only) | USB-OTG | SDR++ (Android pre-release), RF Analyzer, SDR Driver / not practical on iOS | Listening station, spectrum watch, ADS-B, weather sats. |
| CB or PMR radio (voice) | Audio interface + VOX or PTT cable | No ready MishMesh app (to build) | Voice gateway only where the law allows; most countries forbid connecting PMR446 to networks. |

Why first: it works today, needs no root, uses software that thousands of people already run, and it matches the MishMesh "Gate" and "Anchor" roles. An old phone plus a 20 to 40 USD LoRa board on a window or roof is the cheapest MishMesh radio station.

### 4.2 Phone Spot: local access point with services

| Level | What is needed | What works | Limits |
|---|---|---|---|
| L0: app on stock Android | Android 8+ | `LocalOnlyHotspot` API (Android 8+) or the system hotspot opens a local Wi-Fi network; the app serves a captive page, chat, map and Kiwix (offline Wikipedia, already has a built-in "Hotspot" server). | Hotspot without SIM is allowed on many phones but not all (vendor and operator builds differ). Android may kill background apps (Doze); needs "ignore battery optimisation" and a foreground service. No 802.11s or batman-adv. |
| L1: rooted Android or LineageOS-type ROM | Unlockable bootloader | Full control of Wi-Fi, USB Wi-Fi drivers on some kernels, scripts via Termux. | Unlocking is possible on a minority of models; operator-locked phones usually cannot. |
| L2: postmarketOS (mainline Linux) | One of about 723 supported models (Feb 2026, tiered support) | A real Linux node: batman-adv, Yggdrasil, rnsd, the MishMesh agent. Equivalent to Box Lite/Pro. | Only well-supported models are reliable. Small share of the phone pool. |

On iPhone the Personal Hotspot works only when the phone shares mobile data under a carrier plan that includes it (Apple support), and iOS does not allow long-running local servers in the background. **An iPhone cannot be a MishMesh Spot.**

### 4.3 Phone Box: phone instead of the Raspberry Pi next to a stock router

This is the mishmesh.netlify.app v2 idea mapped onto the MishMesh architecture (stock router as Spot + Box).

- **What works on stock Android:** the phone joins the stock router as a Wi-Fi client or through a USB-Ethernet adapter, opens the router's web panel and applies the MishMesh router driver (SSID MM-xxxx, DHCP off). It can join the global IP core with the official Yggdrasil Android app (F-Droid, version 0.1-021 with core 0.5.13, March 2026) and the Reticulum layer with Sideband.
- **What does not work without root:** the island mesh between Boxes (802.11s + batman-adv) needs kernel access. So a stock-Android Phone Box is a **leaf node**: it serves its Spot and connects upward over the internet, over a cable or through a neighbouring full node.
- **With postmarketOS** the phone becomes a full Box, often with a stronger CPU than a Pi and a battery included.

Recommendation: keep the Raspberry Pi / OpenWrt Box as the reference design and add **Phone Box (leaf)** as an officially supported, zero-cost entry option.

### 4.4 Phone with a stronger external antenna

| Option | Verdict |
|---|---|
| Solder a pigtail to the phone's internal antenna or RF test port | Not recommended: breaks the phone's sealing, detunes the radio, voids warranty, hard to repeat. |
| Clip-on or "booster" antennas without a cable | Little or no measurable gain. Not recommended. |
| Phone in a window or on a mast in a weatherproof box, with a passive reflector behind it | Cheap, legal, gives a few dB in one direction. Good for Phone Spot. |
| USB Wi-Fi adapter with an external antenna (needs root, LineageOS-type ROM or postmarketOS) | Works on L1/L2 phones. Use mt76 chipsets that support mesh (as in the Box hardware list). |
| **Phone + LoRa node with an external antenna (BLE/USB)** | **Recommended.** The antenna goes where the radio is: roof, mast, window. Same as role 4.1. |

Legal note: a stronger antenna improves reception and range, but the radiated power limit still applies (for example in the EU 100 mW EIRP at 2.4 GHz Wi-Fi; LoRa 868 MHz has power and duty-cycle limits per sub-band). Antenna gain counts towards the limit, so transmit power may have to be reduced.

## 5. Android vs iOS

| Capability | Android | iOS |
|---|---|---|
| Local Wi-Fi access point without SIM | Often yes (`LocalOnlyHotspot`, system hotspot; varies) | No |
| Long-running background node | Possible with a foreground service; vendors may still kill it | No |
| BLE to LoRa radios | Yes | Yes |
| USB-OTG (SDR, USB LoRa, USB Ethernet, TNC) | Yes on most phones | Very limited |
| Install apps outside the store | Yes (F-Droid, APK) | Only with sideloading tools or TestFlight |
| Full Linux / root | Some models (postmarketOS, custom ROMs) | No |
| Role in MishMesh | Gate, Spot, Box (leaf or full) | Client and Gate (controller of a LoRa radio) |

## 6. App examples

### 6.1 Existing apps MishMesh can use or bridge to

| App | Android | iOS | What it gives MishMesh |
|---|---|---|---|
| Meshtastic | Yes (Play, F-Droid) | Yes (App Store) | LoRa messaging through a node; most popular LoRa mesh. |
| MeshCore | Community clients (e.g. ArcScope) | Official app, PommeCore | LoRa repeater networks, strong in Europe. |
| Sideband (Reticulum/LXMF) | Yes (APK, author's F-Droid repo) | No official app | LXMF messages over LoRa (RNode), Wi-Fi, TCP. |
| Columba | Yes | No | Simple Reticulum messaging and voice on Android. |
| Yggdrasil | Yes (F-Droid) | No official app found | Joins the MishMesh global IPv6 core. |
| Kiwix | Yes (with hotspot server) | Yes | Offline Wikipedia and other libraries for an island. |
| Briar | Yes (maintenance mode since July 2026, security fixes only) | No | Bluetooth/Wi-Fi/Tor messaging; shows how hard Android background work is. |
| bitchat | Sideload / unofficial builds | Yes (App Store since July 2025) | Bluetooth mesh chat between nearby phones. |
| Bridgefy | Yes | Yes | Bluetooth mesh chat; closed source, past security research found serious flaws. |
| APRSdroid | Yes | No | APRS position and messages via amateur radio (licence). |
| DroidStar, BlueDV | Yes | DroidStar via TestFlight | Digital voice reflectors (licence). |
| SDR++, RF Analyzer, SDR Driver | Yes (USB-OTG) | No | Receive-only monitoring. |
| Termux | Yes | No | Linux tools and scripts on Android without root. |

### 6.2 Proposed MishMesh apps

- **MishMesh Phone (Android, priority):** one app with three switchable modes.
  - *Spot mode:* opens a local hotspot (`LocalOnlyHotspot` or system hotspot), shows a QR code to join, runs the captive page, local chat and the island map, embeds or links Kiwix content.
  - *Gate mode:* connects to a Meshtastic, MeshCore or RNode radio over BLE/USB and forwards messages to the MishMesh island over Wi-Fi (the Meshtastic ↔ MeshCore bridge on a phone).
  - *Box-leaf mode:* configures a stock router with the MishMesh router drivers, joins Yggdrasil, reports the node to the map, keeps the identity key in the Android Keystore (hardware-backed on most phones since about 2018).
  - Common: battery guard (charge limit, temperature alarm), auto-restart, "kiosk" screen with status, no Google account needed, F-Droid build.
- **MishMesh Client (iOS and Android):** chat, map and alerts for people inside an island, plus a controller for a LoRa radio over BLE. No node functions on iOS.
- **MishMesh image for postmarketOS:** the same MishMesh agent as on Box, packaged for the best-supported phones (start with 5 to 10 models).
- **Phone driver database:** like the router driver database, a community list of models with: bootloader unlockable, postmarketOS tier, hotspot without SIM, USB-OTG, BLE version, charge-limit support.

## 7. Limits and risks

| Risk | What to do |
|---|---|
| Battery swelling when plugged in 24/7 | Use a charge limit (Pixel "Limit to 80%" since Android 15 QPR1, adjustable limits on newer OnePlus and others), or a smart plug that cycles power; keep the phone cool and in a non-flammable box; replace swollen batteries at once. |
| No security updates | Factory reset, no personal accounts, MishMesh app only, all traffic end-to-end encrypted by MishMesh; treat the phone as untrusted transport. |
| Android kills background apps | Foreground service, battery optimisation off, per-vendor guides; Briar's move to maintenance mode in 2026 shows this is a real cost. |
| Ownership and locks | Accept only phones the user owns; Google/Apple activation lock and operator SIM locks must be removed by the owner; wipe data before reuse. |
| Radio law | Wi-Fi and LoRa within EIRP and duty-cycle limits; amateur gateways only by licensed operators, no encryption on amateur bands; PMR446 must not be connected to networks in most countries. |
| Heat and fire | Do not leave phones in direct sun behind glass; temperature alarm in the app. |
| Support load | Thousands of models: support only a tested list (driver database) and let the community add more. |

## 8. Estimate: unused phones worldwide and how many MishMesh could use

### 8.1 Anchors (DATA)

- GSMA: "over 5 billion" dormant phones in drawers (June 2023); 5 to 10 billion "pre-loved" phones (consumer survey, 26 countries, December 2024); about 10 billion dormant phones (GSMA factsheet, 2025).
- WEEE Forum: 5.3 billion phones discarded in 2022 out of about 16 billion owned.
- IDC: 1.26 billion smartphones shipped in 2025 (new units only).
- GSMA Mobile Economy 2026: 5.8 billion unique mobile subscribers (about 70% of people).
- StatCounter mid-2026: Android about 68 to 69%, iOS about 31% of mobile usage.
- postmarketOS: about 723 device models supported (February 2026), release 26.06.

### 8.2 Model (EST)

Usable phones = dormant phones × smartphone share × still working or easily revived × modern enough for current apps (about 2017 or newer: Android 8+, iPhone 8 / iOS 16+).

| Step | Low | Central | High | Basis |
|---|---|---|---|---|
| Dormant phones worldwide | 5.0 bn | 7.0 bn | 10.0 bn | GSMA (DATA range) |
| × smartphones (not feature phones) | 50% | 60% | 70% | EST |
| × works or revives with a new battery/charger | 40% | 55% | 70% | EST |
| × new enough for current apps | 35% | 45% | 55% | EST |
| **= usable old smartphones** | **0.35 bn** | **1.04 bn** | **2.70 bn** | EST |
| of which Android (75%) | 0.26 bn | 0.78 bn | 2.0 bn | EST, older pool leans Android |
| of which iPhone (25%) | 0.09 bn | 0.26 bn | 0.7 bn | EST |

### 8.3 By MishMesh role (central case, EST)

| Role | Who can do it | Units |
|---|---|---|
| Phone Gate (BLE controller of a LoRa radio) | All usable smartphones | ~1.0 bn |
| USB-OTG station (SDR, TNC, USB LoRa, USB Ethernet) | ~90% of usable Android | ~0.70 bn |
| Phone Spot (local hotspot, no SIM) | ~80% of usable Android | ~0.62 bn |
| Phone Box leaf (stock Android) | Same as Phone Spot | ~0.62 bn |
| Full Linux node (postmarketOS / root with mesh) | ~2 to 5% of usable Android | ~15 to 40 M |

### 8.4 Compared with routers

| | Unused routers (2026-11-27 study) | Unused phones (this study) |
|---|---|---|
| Pool usable for MishMesh | ~520 M working units (230 M to 980 M) | ~1.04 bn smartphones (0.35 to 2.7 bn) |
| Works without flashing | ~93% as offline access point | ~80% of Android as local hotspot; 100% as radio controller |
| Can do the mesh itself | ~13% flashable | ~2 to 5% can run full Linux |
| Built-in battery | No | Yes |
| Best MishMesh role | Spot (coverage) | Gate (radio controller), Spot, Box leaf |

Routers and phones complement each other: the router gives better Wi-Fi coverage, the phone gives the brain, the battery and the link to LoRa and radio. **A stock router plus an old Android phone can replace the router plus Raspberry Pi pair for leaf nodes.**

### 8.5 What it means for one city (EST)

About 1.04 bn usable phones / 8.2 bn people ≈ 0.13 usable old smartphones per person. A city of 650,000 people (Wrocław size) has about 80,000 usable old smartphones. If 1% of them join, that is about 800 Phone Gates and Spots, enough for a dense pilot island network.

### 8.6 Biggest uncertainties

1. The dormant total itself (GSMA range 5 to 10 billion is a factor of 2).
2. Share that still powers on: lithium batteries degrade in drawers; no survey counts working units.
3. Share of feature phones in the dormant pool by region.
4. Hotspot-without-SIM support by vendor and operator build: not documented anywhere; needs the phone driver database.
5. Willingness to give a phone to the network (privacy fear is the main reason people keep old phones, per recent surveys); a trusted wipe-and-setup service is needed.

## 9. Recommended next steps

1. Add the "phone" roles (Phone Gate, Phone Spot, Phone Box leaf) to the MishMesh node-role list as working names.
2. Pilot kit: 5 old Android phones + 5 Heltec/LilyGO LoRa boards in windows, Meshtastic and MeshCore, one island in the pilot city. Measure battery temperature, uptime and range for 30 days.
3. Prototype "MishMesh Phone" Android app: Gate mode first (BLE to LoRa and forwarding to the island), then Spot mode.
4. Start the phone driver database (10 most common models in the pilot country first).
5. Test postmarketOS on 2 to 3 well-supported phones as full Box.
6. Phone collection drive with a data-wipe guarantee (schools, municipalities), together with the router collection.

## 10. Sources

- Project research notes on mishmesh.netlify.app (2022).
- GSMA: [5 billion dormant phones (2023)](https://www.gsma.com/newsroom/press-release/mobile-industry-eyes-five-billion-dormant-phones-sitting-in-desk-drawers-for-reuse-or-recycling/), [consumer survey, 5 to 10 billion (Dec 2024)](https://www.gsma.com/newsroom/press-release/millions-of-mobiles-poised-for-second-lives-this-christmas-as-a-third-of-consumers-recycle-phones-within-the-family), [Mobile Device Circularity Factsheet](https://www.gsma.com/solutions-and-impact/connectivity-for-good/external-affairs/wp-content/uploads/2026/06/Mobile-Device-Circularity-Factsheet.pdf), [The Mobile Economy 2026](https://www.gsma.com/solutions-and-impact/connectivity-for-good/mobile-economy/wp-content/uploads/2026/02/The-Mobile-Economy-2026.pdf).
- WEEE Forum via [World Economic Forum (2022)](https://www.weforum.org/stories/2022/10/global-phone-technology-waste/).
- IDC: [2025 smartphone shipments, 1.26 billion](https://www.idc.com/resource-center/press-releases/q425mobilephonetop5/).
- StatCounter: [mobile OS market share](https://gs.statcounter.com/os-market-share/mobile/worldwide).
- Apps: [Meshtastic Android releases](https://github.com/meshtastic/Meshtastic-Android/releases), [Meshtastic iOS](https://apps.apple.com/us/app/meshtastic/id1586432531), [MeshCore iOS](https://apps.apple.com/us/app/meshcore/id6742354151), [ArcScope](https://play.google.com/store/apps/details?id=de.arcan.arcscope), [Sideband](https://github.com/markqvist/Sideband), [Columba](https://github.com/torlando-tech/columba), [Yggdrasil on F-Droid](https://f-droid.org/en/packages/eu.neilalexander.yggdrasil/), [Kiwix Android](https://github.com/kiwix/kiwix-android), [Briar on F-Droid](https://f-droid.org/en/packages/org.briarproject.briar.android/), [Briar maintenance mode (AlternativeTo, July 2026)](https://alternativeto.net/news/2026/7/secure-messaging-app-briar-enters-maintenance-mode-will-only-receive-bug-and-security-fixes/), [bitchat on the App Store (9to5Mac)](https://9to5mac.com/2025/07/28/bitchat-mesh-jack-dorseys-bluetooth-messaging-app-debuts-on-the-app-store/), [APRSdroid](https://aprsdroid.org), [DroidStar](https://github.com/nostar/DroidStar), [BlueDV Android](https://www.pa7lim.nl/bluedv-android), [SDR++ Android pre-release](https://www.rtl-sdr.com/?p=55131).
- [postmarketOS (Wikipedia)](https://en.wikipedia.org/wiki/PostmarketOS); [Apple: Personal Hotspot](https://support.apple.com/111785); [Pixel 80% charge limit (9to5Google)](https://9to5google.com/2025/06/11/android-16-pixel-battery-health-2/); [data-security worries about old devices (Fortune, 2026)](https://fortune.com/2026/06/21/old-electronics-junk-drawer-data-security-anxiety-survey/).
- Earlier MishMesh work: "MishMesh – Unused Wi-Fi routers worldwide: estimate (2026-11-27)", "MishMesh – Architecture and node hierarchy", "MishMesh – Reticulum: analysis and core network architecture".
