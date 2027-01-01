<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="Smart Solar Panel: follows the sun by sensing its light.">
</p>

<h1 align="center">Smart Solar Panel</h1>

<p align="center">
  <strong>A small solar panel that turns to face the light.</strong><br>
  An Arduino, two light sensors and one motor.
</p>

<p align="center">
  <a href="#see-it-working"><img src="https://img.shields.io/badge/Demo_video-475569?style=for-the-badge" alt="Demo video"></a>
  <a href="https://santiwari07.github.io/projects/smart-solar-panel/"><img src="https://img.shields.io/badge/Project_page-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Project page"></a>
</p>

A fixed panel faces the sun for only part of the day. Ours asks a simple question ten times a second: is it brighter on the left or on the right?

<table>
  <tr>
    <td width="42%" valign="top"><img src="docs/images/panel.webp" alt="The finished model: a small solar panel on a wooden arm over a box with the Arduino"></td>
    <td width="58%" valign="top"><strong>How it follows the light</strong><br><br>
    1. Two light sensors sit on either side of the panel.<br><br>
    2. The Arduino compares them.<br><br>
    3. If they differ by more than 100, the motor turns one degree towards the brighter side.<br><br>
    4. Nearly equal? It stays still, so it does not shake.</td>
  </tr>
</table>

## See it working

https://github.com/user-attachments/assets/ccc5c155-cfa2-4b1a-bda5-830c56fd95cc

## The circuit

<p align="center">
  <img src="docs/images/circuit.webp" width="82%" alt="Tinkercad circuit: solar panel, Arduino Uno, breadboard, two light sensors, one servo and three batteries">
</p>

| Part | Count |
|---|---:|
| Arduino Uno | 1 |
| Light sensor (LDR) | 2 |
| SG90 servo motor | 1 |
| 220 Ω resistor | 3 |
| 1 µF capacitor | 1 |
| Red LED | 1 |
| 1.5 V AA battery | 3 |

<details>
<summary><strong>Schematic</strong></summary>

<br>

<p align="center">
  <img src="docs/images/schematic.webp" width="100%" alt="Schematic of the smart solar panel">
</p>

</details>

The code is one file: [`IIDTL_Code.ino`](IIDTL_Code.ino).

## Good to know

- It turns left and right only. It does not tilt up and down.
- There are no measurements here of how much extra power it collects.

## Made by

Sanskar Tiwari, Siddhant Patil, Rohan Tatar, Pranav Oswal, Suyash Pekhale and Satyam Soni.

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari, Siddhant Patil, Rohan Tatar, Pranav Oswal, Suyash Pekhale and Satyam Soni. All rights reserved. You may view this project, but you need our written permission to use any part of it. See [LICENSE](LICENSE).

<p align="center"><sub><b>Smart Solar Panel</b> · <a href="https://santiwari07.github.io">More projects by Sanskar Tiwari</a></sub></p>
