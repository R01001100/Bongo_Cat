# 🥁 Bongo Cat (ESP32-C3 + OLED)

A cute and interactive Bongo Cat rhythm game built using an ESP32-C3, an SSD1306 OLED display, and push buttons for bongo hits. This project lets you play along to your own rhythm by tapping the left and right bongos, with adorable cat animations responding to each hit.

---

## 📸 Preview

![Bongo Cat Preview](images/schematic_diagram.png)

---

## 📌 Features

- 🐱 Cute bongo cat animations (resting, left hit, right hit, both hits)
- 🎮 Two-button bongo gameplay (left and right bongos)
- 🖥️ OLED display output (128x64 SSD1306)
- ⚡ Fast response using INPUT_PULLUP buttons
- 🔁 Real-time animation switching

---

## 🛠️ Hardware Components

- ESP32-C3
- SSD1306 OLED Display (I2C, 128x64)
- 2 Push Buttons
- Jumper Wires
- Stripboard (copper strip PCB)
- Breadboard (optional)

---

## 🔌 Circuit Connections

### OLED Display (I2C)

| OLED Pin | ESP32-C3     |
|----------|--------------|
| GND      | GND          |
| VCC      | 5V           |
| SCL      | GPIO9        |
| SDA      | GPIO8        |

### Push Buttons

| Function | 	ESP32-C3 Pin |
|----------|---------------|
| Left Bongo       | GPIO2 |
| Right Bongo      | GPIO3 |

- All buttons are connected to **GND**
- Uses `INPUT_PULLUP` logic:
  - **Pressed = LOW**
  - **Released = HIGH**

---

## 🎮 Controls

| Button | Action |
|--------|--------|
| Left   | Hit left bongo  |
| Right  | Hit right bongo |
| Down   | Hit both bongos |

---

## 📚 Libraries Included

✅ This repository already includes the required **Adafruit libraries**:

- Adafruit SSD1306  
- Adafruit GFX  

---

## 🚀 Getting Started (Super Easy Setup)

1. Build the circuit based on the diagram  
2. Download or clone this repository  
3. Open the project folder in **Arduino IDE**  
4. Install **ESP32 board support** (if not already installed):
   - Go to `File → Preferences`
   - Add `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json` to "Additional Board Manager URLs"
   - Go to `Tools → Board → Boards Manager`
   - Search for `ESP32` and install
5. Select your ESP32-C3 board from `Tools → Board → ESP32 Arduino`
6. Make sure the included libraries are recognized
7. Upload the code

💡 That’s it! No extra library installation needed.

---

## 🧠 How It Works

- OLED displays bongo cat animations stored as bitmap arrays
- `loop()` continuously reads both button states
- Based on which buttons are pressed:
  - **Left only** → `bongo_left` animation
  - **Right only** → `bongo_right` animation
  - **Both pressed** → `bongo_both` animation
  - **None pressed** → `bongo_rest` animation
- Display updates instantly with each button change

---
## 🖼️ Bitmap Animations

The project includes 4 pre-made 128x64 monochrome bitmaps:
- `bongo_rest` - Cat with paws resting
- `bongo_left` - Left paw raised (hitting left bongo)
- `bongo_right` - Right paw raised (hitting right bongo)
- `bongo_both` - Both paws raised (hitting both bongos)

---
## ⚠️ Notes

- Default OLED I2C address: `0x3C`
- Ensure correct wiring (especially I2C pins for your specific ESP32-C3 board)
- The `for(;;);` in `setup()` will halt the program if OLED is not detected
- Buttons use internal pull-ups — no external resistors needed

---
## 🔧 Troubleshooting

| Issue | Solution |
|-------|----------|
| OLED not displaying | Check I2C connections and address (run I2C scanner) |
| Wrong I2C pins | Modify `&Wire` in `Adafruit_SSD1306` constructor or use `Wire.begin(SDA, SCL)` |
| Buttons not responding | Verify wiring — buttons should connect pin to GND when pressed |
| Upload fails | Hold BOOT button while uploading on some ESP32-C3 boards |

---
## 💡 Future Improvements

- Add sound effects (buzzer or piezo speaker) 🎵
- Add LED feedback for each hit 💡
- Create more animation frames for smoother motion
- Add score tracking or combo counter
- Add MIDI output to control actual drum sounds
- Implement different bongo sounds for left/right hits

---
## 📄 License

Open-source for educational and personal use

---
## 🙌 Acknowledgements

Inspired by the viral Bongo Cat meme and built for learning embedded systems and real-time animation on microcontrollers.