# Lab Equipment Return Reminder

A desktop station monitors one laboratory equipment kit. An Arduino Uno R3 reads an FSR-400 force sensor beneath the kit, shows its status on a 16×2 LCD, and sounds a brief alert after five seconds of continuous absence.

**Course** · CpEDD  
**Hardware design** · KiCad 10.0  
**Team and contributions** · [Pa add nalang dito teh yung mga contribution nila]  
Carlo- designed the printed circuit board (PCB) and simulated the equipment return reminder. 
**Design revision** · [Enter the revision shared by the schematic, PCB and fabrication exports.]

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

## Known limitations and verification

- **Sensor calibration.** The current sketch recognizes the kit when its ADC reading exactly matches the saved reference for 250 ms. Small variations in load or placement can make a physically present kit register as absent.
- **Divider value.** The component list gives R5 as **10 kΩ**. The sketch's wiring comment gives **1 kΩ**. Record the resistance used in the prototype and calibrate with that resistor installed.
- **Power interruption.** Calibration survives a restart. The absence timer starts fresh after the sensor is checked again.
- **Evidence for the release.** Add dated ERC and DRC reports, simulation or breadboard results, and Gerber/drill inspection evidence from the revision being submitted.
