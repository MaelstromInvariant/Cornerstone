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
- Two 33pf capacitors for the oscillator (The value of these capacitors depend on the clock specification)
- Flash
- Eight 0.1uf decoupling capacitors and one 1uf capacitor is distributed between 3v3 and GND to smoothen the  3v3power signals
- Two 0.1uf decoupling capacitors and one 1 uf capacitor are distributed between the 1v1 and GND rail for supply decoupling the 1v1 signal(the RP2040 uses a 3v3 supply, however, it's internal regulator generates approximately 1.1 V for its internal core circuitry)
- Two 5.1k resistors to pull down the CC pins(this is required for Type-C)
- An NCP 1117 3v3 in SOT 223 package, This is an LDO and it dissipates excess power as heat 
- Two 10uf bulk capacitors to handle the high voltage ripples while stepping down the voltage


# PCB Design and Schematics


<img width="1532" height="827" alt="image" src="https://github.com/user-attachments/assets/d50e9098-209d-4a03-a5c2-935734dfc04e" />









# Pinout

<img width="798" height="817" alt="image" src="https://github.com/user-attachments/assets/fb1bbdc8-1c72-4328-8653-845ce07d7d3f" />










# Setting up 












# Images











# References and Credits

