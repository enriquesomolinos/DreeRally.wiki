This file contains the zones that the circuit is divided. This allow to determine:

* The position in the race (more zones you visit, better position you have)
* If a rider is lapped.
* For IA drivers, if there are 2 zones of distance to the human driver, the game increments/decrements the engine power of the IA car.
* Update the drivers position in the race when a driver discover a new zone.

| Offset (byte) | Size (bytes)                        | Information
|-----          |-----                                |-----  
|0              | 10                                  | [RIX3-header](rix-header) 
| 10            | 768                                 | Circuit palette (not used in game)
| 778           | circuitHeight/4 * circuitWidth/4    | the zones

So, this file is only a matrix with values from 0 to the number of zones defined in the TRX_inf.bin file. The zone with value 1 is the initial. The value 0 defined the out of track zone.

Also circuitHeight and circuitWidth is defined in TRX_inf.bin