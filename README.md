<h1 align="center">CanSat — Atmospheric Data Acquisition</h1>
<p align="center"><strong>Electronics, embedded sensing and wireless telemetry in a team-built payload</strong></p>
<p align="center"><a href="https://bhuvanlakhera.github.io/projects/cansat.html">Project overview</a></p>
<p align="center"><img src="media/assembled-prototype.jpg" width="900" alt="Physical CanSat prototype with its removable shell, electronics stack, reaction-wheel assembly and battery compartment"></p>

My team and I developed a CanSat to bring atmospheric sensing, onboard processing,
wireless telemetry and a recovery mechanism into a compact payload. The challenge
was integration: the electronics had to fit the mechanical assembly, share a power
source and deliver useful readings to a ground station while the mission progressed.

## My role

I designed and integrated the electronics for sensor acquisition and wireless
telemetry, including the Zigbee link and ground-station data path. I was assigned
Mission Control Officer in the mission plan and Housekeeping Subsystem Officer
in the critical design review. The mechanical structure and recovery mechanisms
were developed as part of the wider team project.

## How the system fits together

![Functional overview of the electronics and communication configuration described in the 2024 team report](media/system-architecture.svg)

The 2024 design separates data acquisition from attitude control using two
Arduino Nano controllers. One collects readings, records data to an SD card and
sends telemetry to the ground station. The second controls the reaction-wheel
electronics. The diagrams show the functional design rather than a verified
wiring schematic.

| Subsystem | Components documented in the 2024 report | Role |
|---|---|---|
| Processing | Two Arduino Nano controllers | Acquisition/telemetry and reaction-wheel control |
| Environment | MPL3115A2, SGP40 | Pressure, temperature, barometric altitude and VOC-index channels |
| Motion and position | MPU6050, L89 GNSS | Acceleration, angular rate and position data |
| Electrical monitoring and timing | INA260, DS3231 | Battery-related measurements and timekeeping |
| Communications | XBee / Zigbee S2C Pro, directional ground antenna | Telemetry downlink and command return path |
| Power | Three lithium-ion cells in series, buck regulation, external test-power input | Supply distribution and bench integration |

Earlier design reviews explored Teensy and Vega controllers. See the
[engineering notes](docs/engineering-notes.md) for the design evolution.

## From a sensor reading to the ground station

![Telemetry data flow described in the 2024 team report](media/telemetry-data-flow.svg)

The data-handling design grouped sensor values with a timestamp, packet count and
mission state. The radio carried those fields to the ground station, where an
interface displayed selected channels and provided a CSV-export workflow. Local
storage offered another route to retrieving telemetry after a test.

The flight-software design uses six mission states: **boot, idle, launched,
descending, parachute deployed and landed**. Sensor readings can be averaged
before transmission. The state and packet counters help the ground station
follow the mission as it progresses.

## Integration and testing

<table>
<tr>
<td width="50%"><img src="media/temperature-acquisition.png" width="600" alt="Temperature acquisition and averaging examples reproduced from the team report"><br><strong>Sensor bring-up</strong><br>Temperature acquisition and an averaging example.</td>
<td width="50%"><img src="media/ground-station-prototype.png" width="600" alt="Ground-control interface prototype with sample readings, telemetry controls and CSV export"><br><strong>Ground-station interface</strong><br>A prototype display for sensor channels, mission state, commands and recorded data.</td>
</tr>
</table>

Integration involved fitting the electronics into the payload, testing sensor
acquisition and the wireless link, and working with the team on the recovery
system.

## What the recorded results show

![XCTU radio-test plot and counters showing 100 packets sent, 32 received and 68 lost](media/radio-test-capture.png)

In one XCTU radio-link test, **32 of 100 packets were received** and **68 were
lost**. The result highlights the communication-reliability problem. The test
record does not include distance measurements or repeat trials.

My main takeaway was that sensor acquisition, wireless transmission and the
ground-station interface need to work as a complete system. The sensor captures
show data acquisition and presentation; measuring calibration accuracy and
filtering improvements would require further tests.

## Parachute prototype work

![Team photographs of two parachute prototype drop tests using dummy payloads](media/drop-test-prototypes.jpg)

The team tested parachute prototypes with dummy payloads to study the recovery
mechanism separately from the complete instrumented CanSat.

## Documentation and acknowledgments

Team documentation: 2022–23 CanSat design reviews and the 2024 project report
by Mohit, Himanshu, Yashika Yadav and Bhuvan Lakhera. Photographs and captures
are reproduced with permission.

The repository contains the system design and test records. Complete firmware,
CAD and raw flight logs are not available; range, endurance and descent-rate
estimates remain design figures.
[Engineering notes and figure context](docs/engineering-notes.md) ·
[Media attribution and rights](MEDIA_RIGHTS.md).

For my later work in robot learning, see [Go2 RL Locomotion](https://github.com/BhuvanLakhera/go2-rl-locomotion).
