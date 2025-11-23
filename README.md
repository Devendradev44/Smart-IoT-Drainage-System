# Smart IoT Drainage System — Waste Blockage & Pipe Leakage Detection

**Authors:** Pujari Devendra (21AT1A3544), Nimmakayala Durgaarjuna Reddy (21AT1A3535), Ediga Shiva Krishna Goud (21AT1A3513)  
**Supervisor:** N. Somanna, M.Tech  
**Department:** Internet of Things — G. Pullaiah College of Engineering & Technology (2021–2025)

---

## Project summary
An Arduino-based IoT system that continuously monitors drainage manholes and pipes for blockages, hazardous gas concentrations and pipe vibrations (leakages). When thresholds are exceeded, the system obtains the GPS location and sends SMS alerts using a GSM module; it also displays readings on an LCD.

Key sensors/modules:
- Ultrasonic / proximity sensor (level detection)  
- Vibration sensor (leak/crack detection)  
- MQ gas sensor (MQ2/MQ135 for hazardous gases)  
- GPS (NEO-6M) for location  
- GSM (SIM800x) for SMS alerts  
- Arduino Nano (controller)  
(Full hardware & software details in `report/` and `firmware/`.)

---

## Repository layout
See `/` for the full tree. Key files/folders:
- `firmware/drainage_monitor.ino` — Arduino sketch (main firmware). Source: uploaded text file. :contentReference[oaicite:4]{index=4}  
- `report/Smart-IoT-Drainage-Report.docx` — full project report. :contentReference[oaicite:5]{index=5}  
- `ppt/Final-Review-PPT.pptx` — presentation template / slides. :contentReference[oaicite:6]{index=6}  
- `python-projects/agriculture-image-processing/` — separate project description for the agriculture image processing work. :contentReference[oaicite:7]{index=7}

---

## How to run the firmware (developer notes)
1. Open `firmware/drainage_monitor.ino` in Arduino IDE.  
2. Configure sensor pin defines and serial baud rates as required.  
3. Insert correct `phoneNumber` or change SMS destination before deploying.  
4. Upload to Arduino Nano (select correct board & COM port).  
5. Power the system with a stable 5V/regulated source; ensure GSM & GPS antennas are placed for signal.

> **Safety note:** Do not operate sensors in confined spaces without proper PPE when testing gas detection.

---

## How to reproduce the repo locally
```bash
# clone
git clone <your-repo-url>
cd smart-iot-drainage

# add files (example)
git add firmware/drainage_monitor.ino report/Smart-IoT-Drainage-Report.docx ppt/Final-Review-PPT.pptx

# commit & push
git commit -m "chore: initial project upload — firmware, report, ppt"
git push -u origin main
