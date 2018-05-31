| Offset (byte)| Size (bytes)| Information  
|-----         |-----        |-----
|0             |4               |ima/mas file height or width
|4             |4            |ima/mas file height or width
|8             |4           | vai file zones
|12           |4*3         | driver 1 start position w /driver 1 start position h /driver 1 start rotation
|24           |4*3         | driver 2 start position w /driver 2 start position h /driver 2 start rotation
|36           |4*3         | driver 3 start position w /driver 3 start position h /driver 3 start rotation
|48           |4*3         | driver 4 start position w /driver 4 start position h /driver 4 start rotation
|60           |16*2*4       | 16 points (each point have w and h). Points where powerups can be placed
|188           |20*4*4       | 20 pedestrians : position w / position h / ? / ? (probably rotation)