# Reworks

## ESP-01

### Issue
The RX and TX are flipped on the module footprint

### Solution
Cut traces and flywire routing

![ESP-01](https://github.com/Elipsit/STM32-ROMI/blob/master/Altium/Reworks/Rework%20Pics/1-ESP-01.jpg)

## PWM Right Channel

### Issue
The encoder channels were connected to timer interrupts when they should have been connected to encoder pins. Since all pins are in use this caused a bunch of reworks. PWMR was moved because of this.

### Solution
description soon

![PWM Right Motor](https://github.com/Elipsit/STM32-ROMI/blob/master/Altium/Reworks/Rework%20Pics/3-PWMR_PCB.png)