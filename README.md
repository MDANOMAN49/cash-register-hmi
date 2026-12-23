# PLC-Based Cash Register with HMI 

Point-of-sale (POS) cash register simulation built with **Studio 5000** (`1769-L16ER-BB1B` controller) and **FactoryTalk View 5000 Emulator** (PanelView 5310 over EtherNet/IP `192.168.0.4`).

## Preview
![PanelView 5310 HMI Emulator](docs/hmi-emulator-screen.jpg)
![Studio 5000 Controller Tags](docs/studio5000-controller-tags.jpg)
<img width="1206" height="904" alt="5741573E-6DCF-4473-845D-AA688870745A (1)" src="https://github.com/user-attachments/assets/75641e24-4ec3-469f-8a9f-bad05de25e23" />
<img width="1206" height="1608" alt="7DA8660B-E817-42E8-883F-A4FEEB64DB15 (1)" src="https://github.com/user-attachments/assets/e064bcdc-9ec7-4cf2-9130-c63bee26c4a9" />
## Documentation
- [Lab Report (PDF)](docs/plc-cash-register-lab-report.pdf)

## Highlights
- **Menu & Pricing:** Tracks `BigMac`, `Cheeseburger`, `Fries`, `Drink`, `Nuggets`, and `Apple Pie` using `DINT` item counts, `REAL` unit prices, subtotal math, and a grand `Total` display.
- **Controls:** Supports `Undo` and `Clear` actions alongside item selection.
- **Scan-Cycle Fix:** Added One-Shot (`ONS`) instructions on HMI push-button tags so a single tap increments once instead of repeating across PLC scan cycles.
