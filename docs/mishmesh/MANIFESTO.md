# The MishMesh Network Manifesto (MishMesh)

*Draft 0.2 · 2026-11-27, name updated 2026-12-02, message updated 2026-12-12 · [mishmesh.network](https://mishmesh.network) · Licence: CC BY-SA 4.0*

## Why

The internet and mobile networks have become the bloodstream of our lives. Today they are reliable and well built, and MishMesh does not assume they will stop working. What is missing is ownership and privacy: almost every message we send passes through companies that log it, analyse it, set the rules and bill us for it.

We believe **connectivity is a commons**. It should belong to the people who use it, not to whoever runs the servers. In MishMesh there is privacy by design, no company in control, no surveillance and no fee for talking inside the network, and everyone who runs a node is a co-owner.

## What MishMesh Network is

MishMesh Network is an open, grassroots network built by people from what they already own: any unused WiFi router, cheap single-board computers, LoRa modules and two-way radios.

Every MishMesh node broadcasts an `MM-…` hotspot. Anyone who joins it can write, talk and share information with others on the network **privately, free of charge and without an account with any company**. Islands of nodes also work without the internet, so the same network helps in an emergency.

MishMesh does not reinvent everything. **We connect what already exists:** WiFi mesh, Meshtastic, MeshCore, Reticulum and other open LoRa networks, amateur radio, CB and FM, SMS, the internet and messaging apps, into one network with one simple installer.

## What we believe

1. **Owned by its people.** No company, no shareholders, no central server. Every function works locally and the network belongs to those who run it.
2. **Anyone can join.** Any unused router (a spare one, a replaced one, even an old one from a drawer), a Raspberry Pi and a little time are enough to become part of the network.
3. **Openness.** Code, protocols, documentation and the node map are open. Anyone can inspect, improve and replicate them.
4. **Bridges, not walls.** A message from Meshtastic should reach MeshCore, Reticulum, an SMS, a radio or a messenger. We are open to every communication protocol that is open source and still developed, and anyone can add a bridge to another network.
5. **Privacy by design.** We encrypt wherever the law allows. We do not collect data we do not need, we do not track anyone and we do not build profiles.
6. **Honesty about physics.** We tell the truth about range and throughput. Fast locally, slower globally, but something always gets through.
7. **Respect for the law and the spectrum.** We follow the rules of the radio bands, including amateur and CB. We do not interfere with others.
8. **Shared value.** Those who build and maintain the network should benefit in real terms: recognition, services and, in the future, compensation for the documented work of their nodes.
9. **Community before token.** Money can help us grow, but it is not the goal. People and a working network come first.

## How it works (in brief)

1. Take an unused, working WiFi router.
2. Connect a small computer running the MishMesh software to it.
3. The node links to neighbouring nodes (WiFi, LoRa, radio, the internet if available).
4. The router starts broadcasting an `MM-xxxx` hotspot.
5. Anyone in range can use the independent network free of charge: chat, map, local information, gateways to other systems.

## Who we are talking to

- **Radio amateurs**, who have built operator-independent communications for a hundred years.
- The **Meshtastic, MeshCore and Reticulum** communities, and the builders of other open mesh projects (LoRa APRS, MeshCom, Freifunk, Briar, Bitchat and more), who proved that cheap mesh communication works.
- **Community network** builders such as Freifunk and Guifi.net.
- **Municipalities, fire brigades, emergency services and aid organisations**, for whom a network that also works offline is a useful backup.
- **Anyone who values privacy** and wants a network that no company controls.
- **Anyone** with an unused router who wants to do something good.

## How you can help

- Put up a MishMesh node at home, on a roof, at a school or a fire station.
- Test the range and add your node to the map.
- Help with code, documentation, translations, antenna and enclosure design.
- Build a gateway for your technology: Meshtastic, MeshCore, Reticulum, LoRa APRS, MeshCom, DMR, CB, APRS, SMS or any other open, maintained network.
- Tell your community about MishMesh.

## Further principles

- **Everyone owns the network together.** No single company or person owns it, and there is no central server that can be switched off. Your identity is a cryptographic key, not an account with a company.
- **All technologies are equal.** We are not inventing yet another radio. We connect what already works and respect the communities that built it.
- **Open standards.** Protocols are publicly documented so anyone can write their own implementation.
- **Licensed bands in licensed hands.** Gateways into licensed bands are run by licensed operators. Where the law forbids encryption (amateur bands), we say so clearly.
- **Emergency messages first.** When there is an emergency, emergency messages take priority over everything else.
- **Transparency, not promises.** We do not promise profits or rising value of anything. We promise transparent rules.

Want more? Add a LoRa module, a CB or amateur radio interface, or a GSM modem to your node and it becomes a gateway. You can also help us understand the radio law in your country.

## What we do not do

- We do not sell promises. MishMesh is infrastructure, not an investment product.
- We do not build a network for breaking the law or interfering with other spectrum users.
- We do not collect user data for sale and we do not show ads.
- We do not promise anonymity. Traffic between nodes is encrypted, but neighbouring nodes can see that traffic passes through them, and amateur-radio gateways must stay unencrypted by law.

**Connectivity belongs to people. Let's build it together.**

*MishMesh: every router can be a bridge.*
