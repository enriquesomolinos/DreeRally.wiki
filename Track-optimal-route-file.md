The file TRX_OHI.DAT file contain the best route to choose for IA drivers for each [VAI zone](Track-zones-file)

The size of this files are 1024 bytes but the most part of the file is not used because the vai zones defined in a circuit is less than 20, so normally we don't need to read more than 80 bytes.

| Offset (byte) | Size (bytes) | Information
|-----          |-----         |-----  
|0              | 4            | Recomended route of the VAI zone 0
|4              | 4            | Recomended route of the VAI zone 1
|8              | 4            | Recomended route of the VAI zone 2
|12             | 4            | Recomended route of the VAI zone 3
|n*4            | 4            | Recomended route of the VAI zone n

All of this routes are defined in the file [TRX-LR1.BPK](Track-ia-routes-file)