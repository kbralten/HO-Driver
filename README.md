# HO Driver
DC Motor Driver based on `A3959SB-T`

This is based on the PDIP version of the chip, but the schematic is replicable to the SMD versions.

## Major Blocks
There are two major blocks plus a support:

1. The **PWM generator** is based on a `555` and outputs a variable duty cycle signal as the ratio of resistance on Var1 changes. Connect a suitably large linear pot to `Var1` (e.g. 10k).
2. The **motor driver** is based around the `A3959` chip. Current limit/sensing is handled by a bank of 5 1R resistors in parallel. Adjust as needed.
    - There are strapping resistors in `R10`/`R11` that select between Fast and Slow modes for EXT_MODE by either strapping to ground or to VDD - _populate only one of them_.
    - There is a pin connection for a switch on `SW1` which controls the motor direction.
3. There is a basic `7805` based voltage regulator to create the digital VDD off the input voltage.

<img width="1751" height="1162" alt="image" src="https://github.com/user-attachments/assets/e1307f62-869a-431d-80b1-afdad2b8ff1c" />
