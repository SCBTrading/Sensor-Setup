# Sensor-Setup
Setup instructions for the ESP Home Room Sensor Kit
Thermolux Multi-Sensor Kit
Setup Instructions

📦 What's in the Box

ESP32-C3 with expansion board (pre-tested)
LD2410B mmWave Radar Sensor
SHT30 Temperature & Humidity Sensor
HC-SR501 PIR Motion Sensor
Color-coded dupont wires
Mounting screws
USB-C cable
Optional: 3D printed case

All sensors have been tested and pre-flashed with test firmware

🔧 Assembly Guide
Step 1: Connect the Sensors
Follow the color-coded wiring diagram (see separate sheet):
LD2410B Radar → Expansion Board

Red wire → 5V (Red terminal)
Black wire → GND (Blue terminal)
Yellow wire → GPIO4 (Yellow terminal - TX)
White wire → GPIO5 (Yellow terminal - RX)

SHT30 Temperature/Humidity → Expansion Board

Red wire → 3.3V (Red terminal)
Black wire → GND (Blue terminal)
Blue wire → GPIO6 (Green terminal - SCL)
Green wire → GPIO7 (Green terminal - SDA)

PIR Motion Sensor → Expansion Board

Red wire → 5V (Red terminal)
Black wire → GND (Blue terminal)
Yellow wire → GPIO10 (Yellow terminal)

LD2410B Presence Output → Expansion Board

Yellow wire → GPIO0 (Yellow terminal)

Step 2: Mount in Case (if included)

Secure expansion board with included screws
Route wires through built-in channels
Mount sensors in designated positions
Close case carefully


💻 Flashing Your WiFi Credentials
Your sensor has been pre-tested and flashed, but needs YOUR WiFi details to work.
Option A: Using ESPHome Dashboard (Recommended)
If you have ESPHome installed in Home Assistant:

Download the YAML file from: [GitHub link or QR code]
In Home Assistant: Settings → Add-ons → ESPHome
Click "+ New Device" → "Continue" → "Skip"
Name it (e.g., "living-room-sensor")
Click "Edit" on your new device
Delete the template and paste the Thermolux YAML
Edit lines 26-27 with your WiFi credentials:

yaml   wifi:
     ssid: "YourWiFiName"
     password: "YourWiFiPassword"

Click "Save" then "Install"
Choose "Plug into this computer"
Connect sensor via USB-C
Select the port and click "Install"

Wait 3-5 minutes for flashing to complete.
Option B: ESPHome Web Flasher (Easier for beginners)

Go to: https://web.esphome.io
Download the pre-configured firmware from [link/QR code]
Click "Connect" and select your device
Click "Install" and select the downloaded file
After flashing, click "Configure WiFi"
Enter your WiFi name and password
Click "Connect"


🏠 Adding to Home Assistant

The sensor will auto-discover within 2 minutes
Go to Settings → Devices & Services
Look for "ESP32-C3 Multi-Sensor" in "Discovered"
Click "Configure" → "Submit"
Done! Your sensor is now ready to use

Main sensor to use: Look for "Room Occupied" - this is what you'll use in automations!

📊 What You'll See in Home Assistant
Main Sensors (use these in automations):

Room Occupied - Yes/No presence detection (PIR + Radar combined)
Temperature - Current room temperature (°C)
Humidity - Current humidity (%)
WiFi Signal - Connection strength

Controls:

Detection Range - How far the sensor "sees" (1-15, each = 75cm)
Presence Timeout - How long "occupied" stays on after last detection
Stationary Range - Detection distance for stationary people
Reset to Factory Defaults - Press if you mess up settings!
Restart Device - Reboot the sensor


⚙️ Why These Settings?
GPIO Pin Selection
Why GPIO4/5 for LD2410B and not GPIO20/21?

The ESP32-C3 only has ONE hardware UART
GPIO20/21 have known conflicts with USB serial communication
GPIO4/5 are stable and reliable for UART devices
Serial logging has been disabled to free the UART for the radar

Why GPIO6/7 for SHT30?

I2C communication requires specific pins
These are the most reliable I2C pins on ESP32-C3
Avoids conflicts with strapping pins

Why GPIO10 for PIR?

Safe general-purpose input pin
No conflicts with boot or flash operations
Supports INPUT_PULLDOWN mode properly

Bluetooth Disabled on LD2410B
The LD2410B has Bluetooth built-in, but we've disabled it because:

Interferes with UART communication
Not needed when using ESPHome
Reduces power consumption slightly
Improves reliability

This happens automatically on every boot - you don't need to do anything!

🔧 Troubleshooting
Sensor Not Detected in Home Assistant

Check WiFi credentials are correct
Ensure sensor and HA are on same network (not guest WiFi)
Press "Restart Device" button in ESPHome
Check WiFi signal strength (should be > -70 dBm)

False Detections (Triggers When Room Empty)
The sensor is TOO sensitive:

Lower "Detection Range" slider (try 6 instead of 9)
Point sensor AWAY from windows, fans, heaters
Mount 1.5-2m high for best results
Avoid pointing at walls within 1m (causes reflections)

Doesn't Detect Stationary People
The sensor is NOT sensitive enough:

Increase "Stationary Range" slider
Wait 24 hours for sensor to "learn" the room
Ensure nothing is blocking the sensor (mmWave goes through plastic, not metal)

Lights Turn Off Too Quickly

Increase "Presence Timeout" (default: 120 seconds)
Try 180-300 seconds for better results

Temperature Seems Wrong

Allow 30 minutes for sensor to stabilize after power-on
ESP32 generates slight heat - readings may be 0.5-1°C higher
Ensure case has proper ventilation (honeycomb pattern provides this)
If consistently off, adjust the offset in YAML (see GitHub)

Complete Reset
Press "Reset to Factory Defaults" button to restore original settings.

⚠️ Understanding Sensitivity (IMPORTANT!)
The gate threshold sliders work BACKWARDS:

Lower numbers = MORE sensitive (detects smaller movements)
Higher numbers = LESS sensitive (only detects larger movements)

If getting false detections: Move sliders UP (increase numbers)
If not detecting you: Move sliders DOWN (decrease numbers)

📱 Example Automations
Turn On Lights When Room Occupied
yamlautomation:
  - alias: "Living Room Lights On"
    trigger:
      - platform: state
        entity_id: binary_sensor.room_occupied
        to: "on"
    action:
      - service: light.turn_on
        target:
          entity_id: light.living_room
Turn Off Lights When Empty for 5 Minutes
yamlautomation:
  - alias: "Living Room Lights Off"
    trigger:
      - platform: state
        entity_id: binary_sensor.room_occupied
        to: "off"
        for:
          minutes: 5
    action:
      - service: light.turn_off
        target:
          entity_id: light.living_room
Climate Control Based on Occupancy + Temperature
yamlautomation:
  - alias: "Smart Heating"
    trigger:
      - platform: numeric_state
        entity_id: sensor.temperature
        below: 18
    condition:
      - condition: state
        entity_id: binary_sensor.room_occupied
        state: "on"
    action:
      - service: climate.set_temperature
        data:
          temperature: 21
        target:
          entity_id: climate.living_room

🆘 Support & Updates

YAML Configuration: [GitHub link or QR code]
Video Guides: [YouTube/TikTok link or QR code]
Questions? [Email/Discord/Forum link]
Firmware Updates: Check GitHub regularly for improvements


⚡ Quick Start Summary

✅ Connect sensors using color-coded wires (see diagram)
✅ Flash with your WiFi credentials (see "Flashing" section)
✅ Add to Home Assistant (auto-discovers)
✅ Use "Room Occupied" sensor in your automations
✅ Adjust "Detection Range" and "Timeout" if needed
✅ Done!

Default settings work for 90% of rooms - only adjust if you have issues!

📏 Specifications
ComponentSpecificationProcessorESP32-C3 (RISC-V, 160MHz)WiFi2.4GHz 802.11 b/g/nRadarLD2410B 24GHz mmWaveDetection Range0.5m - 6.75m (adjustable)Temperature-40°C to 125°C (±0.3°C accuracy)Humidity0-100% RH (±2% accuracy)PIR RangeUp to 7m, 120° detection anglePower5V via USB-C (included cable)Power Draw~500mA typical

🛡️ Safety & Care

Indoor use only - Not weatherproof
Do not expose to water - Sensors are not waterproof
Operating temp: 0-40°C ambient recommended
Ventilation: Do not block honeycomb ventilation pattern
Mounting: Use included keyhole slots for wall mounting
Cleaning: Wipe case with dry cloth only (do not use solvents)


📝 Legal

This product uses ESPHome (Open Source)
Respects your privacy - no cloud connection required
All data stays on your local network
CE compliant (if applicable)
12-month warranty on components

Thermolux™ - Making Smart Homes Simple

Manual Version 1.0 - October 2024
For latest version visit: [link or QR code]
