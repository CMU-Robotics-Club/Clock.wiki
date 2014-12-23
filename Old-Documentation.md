The LEDBar is also known as the clock. It hangs above the electronics bench and provides the current time and date.

The clock is secured to the rail across the top shelf bolts. It actually hangs on the two bolts. You need to loosen the nuts a little (don't take them off) and you can lif the clock off the bolts. To access the electronics, remove the red plastic sheet on the front, then pull on the green pcb containing the led matrix. The control electronics should slide out with the board.

The board is powered by a nearby computer power supply. 12V and 5V power is routed to the terminal box inside the grey project box and then out the other side to the ledbar. We currently only use the 5V rail as the ledbar runs both the leds and the control electronics on 5V.

We send commands over rs232. Acceptable commands are the ascii characters. We only support the displayable symbols on the keyboard and do not go beyond 'z'. Newlines clear the screen. There are also escape characters to move the cursor by passing the escape character and then the x position you would like to be, 1 indexed.

There are 96 collumns and 7 rows on the matrix. We utilize the upper 7 bits, leaving the 0th bit for enable/disable (1/0) of the column. The shifting in 96 1's or 0's to enable or disable the column. Then a row is selected. This lights up the row according to the mask that was clocked in along the 0th bit. This is repeated 7 times, 1 for each row as fast as possible. This effectively turns each row on one at a time in fast succession, leading to a persistence of vision effect.

When we receive a ascii char over 232, we do a lookup in the character map onboard the chip. This provides us with 5 bytes. Each byte correlates to a column that the character will take up. The byte is essentially a bitmask of the leds that are turned on for that column. We take the 5 bytes and write them to the buffer that contains the entire 96 character array. We use this array to decide if the led should be on for a particular column.

The hardware afaik is unknown. It is a series of shift registers and mosfets to power the LEDs. The clocking is done manually by a clock pin.

The control hardware is currently a custom built ATMega168 with a MAX232 on a perfboard. There are several issues with the implementation which can improved. See the outstanding redmine ticket regarding improvements to the ledbar.

The code is hosted in the officers repository under "ledbar". The code to display the date (run on the computer, currently the main roboclub server) is located in the same repository under "doord". They are both written in C, the first for avr and the second for x86.