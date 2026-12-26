# Poly Molly: free low-poly 3D models for games

**3,392 free low-poly 3D models, 57 packs and 518 rigged characters**, made at real-world scale for Godot, Unity, Blender and three.js. Commercial use included, no credit required.

[Browse the library](https://polymolly.dev/library?ref=github-catalog) · [Packs](#packs) · [Models by type](#models-by-type) · [Characters](characters.md) · [Use it with AI](#use-it-with-your-ai-assistant) · [License](#license-in-short)

**Newest packs**

<table>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/hotel-resort?ref=github-catalog"><img src="covers/hotel-resort.jpg" width="250" alt="Hotel &amp; Resort Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/hotel-resort?ref=github-catalog"><b>Hotel &amp; Resort Pack</b></a><br><sub><a href="packs/hotel-resort.md">64 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/world-war-ii-front?ref=github-catalog"><img src="covers/world-war-ii-front.jpg" width="250" alt="World War II Front Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/world-war-ii-front?ref=github-catalog"><b>World War II Front Pack</b></a><br><sub><a href="packs/world-war-ii-front.md">64 parts · 15 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/japanese-back-street?ref=github-catalog"><img src="covers/japanese-back-street.jpg" width="250" alt="Japanese Back Street Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/japanese-back-street?ref=github-catalog"><b>Japanese Back Street Pack</b></a><br><sub><a href="packs/japanese-back-street.md">61 parts · 18 characters</a></sub></td>
</tr>
</table>

This repository is the index of [polymolly.dev](https://polymolly.dev/?ref=github-catalog): pages, not files. Every entry opens its page, where you turn the model in 3D, change it in the editor and download it. GLB and USDZ need no account; FBX, OBJ and the Godot and Unity packages need a free one. An optional HD edition is part of [Pro](https://polymolly.dev/pricing?ref=github-catalog).

## Use it with your AI assistant

**In a coding agent**, connect the Poly Molly MCP server. It searches the live catalog and returns download links, and it works without an account:

```sh
claude mcp add --transport http polymolly https://polymolly.dev/mcp
codex mcp add polymolly --url https://polymolly.dev/mcp
```

Then ask, for example: *"Find a low-poly market stall under 2,000 triangles in Poly Molly and add it to my Godot project."* Cursor and other clients: [setup](https://polymolly.dev/agents?ref=github-catalog).

**In a chat**, attach [`catalog.txt`](catalog.txt) and say what you are making: *"I'm making a cozy farm game. From this list, pick 20 models and 2 packs that fit, with their pages."* It has one line for every model page (3,392 models on 2,435 pages) and every character, grouped by pack.

**In a script**, read [`catalog.json`](catalog.json): every model, pack and character with its description, page and picture; models also have their tags and triangle count. It is too long for a chat.

## Packs

A picture or a name opens the pack on polymolly.dev. The line below it opens the pack's list here, with a picture of every part.

<table>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/internet-cafe-2000s?ref=github-catalog"><img src="covers/internet-cafe-2000s.jpg" width="250" alt="2000s Internet Cafe Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/internet-cafe-2000s?ref=github-catalog"><b>2000s Internet Cafe Pack</b></a><br><sub><a href="packs/internet-cafe-2000s.md">61 parts · 9 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/disco-club-70s?ref=github-catalog"><img src="covers/disco-club-70s.jpg" width="250" alt="70s Disco Club Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/disco-club-70s?ref=github-catalog"><b>70s Disco Club Pack</b></a><br><sub><a href="packs/disco-club-70s.md">61 parts · 17 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/nineties-office?ref=github-catalog"><img src="covers/nineties-office.jpg" width="250" alt="90s Office Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/nineties-office?ref=github-catalog"><b>90s Office Pack</b></a><br><sub><a href="packs/nineties-office.md">64 parts · 11 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/airport?ref=github-catalog"><img src="covers/airport.jpg" width="250" alt="Airport Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/airport?ref=github-catalog"><b>Airport Pack</b></a><br><sub><a href="packs/airport.md">63 parts · 9 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/ancient-egypt?ref=github-catalog"><img src="covers/ancient-egypt.jpg" width="250" alt="Ancient Egypt Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/ancient-egypt?ref=github-catalog"><b>Ancient Egypt Pack</b></a><br><sub><a href="packs/ancient-egypt.md">64 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/ancient-rome?ref=github-catalog"><img src="covers/ancient-rome.jpg" width="250" alt="Ancient Rome Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/ancient-rome?ref=github-catalog"><b>Ancient Rome Pack</b></a><br><sub><a href="packs/ancient-rome.md">67 parts · 17 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/cafe-bakery?ref=github-catalog"><img src="covers/cafe-bakery.jpg" width="250" alt="Cafe Bakery Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/cafe-bakery?ref=github-catalog"><b>Cafe Bakery Pack</b></a><br><sub><a href="packs/cafe-bakery.md">27 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/castle-siege?ref=github-catalog"><img src="covers/castle-siege.jpg" width="250" alt="Castle &amp; Siege Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/castle-siege?ref=github-catalog"><b>Castle &amp; Siege Pack</b></a><br><sub><a href="packs/castle-siege.md">60 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/christmas-market?ref=github-catalog"><img src="covers/christmas-market.jpg" width="250" alt="Christmas Market Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/christmas-market?ref=github-catalog"><b>Christmas Market Pack</b></a><br><sub><a href="packs/christmas-market.md">62 parts · 20 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/city-prison?ref=github-catalog"><img src="covers/city-prison.jpg" width="250" alt="City Prison Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/city-prison?ref=github-catalog"><b>City Prison Pack</b></a><br><sub><a href="packs/city-prison.md">104 parts · 14 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/city-street?ref=github-catalog"><img src="covers/city-street.jpg" width="250" alt="City Street Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/city-street?ref=github-catalog"><b>City Street Pack</b></a><br><sub><a href="packs/city-street.md">28 parts · 8 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/clinic-ward?ref=github-catalog"><img src="covers/clinic-ward.jpg" width="250" alt="Clinic Ward Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/clinic-ward?ref=github-catalog"><b>Clinic Ward Pack</b></a><br><sub><a href="packs/clinic-ward.md">18 parts · 7 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/construction-site?ref=github-catalog"><img src="covers/construction-site.jpg" width="250" alt="Construction Site Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/construction-site?ref=github-catalog"><b>Construction Site Pack</b></a><br><sub><a href="packs/construction-site.md">28 parts · 4 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/conveyor-works?ref=github-catalog"><img src="covers/conveyor-works.jpg" width="250" alt="Conveyor Works Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/conveyor-works?ref=github-catalog"><b>Conveyor Works Pack</b></a><br><sub><a href="packs/conveyor-works.md">16 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/corner-shop?ref=github-catalog"><img src="covers/corner-shop.jpg" width="250" alt="Corner Shop Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/corner-shop?ref=github-catalog"><b>Corner Shop Pack</b></a><br><sub><a href="packs/corner-shop.md">12 parts · 1 character</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/cozy-home?ref=github-catalog"><img src="covers/cozy-home.jpg" width="250" alt="Cozy Home Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/cozy-home?ref=github-catalog"><b>Cozy Home Pack</b></a><br><sub><a href="packs/cozy-home.md">121 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/dungeon?ref=github-catalog"><img src="covers/dungeon.jpg" width="250" alt="Dungeon Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/dungeon?ref=github-catalog"><b>Dungeon Pack</b></a><br><sub><a href="packs/dungeon.md">30 parts · 7 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/fairground?ref=github-catalog"><img src="covers/fairground.jpg" width="250" alt="Fairground Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/fairground?ref=github-catalog"><b>Fairground Pack</b></a><br><sub><a href="packs/fairground.md">30 parts · 9 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/fantasy-tavern?ref=github-catalog"><img src="covers/fantasy-tavern.jpg" width="250" alt="Fantasy Tavern Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/fantasy-tavern?ref=github-catalog"><b>Fantasy Tavern Pack</b></a><br><sub><a href="packs/fantasy-tavern.md">16 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/farmstead?ref=github-catalog"><img src="covers/farmstead.jpg" width="250" alt="Farmstead Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/farmstead?ref=github-catalog"><b>Farmstead Pack</b></a><br><sub><a href="packs/farmstead.md">35 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/fire-station?ref=github-catalog"><img src="covers/fire-station.jpg" width="250" alt="Fire Station Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/fire-station?ref=github-catalog"><b>Fire Station Pack</b></a><br><sub><a href="packs/fire-station.md">27 parts · 2 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/freight-yard?ref=github-catalog"><img src="covers/freight-yard.jpg" width="250" alt="Freight Yard Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/freight-yard?ref=github-catalog"><b>Freight Yard Pack</b></a><br><sub><a href="packs/freight-yard.md">16 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/gas-station-diner?ref=github-catalog"><img src="covers/gas-station-diner.jpg" width="250" alt="Gas Station &amp; Diner Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/gas-station-diner?ref=github-catalog"><b>Gas Station &amp; Diner Pack</b></a><br><sub><a href="packs/gas-station-diner.md">30 parts · 6 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/grand-library?ref=github-catalog"><img src="covers/grand-library.jpg" width="250" alt="Grand Library Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/grand-library?ref=github-catalog"><b>Grand Library Pack</b></a><br><sub><a href="packs/grand-library.md">30 parts · 9 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/ground-cover?ref=github-catalog"><img src="covers/ground-cover.jpg" width="250" alt="Ground Cover Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/ground-cover?ref=github-catalog"><b>Ground Cover Pack</b></a><br><sub><a href="packs/ground-cover.md">8 parts</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/guitar-shop?ref=github-catalog"><img src="covers/guitar-shop.jpg" width="250" alt="Guitar Shop Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/guitar-shop?ref=github-catalog"><b>Guitar Shop Pack</b></a><br><sub><a href="packs/guitar-shop.md">31 parts · 11 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/gym-sports?ref=github-catalog"><img src="covers/gym-sports.jpg" width="250" alt="Gym &amp; Sports Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/gym-sports?ref=github-catalog"><b>Gym &amp; Sports Pack</b></a><br><sub><a href="packs/gym-sports.md">30 parts · 8 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/harbor?ref=github-catalog"><img src="covers/harbor.jpg" width="250" alt="Harbor Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/harbor?ref=github-catalog"><b>Harbor Pack</b></a><br><sub><a href="packs/harbor.md">38 parts · 8 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/haunted-manor?ref=github-catalog"><img src="covers/haunted-manor.jpg" width="250" alt="Haunted Manor Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/haunted-manor?ref=github-catalog"><b>Haunted Manor Pack</b></a><br><sub><a href="packs/haunted-manor.md">38 parts · 13 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/hospital?ref=github-catalog"><img src="covers/hospital.jpg" width="250" alt="Hospital Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/hospital?ref=github-catalog"><b>Hospital Pack</b></a><br><sub><a href="packs/hospital.md">31 parts · 12 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/hotel-resort?ref=github-catalog"><img src="covers/hotel-resort.jpg" width="250" alt="Hotel &amp; Resort Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/hotel-resort?ref=github-catalog"><b>Hotel &amp; Resort Pack</b></a><br><sub><a href="packs/hotel-resort.md">64 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/japanese-back-street?ref=github-catalog"><img src="covers/japanese-back-street.jpg" width="250" alt="Japanese Back Street Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/japanese-back-street?ref=github-catalog"><b>Japanese Back Street Pack</b></a><br><sub><a href="packs/japanese-back-street.md">61 parts · 18 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/medieval-village?ref=github-catalog"><img src="covers/medieval-village.jpg" width="250" alt="Medieval Village Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/medieval-village?ref=github-catalog"><b>Medieval Village Pack</b></a><br><sub><a href="packs/medieval-village.md">30 parts · 18 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/military-outpost?ref=github-catalog"><img src="covers/military-outpost.jpg" width="250" alt="Military Outpost Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/military-outpost?ref=github-catalog"><b>Military Outpost Pack</b></a><br><sub><a href="packs/military-outpost.md">44 parts · 12 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/modular-building?ref=github-catalog"><img src="covers/modular-building.jpg" width="250" alt="Modular Building Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/modular-building?ref=github-catalog"><b>Modular Building Pack</b></a><br><sub><a href="packs/modular-building.md">111 parts</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/office-floor?ref=github-catalog"><img src="covers/office-floor.jpg" width="250" alt="Office Floor Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/office-floor?ref=github-catalog"><b>Office Floor Pack</b></a><br><sub><a href="packs/office-floor.md">18 parts · 1 character</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/offshore-oil-rig-refinery?ref=github-catalog"><img src="covers/offshore-oil-rig-refinery.jpg" width="250" alt="Offshore Oil Rig &amp; Refinery Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/offshore-oil-rig-refinery?ref=github-catalog"><b>Offshore Oil Rig &amp; Refinery Pack</b></a><br><sub><a href="packs/offshore-oil-rig-refinery.md">51 parts · 11 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/pirate-cove?ref=github-catalog"><img src="covers/pirate-cove.jpg" width="250" alt="Pirate Cove Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/pirate-cove?ref=github-catalog"><b>Pirate Cove Pack</b></a><br><sub><a href="packs/pirate-cove.md">39 parts · 13 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/police-station?ref=github-catalog"><img src="covers/police-station.jpg" width="250" alt="Police Station Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/police-station?ref=github-catalog"><b>Police Station Pack</b></a><br><sub><a href="packs/police-station.md">27 parts · 7 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/post-apocalyptic-wasteland?ref=github-catalog"><img src="covers/post-apocalyptic-wasteland.jpg" width="250" alt="Post-Apocalyptic Wasteland Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/post-apocalyptic-wasteland?ref=github-catalog"><b>Post-Apocalyptic Wasteland Pack</b></a><br><sub><a href="packs/post-apocalyptic-wasteland.md">40 parts · 12 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/racing-circuit?ref=github-catalog"><img src="covers/racing-circuit.jpg" width="250" alt="Racing Circuit &amp; Pit Lane Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/racing-circuit?ref=github-catalog"><b>Racing Circuit &amp; Pit Lane Pack</b></a><br><sub><a href="packs/racing-circuit.md">62 parts · 13 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/railway-station?ref=github-catalog"><img src="covers/railway-station.jpg" width="250" alt="Railway Station Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/railway-station?ref=github-catalog"><b>Railway Station Pack</b></a><br><sub><a href="packs/railway-station.md">12 parts</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/repair-garage?ref=github-catalog"><img src="covers/repair-garage.jpg" width="250" alt="Repair Garage Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/repair-garage?ref=github-catalog"><b>Repair Garage Pack</b></a><br><sub><a href="packs/repair-garage.md">18 parts · 2 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/retro-arcade-80s?ref=github-catalog"><img src="covers/retro-arcade-80s.jpg" width="250" alt="Retro Arcade &amp; 80s Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/retro-arcade-80s?ref=github-catalog"><b>Retro Arcade &amp; 80s Pack</b></a><br><sub><a href="packs/retro-arcade-80s.md">48 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/school-classroom?ref=github-catalog"><img src="covers/school-classroom.jpg" width="250" alt="School Classroom Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/school-classroom?ref=github-catalog"><b>School Classroom Pack</b></a><br><sub><a href="packs/school-classroom.md">24 parts · 3 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/seaside-boardwalk-beach?ref=github-catalog"><img src="covers/seaside-boardwalk-beach.jpg" width="250" alt="Seaside Boardwalk &amp; Beach Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/seaside-boardwalk-beach?ref=github-catalog"><b>Seaside Boardwalk &amp; Beach Pack</b></a><br><sub><a href="packs/seaside-boardwalk-beach.md">65 parts · 17 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/sewers-subway-tunnels?ref=github-catalog"><img src="covers/sewers-subway-tunnels.jpg" width="250" alt="Sewers &amp; Subway Tunnels Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/sewers-subway-tunnels?ref=github-catalog"><b>Sewers &amp; Subway Tunnels Pack</b></a><br><sub><a href="packs/sewers-subway-tunnels.md">61 parts · 12 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/silk-road-bazaar?ref=github-catalog"><img src="covers/silk-road-bazaar.jpg" width="250" alt="Silk Road Bazaar Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/silk-road-bazaar?ref=github-catalog"><b>Silk Road Bazaar Pack</b></a><br><sub><a href="packs/silk-road-bazaar.md">45 parts · 15 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/ski-resort?ref=github-catalog"><img src="covers/ski-resort.jpg" width="250" alt="Ski Resort Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/ski-resort?ref=github-catalog"><b>Ski Resort Pack</b></a><br><sub><a href="packs/ski-resort.md">40 parts · 15 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/space-colony?ref=github-catalog"><img src="covers/space-colony.jpg" width="250" alt="Space Colony Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/space-colony?ref=github-catalog"><b>Space Colony Pack</b></a><br><sub><a href="packs/space-colony.md">30 parts · 11 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/steam-train?ref=github-catalog"><img src="covers/steam-train.jpg" width="250" alt="Steam Train Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/steam-train?ref=github-catalog"><b>Steam Train Pack</b></a><br><sub><a href="packs/steam-train.md">10 parts</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/suburban-neighborhood?ref=github-catalog"><img src="covers/suburban-neighborhood.jpg" width="250" alt="Suburban Neighborhood Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/suburban-neighborhood?ref=github-catalog"><b>Suburban Neighborhood Pack</b></a><br><sub><a href="packs/suburban-neighborhood.md">55 parts · 9 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/supermarket?ref=github-catalog"><img src="covers/supermarket.jpg" width="250" alt="Supermarket Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/supermarket?ref=github-catalog"><b>Supermarket Pack</b></a><br><sub><a href="packs/supermarket.md">28 parts · 6 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/survival-camp?ref=github-catalog"><img src="covers/survival-camp.jpg" width="250" alt="Survival Camp Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/survival-camp?ref=github-catalog"><b>Survival Camp Pack</b></a><br><sub><a href="packs/survival-camp.md">24 parts · 2 characters</a></sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/viking-village?ref=github-catalog"><img src="covers/viking-village.jpg" width="250" alt="Viking Village Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/viking-village?ref=github-catalog"><b>Viking Village Pack</b></a><br><sub><a href="packs/viking-village.md">62 parts · 12 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/wild-west-town?ref=github-catalog"><img src="covers/wild-west-town.jpg" width="250" alt="Wild West Town Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/wild-west-town?ref=github-catalog"><b>Wild West Town Pack</b></a><br><sub><a href="packs/wild-west-town.md">45 parts · 16 characters</a></sub></td>
<td width="33%" valign="top"><a href="https://polymolly.dev/pack/world-war-ii-front?ref=github-catalog"><img src="covers/world-war-ii-front.jpg" width="250" alt="World War II Front Pack, low-poly 3D models"></a><br><a href="https://polymolly.dev/pack/world-war-ii-front?ref=github-catalog"><b>World War II Front Pack</b></a><br><sub><a href="packs/world-war-ii-front.md">64 parts · 15 characters</a></sub></td>
</tr>
</table>

## Models by type

- [Buildings](types/buildings.md) (590)
- [Nature](types/nature.md) (102)
- [Fences & paths](types/fences-paths.md) (262)
- [Props](types/props.md) (2,406)
- [Figures](types/figures.md) (2)
- [Animals](types/animals.md) (29)
- [Mascot](types/mascot.md) (1)

[All 518 characters](characters.md) have their own list. Outside a pack: [Cat](https://polymolly.dev/model/cat?ref=github-catalog), [Cottage](https://polymolly.dev/model/cottage?ref=github-catalog), [Crates & Barrels](https://polymolly.dev/model/crate?ref=github-catalog), [Dog](https://polymolly.dev/model/dog?ref=github-catalog), [Fence](https://polymolly.dev/model/fence?ref=github-catalog), [Molly the Parrot](https://polymolly.dev/model/parrot?ref=github-catalog), [Pig](https://polymolly.dev/model/pig?ref=github-catalog), [Rock](https://polymolly.dev/model/rock?ref=github-catalog), [Stone Watchtower](https://polymolly.dev/model/watchtower?ref=github-catalog), [Tree](https://polymolly.dev/model/tree?ref=github-catalog), [Villager](https://polymolly.dev/model/human?ref=github-catalog).

## License in short

- The models, packs and characters are under the **[Poly Molly Free License](https://polymolly.dev/license)**: use them in games, apps, films and other products, commercial work included, without credit.
- **Not allowed:** bulk downloading, crawling or mirroring the catalog; reselling or re-uploading the files; training or fine-tuning AI or generative 3D models on them; building a competing 3D asset generator or catalog with them.
- You can download up to 100 different files a day on the site without an account and 300 with a free one. The MCP server has its own limits ([Terms](https://polymolly.dev/terms)).
- You may copy this index and link to it: see [LICENSE.md](LICENSE.md).

## Questions and requests

Is a link wrong, or is a model missing? [Open an issue](https://github.com/mertoloco/polymolly-catalog/issues/new/choose) or write to support@polymolly.dev. These files are generated from the site's catalog, so an edit made here would be overwritten.

Last update: 2026-12-26
