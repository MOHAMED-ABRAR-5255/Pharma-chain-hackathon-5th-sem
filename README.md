**PharmaTrust Tracker — ESP32 IoT Dashboard Ultra+ (Esri Satellite Edition)**


PharmaTrust Tracker is a cutting-edge IoT monitoring system built on ESP32 designed for real-time environmental sensing and secure pharmaceutical package tracking. Featuring an intuitive web dashboard with satellite map visualization powered by Esri World Imagery, this solution facilitates high-visibility tracking of packaging conditions and location without requiring API keys or additional permissions.

**Key Features:**


Real-time sensor monitoring of environmental parameters including temperature, humidity, pressure, air quality, and tamper detection.

Blockchain-style data logging with auto-updating entries providing trustworthy audit trails of sensor readings.

High-resolution satellite mapping for geospatial visualization of the package location.

Embedded web server hosting the dashboard accessible within the local network.

Seamless integration with ThingSpeak IoT platform for remote data storage and analytics (sensor data updates automatically sent).

Standalone Wi-Fi Access Point fallback mode for direct device connection in absence of LAN.


**Architecture Overview:**


PharmaTrust runs on an **ESP32** microcontroller which:

Collects sensor data via **DHT11** temperature/humidity sensor, MQ2 gas sensor, pressure sensor, and IR sensor for tamper detection.

Hosts a lightweight HTTP server serving a responsive dashboard webpage displaying sensor statuses and a dynamic satellite map based on the device’s approximate location via IP.

Periodically uploads sensor readings to the ThingSpeak cloud platform for continuous remote monitoring.(3 SECONDS)

**Technology Stack:**


ESP32 microcontroller and sensors (DHT11, MQ2, pressure sensor, IR sensor)

Arduino framework with WiFi, HTTP, DHT sensor libraries

ThingSpeak IoT platform for cloud data updates

Leaflet.js with Esri World Imagery for satellite map visualization

Vanilla JavaScript and CSS for dashboard UI

**Setup Instructions:**


Configure your **Wi-Fi credentials** and **ThingSpeak write API key** in the source code.

Flash the ESP32 firmware using the **Arduino IDE** or compatible toolchain.

Connect sensors to appropriate GPIO pins as mentioned in the code.

Power on the device; it will connect to **Wi-Fi** or start its own access point.

Access the dashboard through the given IP.

Monitor real-time environmental data and package status through the browser interface.

**Usage:**


View live sensor readings with status indicators reflecting condition quality.

Monitor package location with interactive satellite maps.

Check blockchain-styled sensor data logs for audit and verification.

Benefit from secure tamper alerts and gas detection for package integrity.

**Notes:**
The system automates sensor data uploads to ThingSpeak for extended data retention and analysis.

The dashboard and all features function within local network environments, requiring no additional cloud dependencies aside from ThingSpeak integration.

