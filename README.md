# Smart Cart Monitor

An ESP32-based smart shopping cart system that connects to Wi-Fi and integrates a **Waveshare 1D/2D Barcode Scanner Module**, a **weight sensor** (load cell + HX711), an **LCD display**, and a **local web dashboard** to track cart totals, item counts, expected vs. measured weight, and mismatch alerts in real time.

> **Note on the included code:** The current sketch in this repo uses ESP8266 libraries (`ESP8266WiFi.h`, `ESP8266WebServer.h`) to receive serial cart events from an Arduino Uno. If you are running everything directly on an ESP32, be sure to swap in the ESP32 equivalents (`WiFi.h`, `WebServer.h`) and configure your UART/I2C/HX711 pins accordingly.

---

## Features

- **1D/2D Barcode Scanning:** Reads product barcodes/QR codes using a Waveshare scanner module.
- **Weight Verification (Anti-Theft):** Compares expected cart weight against measured load-cell weight and flags `Weight MISMATCH!` alerts.
- **On-Cart LCD Display:** Shows live item count, total price, weight, and mismatch warnings directly on the cart.
- **Live Wi-Fi Web Dashboard:** Auto-refreshing (`3s`) local web page hosted on port `80` displaying:
  - Grand total (`₹`)
  - Total item quantity
  - Expected weight (`kg`)
  - Last scanned action/item and quantity
  - Persistent itemized list (up to `20` unique items)
  - Rolling log of the last `10` serial event lines
- **Session Reset Support:** Clears totals, mismatch flags, and itemized counts upon receiving a `=== NEW SESSION` event.

---

## Hardware Components

| Component | Description | Notes |
| --- | --- | --- |
| **Microcontroller** | ESP32 Dev Board (or ESP8266 + Arduino Uno) | Connects to Wi-Fi and hosts the web server |
| **Barcode Scanner** | Waveshare 1D/2D Barcode Scanner Module | Configured for UART output (verify TX/RX voltage levels for 3.3V GPIOs) |
| **Weight Sensor** | Load Cell + HX711 Amplifier | Measures actual cart weight for mismatch detection |
| **Display** | 16x2 / 20x4 I2C LCD | Typically address `0x27` or `0x3F` (`SDA` / `SCL`) |

---

<img width="2304" height="1728" alt="image" src="https://github.com/user-attachments/assets/231d0ff7-18c5-406c-8fc7-706c8c3096ef" />


## Setup & Installation

1. **Install the Arduino IDE** and add board support for **ESP32** (or ESP8266 if running the legacy bridge sketch).
2. **Install Required Libraries** (depending on your wiring):
   - `WiFi` / `WebServer` (ESP32 built-in) or `ESP8266WiFi` / `ESP8266WebServer`
   - `HX711` (for the load cell amplifier)
   - `LiquidCrystal_I2C` (for the LCD display)
3. **Configure Wi-Fi Credentials:**
   Update the credentials in your sketch before uploading (avoid committing real passwords to a public repo):
   ```cpp
   const char* WIFI_SSID = "YOUR_WIFI_SSID";
   const char* WIFI_PWD  = "YOUR_WIFI_PASSWORD";
   ```
4. **Upload & Open Serial Monitor:**
   - Select your board and COM port, then click **Upload**.
   - Open the Serial Monitor at **`115200` baud** to view the assigned IP address once connected to Wi-Fi.
5. **Open the Dashboard:**
   - Visit `http://<DEVICE_IP>/` from any device on the same Wi-Fi network.

---
## flowchart 
flowchart LR
    subgraph Power["Power Supply"]
        BAT["5V Battery / USB Power"]
    end

    subgraph Inputs["Inputs"]
        SCAN["Waveshare 1D/2D Scanner<br/>(UART TX/RX)"]
        LC["Load Cell (4-wire)"] --> HX["HX711 ADC<br/>(DT / SCK)"]
    end

    subgraph MCU["Controller"]
        ESP["ESP32 DevKit<br/>(Wi-Fi + Web Server :80)"]
    end

    subgraph Outputs["Outputs & UI"]
        LCD["I2C LCD 16x2 / 20x4<br/>(SDA / SCL)"]
        BUZ["Buzzer / LED<br/>(Optional)"]
        WEB["Browser Dashboard<br/>(Totals, Qty, Weight, Alerts)"]
    end

    BAT --> ESP
    BAT --> HX
    BAT --> LCD
    SCAN -->|UART2| ESP
    HX -->|GPIO| ESP
    ESP -->|I2C| LCD
    ESP -->|GPIO| BUZ
    ESP <-->|Wi-Fi HTTP| WEB


## Serial Event Format (Current Web Node)

The web server parser listens for newline-terminated lines at `115200` baud:

- `Added: <item name>` — Adds item and increments count
- `Removed: <item name>` — Removes item and decrements count
- `Item count now: <n>` — Updates the quantity of the last scanned item
- `Total Amount : <float>` — Updates the grand total (`₹`)
- `Total Qty : <int>` — Updates the total item count
- `Expected weight: <kg> ...` or `Weight    : <g>g` — Updates expected weight (`kg`)
- `Weight MISMATCH!...` — Triggers the mismatch warning banner
- `=== NEW SESSION` — Resets totals, item list, and mismatch alerts

---

## Known Caveats & Future Improvements

- **Hardcoded Wi-Fi Credentials:** Move `WIFI_SSID` and `WIFI_PWD` to a separate git-ignored `secrets.h` file before publishing.
- **Unique Item Limit:** `addItemCount()` tracks up to `MAX_UNIQUE = 20` distinct items and silently ignores additional unique items.
- **Weight Line Parsing:** `Weight    : ` uses `s.indexOf('g')` without checking for `-1`.
- **Manual Alert Reset:** `mismatch` remains active until a `=== NEW SESSION` line is received (adding a clear/acknowledge button on the web UI is a helpful next step).
 
---

## License

This project is open source—feel free to add your preferred license (e.g., MIT).
