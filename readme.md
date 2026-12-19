# Peltier Temperature Controller

PID-controlled Peltier thermoelectric cooler/heater for precise laboratory temperature control. Drives a Peltier element through a BTS7960 H-bridge, using an Arduino Uno for sensor reading and PWM control, and a programmable DC power supply (Agilent E3632A) for the power stage.

Two operating modes:
- **Fixed target** — hold a user-specified temperature (5--40 °C)
- **Dew point** — track the room air's dew point using a DHT22 humidity sensor, with optional sine-wave oscillation around it

Includes two GUIs (one for the lab PC, one for remote control over SSH) and full data logging to Excel with auto-generated plots.

## Hardware

| Component | Role |
|---|---|
| Peltier module | Thermoelectric cooler/heater |
| BTS7960 H-bridge | Drives the Peltier in forward (cool) / reverse (heat) |
| Arduino Uno (CH340) | Reads sensors, controls H-bridge PWM |
| MAX31865 + Pt100 RTD | Plate temperature measurement |
| DHT22 | Ambient temperature and humidity (for dew point) |
| Agilent E3632A power supply | Fixed 8 V supply; SCPI control over PL2303GT USB-serial |

### Wiring

```
MAX31865:  CS=10  DI=11  DO=12  CLK=13  (software SPI, 4-wire Pt100)
DHT22:     Data=8
BTS7960:   RPWM=5  LPWM=6  R_EN=4  L_EN=3
```

## Software Requirements

- Python >= 3.11
- Arduino IDE (for uploading firmware)

### Python packages

```
pyserial
pyvisa
pyvisa-py
openpyxl
pandas
matplotlib
```

Install with:
```bash
pip install pyserial pyvisa pyvisa-py openpyxl pandas matplotlib
```

### Arduino libraries

- Adafruit MAX31865
- DHT sensor library
- SPI (built-in)

Install via the Arduino IDE Library Manager.

## Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shoebUnideb/Peltier_control.git
   cd Peltier_control
   ```

2. **Install Python dependencies:**
   ```bash
   pip install pyserial pyvisa pyvisa-py openpyxl pandas matplotlib
   ```

3. **Upload the firmware to the Arduino:**
   Open `firmware/peltier_controller/peltier_controller.ino` in the Arduino IDE, install the required libraries (Adafruit MAX31865, DHT), select Arduino Uno, and upload.

4. **Connect the hardware:**
   Wire the Pt100/MAX31865, DHT22, and BTS7960 H-bridge to the Arduino as shown above. Connect the power supply via USB-serial (PL2303GT adapter) and the Arduino via USB (CH340).

5. **Check connections:**
   The GUI's "Check connections" button (or `python -c "from main import preflight_check; [print(c) for c in preflight_check()]"`) verifies the Arduino, Pt100, DHT22, and power supply before a run.

## Usage

### GUI on the lab PC

```bash
python ui.py
```

Full dashboard with live temperature/voltage/current graphs, connection panel with port auto-detection, mode selector (fixed/dew point), and a history browser for past runs.

### Command line (headless)

```bash
# Fixed target
python main.py --target 19.5

# Fixed target, stop after 30 minutes
python main.py --target 19.5 --duration 30

# Dew point mode
python main.py --dew

# Dew point mode, hold 1 °C above dew point
python main.py --dew --dew-offset 1.0

# Dew point mode with sine wave (120 s period, +/- 1 °C)
python main.py --dew --sine-period 120 --sine-amplitude 1.0
```

### Remote control from another machine (e.g. Mac)

Requires the lab PC set up as SSH host `labpc` in `~/.ssh/config`.

```bash
# Remote GUI with live graphs and console
python3 mac_ui.py

# Or use run.sh directly:
./run.sh check                  # Pull code, check hardware connections
./run.sh start 19.5 30          # Start a 30-min run at 19.5 °C
./run.sh start dew 30 0         # Dew point mode, 30 min, 0 °C offset
./run.sh log                    # Follow the console output
./run.sh plot                   # Live graphs in a local window
./run.sh status                 # Check if a run is going
./run.sh stop                   # Stop the run cleanly
./run.sh fetch                  # Copy results to logs/
```

Runs started via `run.sh` are detached on the lab PC and survive SSH disconnections.

## Output

Each run creates a `measurements_<YYYYMMDD_HHMMSS>/` folder containing:
- `power_supply_temp_log.xlsx` — all logged data (timestamps, temperatures, voltages, currents, humidity, dew point, PID phase)
- `measurement_plots.png` — four-panel plot (temperature vs time, temperature vs set voltage, temperature vs measured voltage, temperature vs current)
- `console.log` — terminal output (when started via `run.sh`)

## PID Tuning

Current parameters (tuned 2026-09-24):
- Kp = 1.5, Ki = 0.06, Kd = 0.065
- Feedforward: K_FF = 0.5 V/°C (preloads the integral from ambient-target difference)
- Integral band: 1.0 °C (pauses integration during approach to prevent overshoot)
- Cooling limit: 6 V, Heating limit: 3 V

Tuning logs with measured results are in `logs/2026-09-24_h-bridge_pid_runs.md`.

## Project Structure

```
main.py                          Core PID control loop and CLI
ui.py                            Lab PC GUI (Tkinter + matplotlib)
mac_ui.py                        Remote control GUI (SSH-based)
pid_utils.py                     PID algorithm, sensor I/O, data saving
log_parser.py                    Console output parser (regex-based)
live_plot.py                     Standalone live plotter (stdin)
run.sh                           SSH orchestration script
firmware/peltier_controller/     Arduino firmware (H-bridge + Pt100 + DHT22)
src/main.cpp                     Earlier firmware (Pt100 only, no H-bridge)
logs/                            Fetched measurement runs and tuning notes
```
