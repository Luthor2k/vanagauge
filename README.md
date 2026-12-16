Dash gauge for visualizing data from a Tech Edge wideband DAQ. The system is installed in a 1982 VW vanagon with a 1.6L diesel engine. A turbocharger and aftercooler have been installed to get the 50HP up to around 70HP. An oxidation catalyst has been installed to reduce emissions. The DAQ recorder has helped tune these modifications and monitor for abnormal operating conditions.


![dash installation photo](docs/images/Vanagauge-Trip-Review.png)

The touchscreen buttons tag the next CSV row with `hill_climb`, `coastdown`, `setting_change` or `weird_event`. That last button lets me find an unexpected reading in a long drive without remembering the time.

![dash installation photo](docs/images/dash%20gauge%20installed.jpg)

The housing is printed in PETG. Standoffs for the Pi, power supply and accessories are modeled into the print. The mount allows for quick access to the internals via the two cap head screws and a hinge opposite them. The display unit replaces the existing ash tray. Hopefully nothing smokes.

![rendering](docs/images/render.png)

## What gets measured

The [Tech Edge 2Y2](https://wbo2.com/2y/default.htm) sends binary frames to the Pi over a 19,200 baud serial link. The [serial decoder](techedge.py) converts the raw readings. The [dashboard](vanagauge.py) applies the vehicle-specific pressure and temperature calibrations. See the [sensor and controller datasheets](datasheets/) for reference.

| Input | Measurement | CSV field |
| --- | --- | --- |
| ADC 1 | Oil pressure, psi | `OILP` |
| ADC 2 | Manifold pressure, bar | `MAP` |
| ADC 3 · NTC | Manifold air temperature, °C | `MAT` |
| TC 1 · Type K | Exhaust gas temperature, °C | `EGT` |
| TC 2 · Type K | Oil temperature, °C | `OILT` |
| TC 3 · Type K | Intake air temperature, °C | `IAT` |
| Wideband oxygen sensor | Excess air ratio, λ | `lambda` |
| Engine speed input | Crankshaft speed, rpm | `RPM` |

The [navigation module](gps_fused.py) combines a 9,600 baud GPS receiver with a BME280 barometer on I²C. The barometer tracks short-term elevation changes. GPS altitude gradually corrects the pressure-derived estimate. The dashboard suppresses climb-rate noise when the van is stationary.

## From road test to trip review

Each run produces a timestamped CSV in `~/vanagauge/logs/`. The display requests an update every 250 ms and writes a row on each update. Use the recorded timestamps for analysis because rendering time can vary.

The trip review workflow in the diagram uses `rsync` to copy logs to a server for import into InfluxDB and review in Grafana. This repository covers the vehicle side. The server importer and Grafana configuration are separate.

## Hardware and setup

Setup:
create a venv and install requirements.txt
```
cd vanagauge && python -m venv env && source env/bin/activate && pip install -r requirements.txt
mkdir -p "$HOME/vanagauge/logs"
```
Raspbian has moved to Wayfire from X, add to ~/.config/wayfire.ini:
```
[autostart]
dashtaskid = $HOME/vanagauge/dashStart.sh
```
Graceful shutdown on pin toggle:
```
sudo cp shutdownPin17.service /etc/systemd/system/shutdownPin17.service
sudo systemctl enable shutdownPin17.service && sudo systemctl daemon-reload && sudo systemctl start shutdownPin17.service
```

The lastest version of Raspbian is using Wayland instead of X. To hide the cursor:

https://raspberrypi.stackexchange.com/questions/145382/remove-hide-mouse-cursor-when-idle-on-rasbperry-pi-os-bookworm

Custom spash screens:

sudo cp splash.png /usr/share/plymouth/themes/pix/splash.png

sudo plymouth-set-default-theme --rebuild-initrd pix


BOM:

Tech Edge 2Y2 Wideband O2 and DAC module
https://wbo2.com/2y/default.htm

The OE Pi LCD
https://www.raspberrypi.com/products/raspberry-pi-touch-display/

A Minibox DCDC supply - overkill at 200W but graceful power down is a desirable feature
https://www.mini-box.com/M2-ATX-160w-Intelligent-Automotive-DC-DC-Power-Supply?sc=8&category=1544

Sensors:

3x type K thermocouples; manifold, pre-cat, post-cat

1x 10k linear potentiomater at the fuel pump throttle pivot

1x 30PSI Pressure Transducer at the intake manifold

1x Hella air temperature sensor (HELLA 358058151) aka Bosch Temperature Sensor NTC M12-L, Order number 0280.130.039

## Bench checks

Run from the repository root with the dashboard stopped.

    env/bin/python -m tools.techedge_probe
    env/bin/python -m tools.bme280
    env/bin/python -m tools.modbus --help
