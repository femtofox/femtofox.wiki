![pinout](../blob/main/assets/images/femtofox_pinout.png?raw=true)
```
|Pin #|Pin ID |Function      |Luckfox |Pin #|Pin ID |Function      |
|-----|-------|--------------|--------|-----|-------|--------------|
|1    |VBus   |5V in/out     |        |22   |1V8    |1.8V out      |
|2    |GND    |              |        |21   |GND    |              |
|3    |3V3    |3.3V out      |        |20   |4C1    |1v8 IO, SARADC|
|4/42 |1B2    |Debug UART2-TX|        |19   |4C0    |1v8 IO, SARADC|
|5/43 |1B3    |Debug UART2-RX|        |18/4 |0A4    |3v3 IO        |
|6/48 |1C0    |CS0, IO       |        |17/55|1C7    |IRQ, IO       |
|7/49 |1C1    |CLK, IO       |        |16/54|1C6    |BUSY, IO      |
|8/50 |1C2    |MOSI, IO      |        |15/59|1D3    |i2c SCL       |
|9/51 |1C3    |MISO, IO      |        |14/58|1D2    |i2c SDA       |
|10/52|1C4    |UART4-RX      |        |13/57|1D1    |UART3-RX, NRST|
|11/53|1C5    |UART4-TX      |        |12/56|1D0    |UART3-TX, RXEN|

Pin ID explanation: **1C6** = GPIO bank **1**, group **C**, pin **6**.
In Meshtasticd's config.yaml we use GPIO bank 1, and subtract 32 from the pin number.


┌──────────┬────┬─────┬────┬───────────────┬───┬───────────────┐
│◯︎:♥KILL ●│●   │USB-C│   ●│●       PWR-IN │+ -│ 3.3-5V      ◯︎│
├───────┐ ●│●   └─────┘   ●│●              └───┘               │
│ USB-C │ ●│●             ●│●  ┌─────────────────────────────┐ │
│ PWR ♥ │ ●│●   LUCKFOX   ●│●  │       ┌─────────────┐       │ │
│ DEBUG │ ●│●  PICO MINI  ●│●  │       │             │       │ │
├───────┘ ●│●             ●│●  │       │             │       │ │
├───┐     ●│●   FOXHOLE   ●│●  │   E   │             │       │ │
│ ● │GND  ●│●             ●│●  │   2   │ E22-900M22S │       │ │
│ ● │3V3  ●│●             ●│●  │   2   │             │       │ │
│ ● │TX4  ●│●             ●│●  │   |   │             │       │ │
│ ● │RX4  ●│●             ●│●  │   9   │             │       │ │
├───┘      └───●─●─●─●─●───┘   │   0   └─────────────┘       │ │
│◯︎                            │   0    ┌───────────┐        │ │
├──────────────────┐           │   M    │           │        │ │
│ ● RX-            │ I2C GROVE │   3    │   SEEED   │        │ │
│ ● RX+            │ ┌───────┐ │   0    │WIO  SX1262│        │ │
│ ● GND  ETHERNET  │ │● ● ● ●│ │   S    │           │        │ │
│ ● TX-            │ ╞═══════╡ │        └───────────┘        │ │
│ ● TX+            │ │● ● ● ●│ │                             │ │
├──────────────────┘ └───────┘ └─────────────────────────────┘ │
│  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ■  │
│◯︎●  ●  ●  ●  ●  ●  ♥  ♥  ♥  ●  ●  ♥  ♥  ●  ●  ●  ●  ●  ●  ●◯︎│
└──────────────────────────────────────────────────────────────┘
               R              M  M                              
   G           X        G  C  I  O  3           G     S  S  3   
   N           E        N  L  S  S  V           N     C  D  V   
   D           N        D  K  O  I  3           D     L  A  3   
   ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ●  ■
   ●  ●  ●  ●  ●  ●  ♥  ♥  ♥  ●  ●  ♥  ♥  ●  ●  ●  ●  ●  ●  ●  
   C  B  I  G  G  G  G  S  S     G  R  T  G  R  R  T  G  5  5   
   S  U  R  N  P  N  P  R  R     N  X  X  N  S  X  X  N  V  V   
   0  S  Q  D  I  D  I  A  A     D  2  2  D  T  4  4  D         
      Y        O     O  1  0                           
♥ Denotes Pro features                                          
On Community Edition, PWR/DEBUG USB-C replaced by 4pin UART2.   
PWR/DEBUG USB-C also carries serial with no adapter needed.     
KILL: add PWR switch or thermal cutoff/fuse & remove resistor.
```

## Quick reference for hat pinout
| Pin# | GPIO | Pin Name | Description |   |   | Pin# | GPIO | Pin Name | Description |
|------|------|----------|-------------|---|---|------|------|----------|-------------|
| 1    |      | 3.3V     |             |   |   | 2    |      | 5V       |             |
| 3    | 2    | SDA      | (I2C)       |   |   | 4    |      | 5V       |             |
| 5    | 3    | SCL      | (I2C)       |   |   | 6    |      | GND      |             |
| 7    | 4    | Unused   |             |   |   | 8    | 14   | UART4 TX | (GPS)RX     |
| 9    |      | GND      |             |   |   | 10   | 15   | UART4 RX | (GPS)TX     |
| 11   | 17   | Unused   |             |   |   | 12   | 18   | NRST     | (LoRa)      |
| 13   | 27   | Unused   |             |   |   | 14   |      | GND      |             |
| 15   | 22   | Unused   |             |   |   | 16   | 23   | UART2TX  | Pro         |
| 17   |      | 3.3V     |             |   |   | 18   | 24   | UART2RX  | Pro         |
| 19   | 10   | MOSI     | (LoRa) SPI  |   |   | 20   |      | GND      |             |
| 21   | 9    | MISO     | (LoRa) SPI  |   |   | 22   | 25   | Unused   |             |
| 23   | 11   | CLK      | (LoRa) SPI  |   |   | 24   | 8    | Unused   |             |
| 25   |      | GND      |             |   |   | 26   | 7    | Unused   |             |
| 27   | 0    | Unused   |             |   |   | 28   | 1    | Unused   |             |
| 29   | 5    | RXEN     |             |   |   | 30   |      | GND      |             |
| 31   | 6    | Unused   |             |   |   | 32   | 12   |          |             |
| 33   | 13   | Unused   |             |   |   | 34   |      | GND      |             |
| 35   | 19   | Unused   |             |   |   | 36   | 16   | IRQ      | (LoRa)      |
| 37   | 26   | Unused   |             |   |   | 38   | 20   | BUSY     | (LoRa)      |
| 39   |      | GND      |             |   |   | 40   | 21   | CS       | (LoRa)      |

## Other pinouts
![pinout](../blob/main/assets/images/luckfox_pinout.png?raw=true)
![pinout](../blob/main/assets/images/luckfox_pico_mini_original_wiring_diagram.jpg?raw=true)