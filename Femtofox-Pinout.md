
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
|10/52|1C4    |UART4-TX      |        |13/57|1D1    |UART3-RX, NRST|
|11/53|1C5    |UART4-RX      |        |12/56|1D0    |UART3-TX, RXEN|

Pin ID explanation: **1C6** = GPIO bank **1**, group **C**, pin **6**.
In Meshtasticd's config.yaml we use GPIO bank 1, and subtract 32 from the pin number.

```
┌──────────┬────┬─────┬────┬───────────────┬───┬───────────────┐
│◯︎:●KILL ○︎│○︎   │USB-C│   ○︎│○︎       PWR-IN │+ -│ 3.3-5V      ◯︎│
├───────┐ ○︎│○︎   └─────┘   ○︎│○︎              └───┘               │
│ USB-C │ ○︎│○︎             ○︎│○︎  ┌─────────────────────────────┐ │
│ PWR ● │ ○︎│○︎   LUCKFOX   ○︎│○︎  │       ┌─────────────┐       │ │
│ DEBUG │ ○︎│○︎  PICO MINI  ○︎│○︎  │       │             │       │ │
├───────┘ ○︎│○︎             ○︎│○︎  │       │             │       │ │
├───┐     ○︎│○︎   FOXHOLE   ○︎│○︎  │   E   │             │       │ │
│ ○︎ │GND  ○︎│○︎             ○︎│○︎  │   2   │ E22-900M22S │       │ │
│ ○︎ │3V3  ○︎│○︎             ○︎│○︎  │   2   │             │       │ │
│ ○︎ │TX4  ○︎│○︎             ○︎│○︎  │   |   │             │       │ │
│ ○︎ │RX4  ○︎│○︎             ○︎│○︎  │   9   │             │       │ │
├───┘      └───○︎─○︎─○︎─○︎─○︎───┘   │   0   └─────────────┘       │ │
│◯︎                            │   0    ┌───────────┐        │ │
├──────────────────┐           │   M    │           │        │ │
│ ○︎ RX-            │ I2C GROVE │   3    │   SEEED   │        │ │
│ ○︎ RX+            │ ┌───────┐ │   0    │WIO  SX1262│        │ │
│ ○︎ GND  ETHERNET  │ │○︎ ○︎ ○︎ ○︎│ │   S    │           │        │ │
│ ○︎ TX-            │ ╞═══════╡ │        └───────────┘        │ │
│ ○︎ TX+            │ │○︎ ○︎ ○︎ ○︎│ │                             │ │
├──────────────────┘ └───────┘ └─────────────────────────────┘ │
│  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ■  │
│◯︎○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ●  ●  ●  ○︎  ●  ●  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎◯︎│
└──────────────────────────────────────────────────────────────┘
                                                                
               R              M  M                              
   G           X        G  C  I  O  3           G     S  S  3   
   N           E        N  L  S  S  V           N     C  D  V   
   D           N        D  K  O  I  3           D     L  A  3   
   ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ■   
   ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ●  ●  ●  ○︎  ○︎  ●  ●  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎  ○︎   
   C  B  I  G  G  G  G  S  S     G  R  T  G  R  R  T  G  5  5   
   S  U  R  N  P  N  P  R  R     N  X  X  N  S  X  X  N  V  V   
   0  S  Q  D  I  D  I  A  A     D  2  2  D  T  4  4  D         
      Y        O     O  1  0                                    
● Denotes Pro features:                                        
On Community Edition, PWR/DEBUG USB-C replaced by 4pin UART2.   
PWR/DEBUG USB-C also carries serial with no added adapter.      
KILL: add PWR switch or thermal cutoff/fuse & remove resistor.  
```

![pinout](../blob/main/assets/images/luckfox_pinout.png?raw=true)
![pinout](../blob/main/assets/images/luckfox_pico_mini_original_wiring_diagram.jpg?raw=true)
![pinout](../blob/main/assets/images/femtofox_pinout.png?raw=true)