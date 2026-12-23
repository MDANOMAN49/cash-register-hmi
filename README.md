# PLC-Based Cash Register with HMI (EET 2410)

Point-of-sale (POS) cash register simulation built with **Studio 5000** (`1769-L16ER-BB1B` controller) and **FactoryTalk View 5000 Emulator** (PanelView 5310 over EtherNet/IP `192.168.0.4`).

## Preview
![PanelView 5310 HMI Emulator](docs/hmi-emulator-screen.jpg)
![Studio 5000 Controller Tags](docs/studio5000-controller-tags.jpg)

## Documentation
- [Lab Report (PDF)](docs/plc-cash-register-lab-report.pdf)

## Highlights
- **Menu & Pricing:** Tracks `BigMac`, `Cheeseburger`, `Fries`, `Drink`, `Nuggets`, and `Apple Pie` using `DINT` item counts, `REAL` unit prices, subtotal math, and a grand `Total` display.
- **Controls:** Supports `Undo` and `Clear` actions alongside item selection.
- **Scan-Cycle Fix:** Added One-Shot (`ONS`) instructions on HMI push-button tags so a single tap increments once instead of repeating across PLC scan cycles.
