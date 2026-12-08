# Cornerstone
A custom devboard built with an RP2040!

This is a custom dev board built around an RP2040 in an octagonal form factor with an inbuilt WS2812 LED so you can finally make that blinking LED project!! :)
It can be programmed to control hardware and perform calculations!
I built this because I thought it'd be cool to have my own MCU board to my name :D

# Platforms Used
- KiCAD(for schematics and PCB routing)


# Features
- An RP2040 as the main SoC
- GPIO pins
- A WS2812 RGB LED for lighting up your boring projects!
- Octagonal form which looks cool and is compact!



# Specifications 

- RP2040
- An USB-C receptacle for programming and power
- A 12MHz crystal oscillator for the clock
- Two 33pf capacitors for the oscillator (the capacitance of these capacitors depends on the footprint you use, if you use the Pico oscillator you will need two 15pf capacitors)
- Flash
- eight 0.1uf decoupling capacitors and one 1uf capacitor between 3v3 and GND to smoothen the power signals
- two 0.1uf decoupling capacitors and one 1 ur capacitor between the 1v1 and GND rail to smoothen out the 1v1 signal(the RP2040 uses a 3v3 supply, however the internal voltage regulator steps it down to 1v1 because it is more efficient)
- Two 5.1k resistors to pull down the CC pins(this is required for Type-C)
- An NCP 1117 3v3 in SOT 223 package to step down the power supply to 3v3 (what we need)
- Two 10uf bulk capacitors to handle the high voltage ripples while stepping down the voltage
