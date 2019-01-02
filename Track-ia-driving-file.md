The TRX_DRV.DAT contains the information to know the max speed and the max turn angle for IA drivers. This values are determined for each VAI zone.

| Offset (byte)  | Size (bytes) | Information
|-----           |-----         |-----  
|0               | 4            | max base velocity for the VAI zone 0
|4               | 4            | max base velocity for the VAI zone 1
|8               | 4            | max base velocity for the VAI zone 2
|12              | 4            | max base velocity for the VAI zone 3
|...             | ..           | ...
|400             | 4            | max turn angle for the VAI zone 0
|404             | 4            | max turn angle for the VAI zone 1
|408             | 4            | max turn angle for the VAI zone 2
|412             | 4            | max turn angle for the VAI zone 3