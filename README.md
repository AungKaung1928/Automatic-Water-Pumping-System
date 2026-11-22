# Automatic Water Pumping System

Arduino controller that keeps a 20 cm demo tank between 6 cm and 15 cm of water: an ultrasonic sensor measures the level every 0.5 s and a relay switches the pump with hysteresis. University group project (ME-41032, Yangon Technological University, 2018), plus a MATLAB simulation of the control loop.

<img src="images/preview.webp" width="360" alt="Project poster: principle, wiring of sensor, Arduino and relay, photo of the demo tank">

## How it works

- Level = tank height (20 cm) − measured distance to the water surface.
- Level ≤ 6 cm → pump ON; level ≥ 15 cm → pump OFF; in between the pump keeps its state (no rapid cycling).
- Pins: trigger D2, echo D3, relay D8, status LED D13 (`arduino/water_pump_control.ino`).

## Quick start

Requires the Arduino IDE and an Arduino with an HC-SR04-style ultrasonic sensor and a relay module; MATLAB for the simulation.

```bash
git clone <this repo URL>
cd automatic-water-pumping-system
# Arduino IDE: open arduino/water_pump_control.ino, upload, open Serial Monitor for the level readings
# MATLAB: run matlab/system_simulation.m for the level and pump plots
```

## Limits

The 2018 code was reconstructed for this repo; no logged data survives, so the level-holding rate is not measured. The sensor is good to about ±3 cm, which is a third of the 9 cm control band.

More: team roles, hardware list, the three technical challenges, timeline in [docs/DETAILS.md](docs/DETAILS.md).

## License

No license file: coursework, shared for reference.
