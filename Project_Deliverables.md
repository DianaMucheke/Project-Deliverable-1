# Smart Environmental Monitoring System for Sunflowers

## Group Members
- 161031 Okeyo Marie Hoppe Solini  
- 161790 Kimani Anise Wambui  
- 164856 Mucheke Diana Kawira  
- 166234 Njoroge Wachira  
- 125309 Mboto Deborah Moraa  
- 166382 Kariuki Mary Wambui  

---

## 1. Sunflower Environmental Requirements

| Characteristic | Requirement Detail | Optimal Range |
|----------------|--------------------|---------------|
| Temperature | Sunflowers thrive in warm weather and are sensitive to frost | 21°C – 26°C |
| Relative Humidity | Prefer moderate to dry air; high humidity increases fungal risk | 40% – 50% RH |
| Soil Type | Deep, well-draining loamy soil | Nutrient-rich loam |
| Soil Moisture | Drought tolerant but needs moisture during germination | 35% – 50% VWC |
| Soil pH | Neutral to slightly acidic/alkaline | 6.0 – 7.5 |
| Sunlight Exposure | Requires full sun for healthy growth | 6 – 8+ hours daily |

---

## 2. Hardware Component List

### Core Modules
- ESP32S DevKIT Wi-Fi + BLE Module
- 1.3" OLED Display (I2C 128x64)

### Sensor Network
- DHT22 Temperature & Humidity Sensor  
- MQ-5 Gas Sensor  
- Capacitive Soil Moisture Sensor  
- Soil pH Sensor Probe  
- BH1750 Light Sensor  

### Power & Control
- 5V Relay Module  
- Breadboard  
- Jumper Wires  
- Micro-USB Cable  

---

## 3. Datasheets & References

- OLED Display (SH1106 / SSD1306 datasheet)
- ESP32 DevKit documentation
- DHT22 datasheet
- MQ-5 gas sensor datasheet
- Relay module reference guide

---

## 4. System Design / Implementation Notes

### 4.1 Design Issue (EasyEDA DRC Warning)

During schematic design in EasyEDA, a design rule check (DRC) indicated connectivity warnings (red markers) at the capacitor connections. The issue was identified but not resolved due to time constraints and will be addressed during the implementation phase.

---

## 5. Figures

### Figure 1: System Architecture
![System Diagram](images/system_diagram.png)

### Figure 2: Circuit Schematic
![Circuit Schematic](images/circuit.png)

---

## 6. Group Work Evidence

- 161031: Documentation & coordination  
- 161790: Sensor integration  
- 164856: Circuit design  
- 166234: Testing & debugging  
- 125309: Hardware assembly  
- 166382: Report compilation  