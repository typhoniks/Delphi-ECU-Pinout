<p align="center">
  <a href="https://ocsaly.com/ecu-pinouts/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_banner"><img src="./ecu-pinouts-banner.png" alt="Interactive ECU pinouts on Ocsaly: bench wiring, test values and boot pin locations" width="100%"></a>
</p>

# Delphi ECU Pinouts (DCM, HSFI, DDCR, 50.0x)

Connector pinout diagrams for **23 Delphi engine control units**, free for technicians, tuners and students. Find your ECU below and click the vehicle make to open its diagram.

> [!TIP]
> **Interactive versions are coming to [ocsaly.com/ecu-pinouts](https://ocsaly.com/ecu-pinouts/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tip)**: bench wiring (KL30, KL15, KL31, CAN-H/L), test values and boot pin locations for each ECU.
> **[Get the new pages first, plus a free OBD-II and CAN bus starter pack →](https://ocsaly.com/ecu-pinouts/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tip_email)**

## ECU list

| ECU | Vehicle make (click to open the pinout) |
|---|---|
| **Delphi** | [Ford](./Delphi%20%28Ford%29) · [Isuzu](./Delphi%20%28Isuzu%29) · [Ssang Young](./Delphi%20%28Ssang%20Young%29) |
| **Delphi 21.06** | [Mercedes Benz](./Delphi%2021.06%20%28Mercedes%20Benz%29) |
| **Delphi 50.05** | [Mercedes Benz](./Delphi%2050.05%20%28Mercedes%20Benz%29) |
| **Delphi 50.06** | [Mercedes Benz](./Delphi%2050.06%20%28Mercedes%20Benz%29) |
| **Delphi DCM 1.2** | [Citroen](./Delphi%20DCM%201.2%20%28Citroen%29) · [Dacia](./Delphi%20DCM%201.2%20%28Dacia%29) · [Peugeot](./Delphi%20DCM%201.2%20%28Peugeot%29) · [Renault](./Delphi%20DCM%201.2%20%28Renault%29) |
| **Delphi DDCR CR-U** | [Hyundai](./Delphi%20DDCR%20CR-U%20%28Hyundai%29) · [Kia](./Delphi%20DDCR%20CR-U%20%28Kia%29) |
| **Delphi HSFI 2.1** | [Holden](./Delphi%20HSFI%202.1%20%28Holden%29) · [Opel](./Delphi%20HSFI%202.1%20%28Opel%29) · [Vauxhall](./Delphi%20HSFI%202.1%20%28Vauxhall%29) |
| **Delphi HSFI 2.4** | [Holden](./Delphi%20HSFI%202.4%20%28Holden%29) · [Opel](./Delphi%20HSFI%202.4%20%28Opel%29) · [Vauxhall](./Delphi%20HSFI%202.4%20%28Vauxhall%29) |
| **Delphi HSFI 2.5** | [Opel](./Delphi%20HSFI%202.5%20%28Opel%29) |
| **Delphi HSFI C** | [Holden](./Delphi%20HSFI%20C%20%28Holden%29) · [Opel](./Delphi%20HSFI%20C%20%28Opel%29) · [Vauxhall](./Delphi%20HSFI%20C%20%28Vauxhall%29) |
| **Delphi LJ604** | [DAF Truck](./Delphi%20LJ604%20%28DAF%20Truck%29) |

## Bench wiring in 30 seconds

To read or write an ECU on the bench you only need five of its pins: **+12 V permanent (KL30)**, **+12 V ignition (KL15)**, **ground (KL31)**, and **CAN-High / CAN-Low** (or K-line on older units). Use a current-limited 12 to 13.8 V supply and check every pin with a multimeter before you power up. The full guide is on [Ocsaly](https://ocsaly.com/ecu-pinouts/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_bench).

## Free tools for the next step

They run in the browser and need no account.

- [OBD2 port tester](https://ocsaly.com/tools/obd2-port-tester/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tool_port): the scanner will not connect? Enter what you measure on the port and see what it means
- [UDS and OBD2 message decoder](https://ocsaly.com/tools/uds-obd2-decoder/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tool_uds): paste CAN frames or scan tool output and read every byte, for example why the ECU answered `7F 22 31`
- [CAN log viewer](https://ocsaly.com/tools/can-log-viewer/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tool_log): compare two logs and find the message that changed
- [Voltage drop calculator](https://ocsaly.com/tools/wire-voltage-drop-calculator/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_tool_drop): pick the right wire size, or find a bad cable or ground from your readings
- [CAN bus fault codes](https://github.com/typhoniks/can-bus-fault-codes): what U codes mean and what to test first

## Learn the skill behind the pinout

A pinout shows where the wires go. The **[Car Electronics & Car Hacking: Diagnose, Fix and Hack](https://ocsaly.com/courses/can-bus-hacking/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_course)** course teaches what they do: test sensors and wiring, read the car's network and find faults with simple do-it-yourself tools.

## More ECU pinouts

- [Bosch ECU pinouts](https://github.com/typhoniks/Bosch-ECU-Pinout) (EDC17, EDC7, ME, M)
- [Siemens ECU pinouts](https://github.com/typhoniks/Siemens-ECU-Pinout) (SID, Simos, MSD/MSV, SIM, EMS, PPD)
- [GM ECU pinouts](https://github.com/typhoniks/GM-ECU-Pinout) (LS engines: 0411/P01 and P59)
- [All ECU pinouts in one place: ocsaly.com/ecu-pinouts](https://ocsaly.com/ecu-pinouts/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_more)
- [UDS and OBD2 reference](https://github.com/typhoniks/uds-obd2-reference): negative response codes, services, DIDs and PIDs, with a Python decoder

## Found a mistake or have a pinout to add?

[Open an issue](../../issues) with the ECU name and what is wrong. Every report makes the collection better for the next technician.

---

Maintained by [Ocsaly Academy](https://ocsaly.com/?utm_source=github&utm_medium=readme&utm_campaign=ecu_pinouts&utm_content=delphi_footer). If this collection saved you time, give it a ⭐ so other technicians can find it.
