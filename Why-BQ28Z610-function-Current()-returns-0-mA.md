Custom driver for the BQ28Z610 device was connected directly via I2C. It is possible to obtain non-zero values from functions Voltage(), Temperature() and other. Charging and Discharging are allowed, current flow can be seen on the ammeter, but functions "0x0C/0D Current()" and "0x14/15 AverageCurrent()" always return [0x00, 0x00].

1. You may try increase actual current up to 1 A. It is possible that your device doesn't see too low current.
2. If nothing else helps, you should check your hardware circuit and test the sense resistor (Rsense). To do this, pass some current through it and measure the voltage across it in millivolt fractions.

For example, Rsence = 2m0 (2 milliohms). So current 1 A will produce 2 mV on it: "1 A * 2 mO = 2 mV".

To avoid damaging the electronics while testing, you need to:

1. Disconnect load and charger.
2. Take constant current source, at least 1 A, bigger - better.
3. Take some load. You may use adjustable load to control the current.
4. Take millivoltmeter, which can show fractions of the millivolt, or just microvoltmeter.
5. Connect "**current source +**" and + of the load.
6. Connect "**load-**" to the "**B-**" terminal.
7. Connect "**current source -**" to the "**P-**" terminal (charger/load negative connection).
8. Read voltage on the sense resistor on the test pins: "**TB-**" and "**TP-**" - it should correspond to the current.
9. Change current and read voltage again - it should be changed as well.
10. Reverse polarity of the current source - voltage on the _Rsense_ resistor should become negative as well.

<img src="https://github.com/asilichenko/jbl-xtreme2-bms/assets/1503214/0d839aeb-eeeb-416d-b1f5-bd18a3acb4b0" alt="test-rsense-circuit" width="600"/>
<br/>
<img src="https://github.com/asilichenko/jbl-xtreme2-bms/assets/1503214/db96bc45-64db-4523-ba64-697bb859bd20" alt="test-rsense-scheme" width="600"/>

If the voltage is 0, then check your main circuit and try to clean it a little bit and remove any stickers - perhaps during production, sense resistor connections were shorted.

If the voltage is correct then build another test circuit:

1. Connect the _battery_ to the **BAT** terminals.
2. _Temporarily short_ terminals **BAT+** and **PACK+** to activate the microchip.
3. Connect the _load_ to the **PACK** terminals.
4. Read voltage on the _sense resistor_ - it should correspond to the current.
5. Change current and read voltage again - it should be changed as well.

<img src="https://github.com/asilichenko/jbl-xtreme2-bms/assets/1503214/8fc0992f-7943-4bde-85df-fe99d79163a0" alt="test-rsense-circuit2" width="600"/>
<br/>
<img src="https://github.com/asilichenko/jbl-xtreme2-bms/assets/1503214/538bbcdb-7a7b-4581-9f1c-d3ae20a4d877" alt="test-rsense-scheme2" width="600"/>

If the voltage is 0 this time then the problem is in the microchip, the possibly it's a software issue, maybe it shorts the sense resistor by some configuration - but it was not my case, so I cannot confirm or deny if such a case possible.

Was used microchip BQ28Z610 at the battery pack from "JBL Xtreme 2", with the Device Name from the Data Flash: "ID1019-A-M26-28z610".

## Resources

* BQ28Z610 Technical Reference Manual (Texas Instruments): [https://www.ti.com/lit/ug/sluua65e/sluua65e.pdf](https://www.ti.com/lit/ug/sluua65e/sluua65e.pdf)
