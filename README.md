# Versailles 1789

**Work in progress. This repository only presents the project: the game is not playable and no source code or data is published here.**

A first-person exploration of the Palace and Gardens of Versailles in summer 1789, at real scale (1 unit = 1 metre), built for the browser with Three.js.

![The Hall of Mirrors, with courtiers](docs/img/galerie-des-glaces.jpg)

<table>
<tr>
<td width="50%"><img src="docs/img/facade-jardins.jpg" alt="The garden front of the palace from the Water Parterre"></td>
<td width="50%"><img src="docs/img/salon-d-apollon.jpg" alt="The Salon d'Apollon and the throne"></td>
</tr>
<tr>
<td>The garden front, seen from the Water Parterre. Buildings and terrain come from IGN and OpenStreetMap data.</td>
<td>The Salon d'Apollon and the throne. Ceiling photo by Salix (CC BY 2.5, Wikimedia Commons); portraits are public domain.</td>
</tr>
</table>

![Views of the Trianons, the Queen's Hamlet and the Royal Chapel](docs/img/overview.jpg)

Screenshots are from a development build (September to October 2026).

## Approach

- **Measured, not drawn.** Footprints, basins, relief and stairs come from IGN (LiDAR HD, BD TOPO, BD ORTHO) and OpenStreetMap surveys, processed by an offline build pipeline.
- **Checked with numbers.** Each construction phase is verified by scripts that count and measure what was built.
- **Built to target 60 fps.** Pixel density adapts to frame time; the datasets are prepared offline and compressed.

## Credits

IGN: LiDAR HD, BD TOPO, BD ORTHO, Licence Ouverte 2.0. Map data © OpenStreetMap contributors, ODbL. Interior images from Wikimedia Commons (public domain, CC0, CC BY, CC BY-SA). Sculpture scans from Three D Scans. Ground textures and photoscanned objects from ambientCG and Poly Haven (CC0). Characters use MakeHuman assets (CC0), plus a round hat by culturalibre and a hairstyle by Elvaerwyn (CC BY 4.0).

Screenshots © 2026 Justin Gaillard, all rights reserved, except third-party material credited above.
