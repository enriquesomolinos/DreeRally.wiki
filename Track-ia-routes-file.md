Originally, this files (TRX_LR1.BPK) apperas to be a mask to apply to the circuit, but this file contains a set of routes to complete a circuit lap.

This file, as all bpk files, is crypted. Once decripted, this file is a matrix[circuitHeight/4][circuitWidth/4]. Each point contains an integer value from 0 to 255. If you select all points that contains the 0 value, you will obtain a route to complete the lap.

The original game had a few tests to determine if the IA driver needs to turn left or right based on this.