# Trackpoint
labret between YU keys https://github.com/alonswartz/trackpoint/blob/master/README.md

capacitive touch sensor on labret to toggle mouse layer

- http://ww1.microchip.com/downloads/en/DeviceDoc/AN2934-Capacitive-Touch-Sensor-Design-Guide-00002934A.pdf
- https://www.instructables.com/id/How-To-Use-Touch-Sensors-With-Arduino/

# Wireless
## Mitosis 
[Mitosis](https://github.com/reversebias/mitosis-hardware) pioneered the QMK wireless functionality.

Interesting in it's design is that it's not using a matrix scan but uses the 28? available pins on the wireless board to directly query each key. This negates the need for diodes and matrix scanning.

## Redox Wireless
[Redox wireless](https://github.com/mattdibi/redox-keyboard/tree/master/redox-w) has a simpler receiver design. Because of the number of keys on the keyboard it requires a scan matrix.

It uses a battery holder instead of Mitosis' funky two-pcb-stack.

See the build log for more information: https://hackaday.io/project/160610-redox-keyboard/log/157837-redox-codename-ultron-pt14

# Key layout
I make most mistakes typing with the numbers row. I think I don't need the 4th row when making smart use of layers. 

## Pinky3
[Pinky3](https://github.com/tamanishi/Pinky3/) uses a cool combination of MX-style switches with low-profile Kailh switches for the thumbs.

## Kyria
The [Kyria keyboard](https://thomasbaart.nl/2019/11/28/splitkb-com-and-the-kyria/) has a more aggressive pinky stagger and support for encoders in multiplace places.

# Encoders
Will encoders work with wireless?

# Hotswap inserts
Like the [pinky3](https://github.com/tamanishi/Pinky3)
