*BrewMapTool* extracts 10 images from `scmap` files; 5 of which `raw` files. The following are the properties of the textures from *Snoey Triangle*, a 512×512 ogrid map (~10&nbsp;KM), in the order they appear within the `scmap` binary. The non-`raw` images don't have to be a specific size, however the texture masks will get resized to the listed values. The preview image can be any format that the UI can handle, including `jpg`, `png`, `bmp`, `tga`, and `dds`.

## Preview image
![previewImage](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/48b2fbc3-771e-4aea-b7ae-3f3b322f4210)
* **Filename**: `previewImage.dds`
* **Dimensions**: `256`×`256`
* **Format**: RGB Uncompressed – 32 Bits

## Heightmap
![heightmap](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/5760aba7-d3a1-4881-9ab9-bea008d97ffc)
* **Filename**: `heightmap.raw`
* **Dimensions**: `size+1`×`size+1`
* **Format**: 1 Channel – 16 Bits little-endian (IBM PC)

## Normal map
![normalMap](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/c2f96d5a-62a8-4ee5-aaf2-9e434925c804)
* **Filename**: `normalMap.dds`
* **Dimensions**: `size`×`size`
* **Format**: RGBA DXT5/BC3
* **Note**: This file is unused, and neither the repacker nor game require it, but some other tools assume it exists.

## Texture mask 1
![textureMaskLow](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/1f7666ca-7345-469f-be65-4b4bd2df4df9)
* **Filename**: `textureMaskLow.dds`
* **Dimensions**: `size/2`×`size/2`
* **Format**: RGBA Uncompressed – 32 Bits

## Texture mask 2
![textureMaskHigh](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/d0d01447-3e79-4f97-94fe-63c4875a63c7)
* **Filename**: `textureMaskHigh.dds`
* **Dimensions**: `size/2`×`size/2`
* **Format**: RGBA Uncompressed – 32 Bits

## Water map
![waterMap](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/79baa020-a153-4551-9855-b4c2f98d3dab)
* **Filename**: `waterMap.dds`
* **Dimensions**: `size/2`×`size/2`
* **Format**: RGBA DXT5/BC3

## Water foam mask
![waterFoamMask](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/42f41c15-5862-420a-acd2-b09f951b3458)
* **Filename**: `waterFoamMask.raw`
* **Dimensions**: `size/2`×`size/2`
* **Format**: 1 Channel – 8 Bits

## Water flatness
![waterFlatness](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/8e8a4d4f-4243-42d8-b4ac-e192f135d5ab)
* **Filename**: `waterFlatness.raw`
* **Dimensions**: `size/2`×`size/2`
* **Format**: 1 Channel – 8 Bits

## Water depth bias mask
![waterDepthBiasMask](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/2ebff047-ff56-4975-bf88-39d46f2efc76)
* **Filename**: `waterDepthBiasMask.raw`
* **Dimensions**: `size/2`×`size/2`
* **Format**: 1 Channel – 8 Bits

## Terrain type
![terrainType](https://github.com/The-Balthazar/BrewMapTool/assets/11473693/7bbb3b18-d5e2-4ec4-801f-859350076594)
* **Filename**: `terrainType.raw`
* **Dimensions**: `size`×`size`
* **Format**: 1 Channel – 8 Bits