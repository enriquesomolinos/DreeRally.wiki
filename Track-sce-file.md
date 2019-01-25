This file contains information about the 3d objects and textures or each circuit

| Offset (byte) | Size (bytes) | Information
|-----          |-----         |-----  
|0              | 4                         | number of 3d objects (n3dobjs)
|4              | 3152 * (n3dobjs)          | the 3d objects array
| 3152 * (n3dobjs) +4              | 4      | number of textures (nTex)
|  3152 * (n3dobjs) +4 +4                | 44 *  (nTex)           | textures metadata information
|  3152 * (n3dobjs) +4 +4  +44 *  (nTex)               | 300000 or  390000          | plain textures

## 3d Object structure 

| Offset (byte) | Size (bytes) | Information
|-----          |-----         |-----  
|0              | 4            | number of points
|4              | 4            | number of triangles

|8              | 4            | position x
|12             | 4            | position y
|16             | 4            | plain textures
|20             | 4            | dimension multiplier
|24             | 4            | position x in the screen. It's constantly recalculated
|28             | 4            | position y in the screen. It's constantly recalculated
|32             | 4            | not used
|36             | 4            | related 3d object id
|40             | 4            | related polygon of the 3d object defined in the previous entry



	short  dword_4B4328[150]; // idb
	int dword_4B4454[75]; // weak
	int dword_4B4580[75]; // weak
	int dword_4B4580[4]; // weak


	int dword_4B46BC[100]; // weak  924  1 point index
	int dword_4B484C[100]; // weak  //+1324 2 point index
	int dword_4B49DC[100]; // weak  1724 3 point index
	char dword_4B4B6C[400]; // idb 404 hast el siguiente color de los poligonos
	int unk_4B4CFC;  //posicion donde pintar el poligoo
	int unk_4B4D00; // weak posicion donde pintar el poligono
	int dword_4B4D04; // weak  //3152* 100 vueltas  parece ancho donde empezar a pintar respecto de donde estas, por eso se recalcula
	int dword_4B4D08; // weak parece alto donde empezar a pintar desde donde estas , por eso se recalcula
	int dword_4B4D0C[75]; // weak
	int dword_4B4E38[75]; // weak
	int dword_4B4F64; // 0 si se ve en pantalla 1 si no 
	int dword_4B4F68; // weak paraece el area que ocupa el poligono width*width + height*height
	int dword_4B4F6C; // weak

## Texture structure 

| Offset (byte) | Size (bytes) | Information
|-----          |-----         |-----  
|0              | 4            | texture width
|4              | 4            | texture height
|8              | 4            | position x
|12             | 4            | position y
|16             | 4            | plain textures
|20             | 4            | dimension multiplier
|24             | 4            | position x in the screen. It's constantly recalculated
|28             | 4            | position y in the screen. It's constantly recalculated
|32             | 4            | not used
|36             | 4            | related 3d object id
|40             | 4            | related polygon of the 3d object defined in the previous entry



