# 🎮 3 en Raya MOP  

**3 en Raya MOP** es una versión electrónica del clásico juego **Tres en Raya**, que incorpora **LEDs RGB, una pantalla TFT, botones físicos y sonido**. Dos jugadores pueden enfrentarse, y el sistema **gestiona automáticamente los turnos y la puntuación**, mostrando los resultados en una pantalla y proporcionando retroalimentación con luces y sonido.

---

## 📌 Características  

- **Pantalla TFT ST7789** para mostrar la puntuación y el estado del juego.  
- **72 LEDs RGB** controlados con `FastLED`, para iluminar el tablero y resaltar las jugadas.  
- **Buzzer** que emite sonidos al presionar botones y al detectar un ganador.  
- **9 botones físicos** conectados al microcontrolador para interactuar con el juego.  
- **Expansor de pines MCP23X17** para manejar más entradas/salidas sin ocupar todos los pines de Arduino.  
- **Sistema automático de turnos** y detección de victorias.  

---

## 🤖 ¿Qué es Arduino?  

**Arduino** es una plataforma de desarrollo de hardware y software de código abierto, basada en microcontroladores. Su facilidad de uso permite que tanto principiantes como expertos puedan crear proyectos electrónicos interactivos.

En este proyecto se utiliza un **Arduino** (modelo ATmega328P con Bootloader), que gestiona la pantalla TFT, los botones, los LEDs y el buzzer.

---

## 🏭 Fabricación de la PCB con LPKF  

Para la fabricación de la **PCB (Placa de Circuito Impreso)**, se ha utilizado la **máquina LPKF**, un sistema de **fresado y grabado de PCBs**.

### 🔹 ¿Qué es la LPKF?  
La **LPKF (Laser & Electronics)** es una máquina especializada en la creación de **prototipos de PCB** mediante **fresado mecánico**. Se utiliza para eliminar el cobre sobrante de una placa y dejar solo los caminos eléctricos que interconectan los componentes.

### 🔹 Proceso de fabricación con LPKF:  
1. **Diseño del circuito** en software de PCB como **Eagle, KiCad o Altium**.  
2. **Exportación de archivos Gerber**, que contienen la información de las pistas y perforaciones.  
3. **Carga del diseño en la LPKF**, donde se ajustan la profundidad y velocidad del fresado.  
4. **Fresado de la PCB**, eliminando el cobre innecesario y dejando solo las pistas.  
5. **Perforación** para insertar los componentes electrónicos.  
6. **Soldadura de los componentes** y prueba final.

La LPKF permitió fabricar un prototipo funcional de la placa sin necesidad de enviarlo a una fábrica externa, agilizando el desarrollo.

---

## 🛠️ Componentes y Tecnologías Utilizadas  

### 🔌 **Hardware**  
- **Microcontrolador:** ATmega328P con Bootloader.  
- **Pantalla:** TFT ST7789 (SPI).  
- **Buzzer:** PC Mount Piezo Buzzer, emite sonidos en cada jugada y al ganar.  
- **Botones físicos:** 9 botones para las casillas del Tres en Raya.  
- **LEDs RGB:** 72 LEDs WS2812B controlados con `FastLED`.  
- **Expansor de pines:** MCP23X17 (para controlar más botones y LEDs).  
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

| Cantidad | Descripción                                     |
|----------|-------------------------------------------------|
| 1        | ATmega328P with Bootloader                      |
| 1        | 16MHz Oscillator Crystal                        |
| 2        | Condensadores cerámicos de 22pF                 |
| 2        | Condensadores electrolíticos de 10 µF           |
| 1        | Resistencia de 220 Ω                            |
| 1        | Resistencia de 10 kΩ                            |
| 3        | Resistencias de 4.7 kΩ                          |
| 1        | Extensor de E/S I2C de 16 bits                  |
| 1        | Regulador de voltaje 7805 de 5 V                |
| 1        | LED rojo redondo de 3 mm                        |
| 10       | LED RGB WS2812B de 5 mm                         |
| 1        | Diodo 1N4004                                   |
| 9        | Botones táctiles SPST                           |
| 9        | Resistencias de 10kΩ                            |
| 2        | 28-pin IC Sockets                             |
| 1        | 2.1 DC Breadboard Barrel Jack Adapter         |
| 1        | FTDI USB to Serial Converter                  |
| 4        | M3 x 4mm Threaded Brass Inserts                 |
| 4        | M3 x 10mm PCB Standoffs                         |
| 8        | M3 x 10mm/5mm Screws                            |
| 2        | 7cm x 9cm Prototyping PerfBoards                |
| 1        | Hookup Wire                                   |
| 1        | Linker Sound Sensor for Arduino               |
| 2        | Módulo de pantalla OLED                         |

---

## ⚙️ Instalación y Configuración  

### 1️⃣ Descargar el código  
```bash
git clone https://github.com/usuario/3-en-raya-MOP.git
cd 3-en-raya-MOP
````bash``

### 2️⃣ Abrir los archivos en Arduino IDE

- **3_en_raya_definitivo.ino** → Código principal del juego.

### 3️⃣ Instalar las librerías necesarias

Abre **Arduino IDE** → Ve a **Administrar Librerías** → Instala:
- `FastLED`
- `Adafruit GFX Library`
- `Adafruit ST7789 Library`
- `Adafruit MCP23X17 Library`
- `SPI`
- `Wire`

### 4️⃣ Conectar el hardware

| Componente              | Pin de Arduino                |
|-------------------------|-------------------------------|
| **Pantalla TFT ST7789** | **SCLK → Pin 5**              |
|                         | **MOSI → Pin 4**              |
| **Buzzer**              | **Pin 2**                     |
| **Botones**             | **Pins 4-12**                 |
| **LEDs RGB**            | **Pin 3**                     |

### 5️⃣ Subir el código al microcontrolador

- Seleccionar la placa correcta en el menú de **Arduino IDE**.
- Cargar el archivo **3_en_raya_definitivo.ino**.
- Presionar **"Subir"**.
  
---

### 🎮 Modo de Uso

1. **Encender el dispositivo.**
2. Los jugadores toman turnos presionando los botones correspondientes.
3. La pantalla muestra el estado actual y la puntuación.
4. Los LEDs se iluminan según las jugadas realizadas.
5. El buzzer emite sonidos en cada jugada y cuando hay un ganador.
6. Para reiniciar el juego, se debe apagar y encender el sistema.

---

### 🚀 Mejoras Futuras

- Agregar efectos de sonido más variados.
- Habilitar música de fondo para mayor inmersión.
- Integrar conectividad inalámbrica para una versión en línea del juego.
- Mejorar la interfaz de la pantalla con animaciones dinámicas.

