This file contains information about the 3d objects and textures or each circuit

| Offset (byte) | Size (bytes) | Information
|-----          |-----         |-----  
|0              | 4                         | number of 3d objects (n3dobjs)
|4              | 3152 * (n3dobjs)          | the 3d objects array
| 3152 * (n3dobjs) +4              | 4      | number of textures (nTex)
|  3152 * (n3dobjs) +4 +4                | 44 *  (nTex)           | textures metadata information
|  3152 * (n3dobjs) +4 +4  +44 *  (nTex)               | 300000 or  390000          | plain textures