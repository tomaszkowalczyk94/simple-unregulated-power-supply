# Simple 5V Regulated Power Supply

![Project Showcase](image-4.png)

A simple, custom-built DIY 5V DC power supply. This project converts standard 220V AC mains voltage down to a stable 5V DC output, perfect for powering microcontrollers, LEDs, or small DIY electronics projects. The circuit is assembled on a perfboard and safely housed in a custom 3D-printed enclosure.

## ⚡ How It Works
The circuit uses a classic linear power supply design:
1. **Step-Down:** A transformer drops the 220V AC mains down to 12V AC.
2. **Rectification:** A Graetz bridge (built with four 1N4007 diodes) converts the AC voltage into pulsating DC.
3. **Smoothing:** A 470µF electrolytic capacitor smooths out the voltage ripples.
4. **Regulation:** An L7805 linear voltage regulator steps the voltage down to a clean and stable 5V DC.
5. **Indication:** A yellow LED (with a 220Ω current-limiting resistor) serves as a power-on indicator.

![Circuit Schematic](image-6.png)
*(Circuit diagram of the power supply)*

## 🛠️ Bill of Materials (BOM)
* 1x 220V to 12V AC Step-Down Transformer (2W) - [Link to part](https://pl.aliexpress.com/item/1005008551649109.html)
* 4x 1N4007 Rectifier Diodes (1A, 1000V)
* 1x L7805CV Voltage Regulator (5V output)
* 1x 470µF Electrolytic Capacitor
* 1x 0.2A Glass Fuse (for circuit protection)
* 1x Yellow LED
* 1x 220Ω Resistor
* 1x Perfboard (5x7 cm)
* Wires, solder, and a power cord

## 📦 3D Printed Enclosure
The project includes a custom-designed, fully 3D-printable case featuring ventilation slots to keep the transformer and regulator cool.

**Provided Files:**
* `case.FCStd` - Original FreeCAD project file for easy modifications.
* `case-PartBody.stl` - The main body/base of the enclosure.
* `case-Partwieczko.stl` - The top lid/cover.

![Inside the case](image-5.png)

## 📚 References & Inspiration
This project was built with the help of the following resources:
* [How to Design a Power Supply](https://makingcircuits.com/blog/how-to-design-power-supply-simplest-to/) (Making Circuits Blog)
* [Graetz Bridge Rectifier Explained](https://en.wikipedia.org/wiki/Diode_bridge)
* [YouTube Video Reference](https://youtube.com/watch?time_continue=279&v=S9UgBPRZOXo)

---
*Feel free to use, modify, and improve upon this design!*