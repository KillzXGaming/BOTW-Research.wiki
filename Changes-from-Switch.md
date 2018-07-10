Changes
- Textures use the new BNTX file format (Container for textures). These are usually an embedded file in a bfres.
- Tex2 no longer used. Combined into one bfres
- Bfres has significant changes with different data types, some parts restructured, memory pool, relocation table, render state and FTEX section removed, and all mat anims in one section (FMAA). 
- BARS is an endianness change. Can easily be detected by "0xFFFE" part in the file.
- BFWAV is an endianness change. 
- BFSTM is an endianness change.



Tools
- [Smash Forge](https://github.com/KillzXGaming/Smash-Forge). Can preview bfres and bntx files from Switch. 
- [BNTX Editor](https://github.com/aboood40091/BNTX-Editor). Can preview and edit bntx textures.
- [BFRES_Vertex.py](https://gamebanana.com/tools/6402). Can inject models aslong as they are under or equal to the original poly/vertex count. Limitations will be removed when rebuilding is done. Forge will soon replace this method. 
- [BARS extractor by Masterf0X](https://github.com/masterf0x/BARSViewer). Extractors sounds in bfwav format- [BARS extractor 