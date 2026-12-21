# BluePill PCB Design

Custom PCB Design using Altium Designer

## 📌 Project Overview

This project presents a custom-designed PCB based on the BluePill microcontroller platform.

The PCB is designed using Altium Designer and provides dedicated connections for an OLED display and a GY-87 sensor module.

The design features a modular hardware architecture using pin headers, allowing external modules to be easily installed and removed.

## 🖥️ PCB Design

### 3D PCB View
![PCB 3D View](Images/PCB-3D.png)
### PCB Layout
![PCB Layout](Images/PCB-Layout.png)


## 🔧 Hardware Components

| Component    | Description                               |
| ------------ | ----------------------------------------- |
| BluePill     | Main microcontroller board                |
| OLED Display | 0.96-inch, 128×64 monochrome graphic OLED |
| GY-87        | 10-DOF sensor module                      |

## 🔌 Communication Interfaces

- I2C interface for OLED display
- I2C interface for GY-87 sensor module

## 🧩 Modular Design

The OLED display and GY-87 sensor module are connected to the main PCB through dedicated pin headers.

This modular design provides:

- Easy installation and removal
- Convenient module replacement
- Flexible hardware configuration
- No need to solder the modules directly to the main PCB

## 🛠️ Design Tools

- Altium Designer

## 📁 Project Files

- `Bluepill.PrjPcb` – Main Altium project
- `BluePill.PcbDoc` – PCB layout
- `BLUEPILL.SchDoc` – Circuit schematic

## 👨‍💻 Author

**Ehsan**

Electronics & PCB Design

---

⭐ If you find this project interesting, feel free to explore the design!
