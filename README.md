# Lab Equipment Return Reminder

A desktop station monitors one laboratory equipment kit. An Arduino Uno R3 reads an FSR-400 force sensor beneath the kit, shows its status on a 16×2 LCD, and sounds a brief alert after five seconds of continuous absence.

**Course** · Computer Engineering Drafting and Design (CpEDD)  
**Hardware design** · KiCad 10.0  

## Team and contributions : THE DEBUGGERS   
| Member's Name  | Personal Contributions  |
|---|---|
| 1. Alexa S. De Lumen - Team Leader | Planned the proposed project design and prepared the written documentation, including the problem statement, user notes (role-play), requirements, proposed solution ideas and selection, key calculations, test results, improvements, and limitations. Generated the final Bill of Materials (BOM) and footprints, finalized all technical drawings (context diagram, block diagram, and flowchart) using draw.io and the schematic using KiCad, completed the presentation materials and submission files, and monitored the team's weekly progress. |
| 2. John Carlo S. Lisay - Member #1 | Designed the schematic and printed circuit board (PCB) using KiCad, simulated the equipment return reminder using TinkerCad, revised the design from the schematic to the PCB layout, and finalized the components to be used and footprints. |
| 3. Alyza Mae P. Llanera - Member #2 | Drafted the initial flowchart and finalized the estimated cost of the proposed project. |
| 4. Marineth S. De Castro - Member #3 | Drafted the initial block diagram and reviewed the initial estimated cost of the proposed project. |
| 5. Mary Franz A. Arevalo - Member #4 | Drafted the initial context diagram and prepared the hand-drawn schematic diagram. |

## How it works

| Kit state | What the user sees or hears |
|---|---|
| Present | The green LED lights and the LCD shows PRESENT. |
| Removed | The yellow LED lights and the LCD shows ABSENT while the five-second timer runs. |
| Overdue | The red LED lights, the LCD counts elapsed overdue time, and the buzzer has a one-second sound budget. |
| Acknowledged | Pressing ACK while sound time remains pauses the buzzer for ten seconds. The red LED stays on. Any remaining sound time resumes after the pause. |
| Returned | A stable present reading clears the overdue state and restores the green indicator. |

## Run the Arduino demo

1. Wire the Uno according to the project schematic. The FSR and its resistor form a divider between 5 V and ground, with their junction connected to analog input A1.
2. Open `EquipmentReturnReminder.ino` in the Arduino IDE. Select **Arduino Uno** and the connected port, then upload. The sketch uses the LiquidCrystal and EEPROM libraries.
3. Open Serial Monitor at **9600 baud**. For the first calibration, apply the **5 N** reference load and send **C**. The Uno saves the sensor reading in EEPROM for subsequent starts.
4. Remove the load. After the absence stabilizes, the yellow LED should turn on. Five seconds later, check for the red LED, the overdue counter and the brief tone. Press ACK during the tone to test acknowledgement.
5. Replace the reference load and check for PRESENT. To change the absence interval, edit `overdueSeconds` in the sketch.

## Uno pin map

| Function | Arduino Uno pin |
|---|---|
| FSR divider output | A1 |
| ACK button to ground, internal pull-up enabled | D3 |
| Green, yellow and red LEDs | D4, D5 and D6 |
| Buzzer transistor driver | D7 |
| LCD RS and E | D8 and D9 |
| LCD DB4, DB5, DB6 and DB7 | D10, D11, D12 and **A0** |

## Hardware files

Open `CpeDD.kicad_pro` in KiCad. Keep `CpeDD.kicad_sch`, `CpeDD.kicad_pcb`, `sym-lib-table`, `fp-lib-table` and the `FSR-400/` folder together. The library tables use project-relative paths. Include the Arduino sketch in its `EquipmentReturnReminder/` folder.

## Simulate in TinkerCad
First, open or copy this link to simulate: https://www.tinkercad.com/things/kV0RfjJg9JM/editel?returnTo=%2Fdashboard&sharecode=QjZRHw6yM_gpyncR8Jd-Urf0wpc_RDYTVOSd404OBC0&fbclid=IwY2xjawWB4B5leHRuA2FlbQIxMQBwZG9mA3NydGMGYXBwX2lkATAAAR_NzzKKYz1shBS8CQwltGgUp5TQdC04bBPkgzNUte9riMY1W7N9Gces8Mpqww_aem_QaTIm2KlOemsuIM4Kufv3g 

- Once the TinkerCad is open, click the **Start Simulation**. Set the force sensor to 5 Newtons. Next, click **Code** and then **Serial Monitor** at the bottom of the screen. Type "**C**" in the Serial Monitor to simulate the device's performance. (Exact 5.09 N is **PRESENT**, 5.09 above and lower is **ABSENT/WAITING**, and wait for 10 seconds to test the **OVERDUE** status, which is indicated by a buzzer sound). You can then simulate the performance of the device and observe how it responds to different conditions.

This completes the simulation process and allows you to test the device's intended functions and indicators.

## Known limitations and verification

- **Sensor calibration.** The current sketch recognizes the kit when its ADC reading exactly matches the saved reference for 250 ms. Small variations in load or placement can make a physically present kit register as absent.
- **Divider value.** The component list gives R5 as **10 kΩ**. The sketch's wiring comment gives **1 kΩ**. Record the resistance used in the prototype and calibrate with that resistor installed.
- **Power interruption.** Calibration survives a restart. The absence timer starts fresh after the sensor is checked again.
- **Evidence for the release.** Add dated ERC and DRC reports, simulation or breadboard results, and Gerber/drill inspection evidence from the revision being submitted.

**The Team's Note:** The final write-up (editable and pdf files), BOM in excel and pdf file including the footprints, and presentation tool is attached in **CpEDD_TeamDebuggers_ReturnReminder** folder.
