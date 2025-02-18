# 🎮 3 en Raya MOP  

**3 en Raya MOP** es una versión electrónica del clásico juego **Tres en Raya**, que incorpora **LEDs RGB, una pantalla TFT, botones físicos y sonido**. Dos jugadores pueden enfrentarse, y el sistema **gestiona automáticamente los turnos y la puntuación**, mostrando los resultados en una pantalla y proporcionando retroalimentación con luces y sonido.

---

## 📌 Características  

✔️ **Pantalla TFT ST7789** para mostrar la puntuación y el estado del juego.  
✔️ **72 LEDs RGB** controlados con `FastLED`, para iluminar el tablero y resaltar las jugadas.  
✔️ **Buzzer** que emite sonidos al presionar botones y al detectar un ganador.  
✔️ **9 botones físicos** conectados al microcontrolador para interactuar con el juego.  
✔️ **Expansor de pines MCP23X17** para manejar más entradas/salidas sin ocupar todos los pines de Arduino.  
✔️ **Sistema automático de turnos** y detección de victorias.  

---

## 🛠️ Componentes y Tecnologías Utilizadas  

### 🔌 **Hardware**  
- **Microcontrolador:** ATmega328P con Bootloader.  
- **Pantalla:** TFT ST7789 (SPI).  
- **Buzzer:** PC Mount Piezo Buzzer, emite sonidos en cada jugada y al ganar.  
- **Botones físicos:** 9 botones para las casillas del Tres en Raya.  
- **LEDs RGB:** 72 LEDs WS2812B controlados con `FastLED`.  
- **Expansor de pines:** MCP23X17 (permite controlar más botones y LEDs).  
- **PCB personalizada:** Fabricada con la máquina **LPKF**.  

### 💻 **Software y Librerías**  
- **Arduino IDE**  
- **Librerías utilizadas:**  
  - `FastLED.h` (control de LEDs RGB)  
  - `Adafruit_GFX.h` (gráficos en la pantalla)  
  - `Adafruit_ST7789.h` (control de la pantalla TFT)  
  - `Adafruit_MCP23X17.h` (control del expansor de pines)  
  - `SPI.h` (comunicación con la pantalla TFT)  
  - `Wire.h` (comunicación I2C con el MCP23X17)  

---

## 📋 Lista de Materiales

| Cantidad | Descripción |
|----------|------------|
| 1 | ATmega328P with Bootloader |
| 1 | 16MHz Oscillator Crystal |
| 2 | Condensadores cerámicos de 22pF |
| 2 | Condensadores electrolíticos de 10 µF |
| 1 | Resistencia de 220 Ω |
| 1 | Resistencia de 10 kΩ |
| 3 | Resistencias de 4.7 kΩ |
| 1 | Extensor de E/S I2C de 16 bits |
| 1 | Regulador de voltaje 7805 de 5 V |
| 1 | LED rojo redondo de 3 mm |
| 10 | LED RGB WS2812B de 5 mm |
| 1 | Diodo 1N4004 |
| 1 | SPST PCB Mount Tactile Switch Square |
| 1 | 9V Battery Clip to 2.1mm Barrel Connector |
| 1 | Batería de 9V |
| 2 | 28-pin IC Sockets |
| 1 | 2.1 DC Breadboard Barrel Jack Adapter |
| 1 | 3.5mm Micro SPST Tactile Switch |
| 1 | FTDI USB to Serial Converter |
| 6 | SPST PCB Mount Tactile Switch Square (9 en total requeridos) |
| 9 | Resistencias de 10kΩ (10 en total requeridas) |
| 4 | M3 x 4mm Threaded Brass Inserts |
| 4 | M3 x 10mm PCB Standoffs |
| 8 | M3 x 10mm/5mm Screws |
| 2 | 7cm x 9cm Prototyping PerfBoards |
| 1 | PC Mount Piezo Buzzer |
| - | Hookup Wire |
| 1 | Linker Sound Sensor for Arduino |
| 2 | Módulo de pantalla OLED |

---

## ⚙️ Instalación y Configuración  

### 1️⃣ Descargar el código  
```bash
git clone https://github.com/usuario/3-en-raya-MOP.git
cd 3-en-raya-MOP
