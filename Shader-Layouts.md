## Setting up the mesh
You will have to set up your mesh differently depending on the shader you choose. Below you will find the different vertex layouts and parameters you can use for a given shader. Layouts that specify **BlendWeights** and **BlendIndices** require Vertex Groups (weights) to be present. Layouts that specify a **Color Layer #** require there to be # color layers present on the mesh. The same goes for UV Layers. For example, the **PNCT** layout requires 1 color layer and 1 UV layer and nothing else. The **PBB** layout requires just Vertex Groups and nothing else.

## Default Shader
### Filenames
* default.sps
* cutout.sps
* alpha.sps
* gta_default.sps
* default_noedge.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
* PBB - Position, Vertex Group
## Vehicle Mesh Shader
### Filenames
* vehicle_mesh.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Normal Spec Shader
### Filenames
* normal_spec.sps
* normal_spec_cutout.sps
* normal_spec_alpha.sps
* normal_spec_screendooralpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Trees Lod Shader
### Filenames
* trees_lod.sps
### Parameters
* Texture - DiffuseSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Trees Lod2 Shader
### Filenames
* trees_lod2.sps
### Parameters
* Texture - DiffuseSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - UseTreeNormals
* Vector - treeLod2Normal
* Vector - treeLod2Params
### Vertex Layouts
* PNCCTTTT - Position, Normal, 2 Color Layers, 4 UV Layers
* PNCTTTT - Position, Normal, 1 Color Layer, 4 UV Layers
## Spec Shader
### Filenames
* spec.sps
* spec_alpha.sps
* spec_screendooralpha.sps
* gta_spec.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Decal Shader
### Filenames
* decal.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Ped Default Shader
### Filenames
* ped_default.sps
* ped_default_cutout.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCT - Position, Vertex Group, Normal, 2 Color Layers, 1 UV Layer
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Normal Shader
### Filenames
* normal.sps
* normal_cutout.sps
* normal_alpha.sps
* normal_screendooralpha.sps
* gta_normal.sps
* water_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Tire Shader
### Filenames
* vehicle_tire.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - tyreDeformParams2
* Vector - tyreDeformParams
* Array - None
* Array - None
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Vehicle Paint4 Shader
### Filenames
* vehicle_paint4.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Normal Spec Detail Shader
### Filenames
* normal_spec_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Ped Shader
### Filenames
* ped.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Vehicle Paint1 Shader
### Filenames
* vehicle_paint1.sps
* vehicle_nosplash.sps
* vehicle_nowater.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Vector - specular2Color
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Normal Spec Decal Shader
### Filenames
* normal_spec_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Mesh2 Enveff Shader
### Filenames
* vehicle_mesh2_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specTexTileUV
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
* PBBNCTTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Normal Decal Shader
### Filenames
* normal_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Default Spec Shader
### Filenames
* default_spec.sps
* spec_const.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Emissive Shader
### Filenames
* emissive.sps
* emissive_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Interior2 Shader
### Filenames
* vehicle_interior2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - specularFresnel
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr 2tex Blend Pxm Spm Shader
### Filenames
* terrain_cb_w_4lyr_2tex_blend_pxm_spm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Texture - lookupSampler
* Vector - useTessellation
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specIntensityAdjust
* Vector - specularIntensityMultSpecMap
* Vector - specularIntensityMult
* Vector - specFalloffAdjust
* Vector - specularFalloffMultSpecMap
### Vertex Layouts
* PNCCTTTT - Position, Normal, Tangent, 2 Color Layers, 3 UV Layers
## Terrain Cb W 4lyr 2tex Blend Lod Shader
### Filenames
* terrain_cb_w_4lyr_2tex_blend_lod.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - TextureSampler_layer1
* Texture - TextureSampler_layer2
* Texture - TextureSampler_layer3
* Texture - lookupSampler
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTT - Position, Normal, 2 Color Layers, 2 UV Layers
## Vehicle Detail2 Shader
### Filenames
* vehicle_detail2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DetailSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Vehicle Shuts Shader
### Filenames
* vehicle_shuts.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Vector - bumpiness
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Paint3 Shader
### Filenames
* vehicle_paint3.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Vehicle Badges Shader
### Filenames
* vehicle_badges.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Default Tnt Shader
### Filenames
* cutout_tnt.sps
* default_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Lightsemissive Shader
### Filenames
* vehicle_lightsemissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
## Cable Shader
### Filenames
* cable.sps
### Parameters
* Texture - textureSamp
* Vector - alphaTestValue
* Vector - shader_cableEmissive
* Vector - shader_cableAmbient
* Vector - shader_cableDiffuse2
* Vector - shader_cableDiffuse
* Vector - shader_windAmount
* Vector - shader_fadeExponent
* Vector - shader_radiusScale
* Array - None
* Array - None
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Vehglass Shader
### Filenames
* vehicle_vehglass.sps
* vehicle_lights.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, 1 Color Layer, 3 UV Layers
* PNCTTT - Position, Normal, 1 Color Layer, 3 UV Layers
## Ped Hair Spiked Shader
### Filenames
* ped_hair_spiked.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - AnisoNoiseSpecSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - AnisotropicAlphaBias
* Vector - envEffFatThickness
* Vector - orderNumber
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - specularNoiseMapUVScaleFactor
* Vector - anisotropicSpecularColour
* Vector - anisotropicSpecularExponent
* Vector - anisotropicSpecularIntensity
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Normal Spec Tnt Shader
### Filenames
* normal_spec_tnt.sps
* normal_spec_cutout_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Decal Pxm Shader
### Filenames
* normal_decal_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Terrain Cb W 4lyr 2tex Blend Shader
### Filenames
* terrain_cb_w_4lyr_2tex_blend.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - lookupSampler
* Vector - useTessellation
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Default Terrain Wet Shader
### Filenames
* default_terrain_wet.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Vehglass Inner Shader
### Filenames
* vehicle_vehglass_inner.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
## Vehicle Licenseplate Shader
### Filenames
* vehicle_licenseplate.sps
### Parameters
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - PlateBgSampler
* Texture - PlateBgBumpSampler
* Texture - FontSampler
* Texture - FontNormalSampler
* Vector - DistEpsilonScaleMin
* Vector - DistMapCenterVal
* Vector - FontNormalScale
* Vector - LicensePlateFontTint
* Vector - LicensePlateFontExtents
* Vector - NumLetters
* Vector - LetterSize
* Vector - LetterIndex2
* Vector - LetterIndex1
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Glass Env Shader
### Filenames
* glass_env.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Decal Pxm Shader
### Filenames
* normal_spec_decal_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Terrain Cb W 4lyr Lod Shader
### Filenames
* terrain_cb_w_4lyr_lod.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - TextureSampler_layer1
* Texture - TextureSampler_layer2
* Texture - TextureSampler_layer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Normal Detail Shader
### Filenames
* normal_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Dash Emissive Shader
### Filenames
* vehicle_dash_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
* Array - None
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Emissive Opaque Shader
### Filenames
* vehicle_emissive_opaque.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Decal Tnt Shader
### Filenames
* decal_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Emissivenight Shader
### Filenames
* emissivenight.sps
* emissivenight_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Dash Emissive Opaque Shader
### Filenames
* vehicle_dash_emissive_opaque.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Decal Shader
### Filenames
* vehicle_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Emissive Additive Uv Alpha Shader
### Filenames
* emissive_additive_uv_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Cloth Normal Spec Shader
### Filenames
* cloth_normal_spec.sps
* cloth_normal_spec_cutout.sps
* cloth_normal_spec_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Reflect Shader
### Filenames
* normal_spec_reflect.sps
* normal_spec_reflect_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Pxm Shader
### Filenames
* normal_spec_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Cloth Default Shader
### Filenames
* cloth_default.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Ped Alpha Shader
### Filenames
* ped_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Trees Normal Spec Shader
### Filenames
* trees_normal_spec.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Texture - BumpSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Spec Tnt Shader
### Filenames
* spec_tnt.sps
* cutout_spec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Emissive Speclum Shader
### Filenames
* emissive_speclum.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint2 Shader
### Filenames
* vehicle_paint2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Normal Spec Detail Tnt Shader
### Filenames
* normal_spec_detail_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Default Detail Shader
### Filenames
* default_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Vector - detailSettings
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - wetnessMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint8 Shader
### Filenames
* vehicle_paint8.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - DirtBumpSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
* PBBNCTTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Terrain Cb W 4lyr Pxm Shader
### Filenames
* terrain_cb_w_4lyr_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Decal Normal Only Shader
### Filenames
* decal_normal_only.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Cutout Fence Shader
### Filenames
* cutout_fence.sps
### Parameters
* Texture - DiffuseSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Pxm Spm Shader
### Filenames
* terrain_cb_w_4lyr_pxm_spm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specIntensityAdjust
* Vector - specularIntensityMultSpecMap
* Vector - specularIntensityMult
* Vector - specFalloffAdjust
* Vector - specularFalloffMultSpecMap
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Grass Fur Mask Shader
### Filenames
* grass_fur_mask.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - ComboHeightSamplerFur01
* Texture - ComboHeightSamplerFur23
* Texture - ComboHeightSamplerFur45
* Texture - ComboHeightSamplerFur67
* Texture - FurMaskSampler
* Texture - DiffuseHfSampler
* Texture - StippleSampler
* Vector - furShadow47
* Vector - furShadow03
* Vector - furAlphaClip47
* Vector - furAlphaClip03
* Vector - furAlphaDistance
* Vector - furUvScales
* Vector - furLayerParams
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Normal Tnt Shader
### Filenames
* normal_tnt.sps
* normal_tnt_alpha.sps
* normal_cutout_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Spec Pxm Shader
### Filenames
* terrain_cb_w_4lyr_spec_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Ptfx Model Shader
### Filenames
* ptfx_model.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Grass Fur Shader
### Filenames
* grass_fur.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - ComboHeightSamplerFur01
* Texture - ComboHeightSamplerFur23
* Texture - ComboHeightSamplerFur45
* Texture - ComboHeightSamplerFur67
* Texture - StippleSampler
* Vector - furShadow47
* Vector - furShadow03
* Vector - furAlphaClip47
* Vector - furAlphaClip03
* Vector - furAlphaDistance
* Vector - furUvScales
* Vector - furLayerParams
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Interior Shader
### Filenames
* vehicle_interior.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularFresnel
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Spec Decal Shader
### Filenames
* spec_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint6 Enveff Shader
### Filenames
* vehicle_paint6_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - BumpSampler2
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Hair Cutout Alpha Shader
### Filenames
* ped_hair_cutout_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - AnisoNoiseSpecSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - AnisotropicAlphaBias
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - specularNoiseMapUVScaleFactor
* Vector - anisotropicSpecularColour
* Vector - anisotropicSpecularExponent
* Vector - anisotropicSpecularIntensity
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Decal Dirt Shader
### Filenames
* decal_dirt.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - DirtDecalMask
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Decal Emissive Only Shader
### Filenames
* decal_emissive_only.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr 2tex Blend Pxm Shader
### Filenames
* terrain_cb_w_4lyr_2tex_blend_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Texture - lookupSampler
* Vector - useTessellation
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTTT - Position, Normal, Tangent, 2 Color Layers, 3 UV Layers
## Weapon Normal Spec Detail Palette Shader
### Filenames
* weapon_normal_spec_detail_palette.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - DiffuseExtraSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - TextureSamplerDiffPal
* Vector - detailSettings
* Vector - paletteSelector
* Vector - useTessellation
* Vector - bumpiness
* Vector - specular2Color
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Cloth Spec Alpha Shader
### Filenames
* cloth_spec_cutout.sps
* cloth_spec_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Emissivestrong Shader
### Filenames
* emissivestrong.sps
* emissivestrong_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Track2 Shader
### Filenames
* vehicle_track2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - 3640659359
* Vector - matDiffuseColor
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Wrinkle Shader
### Filenames
* ped_wrinkle.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Vehicle Detail Shader
### Filenames
* vehicle_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DetailSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Spec Reflect Shader
### Filenames
* spec_reflect.sps
* spec_reflect_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Cutout Shader
### Filenames
* vehicle_cutout.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Paint4 Enveff Shader
### Filenames
* vehicle_paint4_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Decal Glue Shader
### Filenames
* decal_glue.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Normal Spec Decal Tnt Shader
### Filenames
* normal_spec_decal_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Emissive Tnt Shader
### Filenames
* emissive_alpha_tnt.sps
* emissive_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint9 Shader
### Filenames
* vehicle_paint9.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - DirtBumpSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 3 UV Layers
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Ped Nopeddamagedecals Shader
### Filenames
* ped_nopeddamagedecals.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Terrain Cb W 4lyr Shader
### Filenames
* terrain_cb_w_4lyr.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Glass Pv Env Shader
### Filenames
* glass_pv_env.sps
### Parameters
* Texture - DiffuseSampler
* Vector - DecalTint
* Vector - CrackDecalBumpAlphaThreshold
* Vector - CrackDecalBumpAmount
* Vector - CrackEdgeBumpAmount
* Vector - CrackDecalBumpTileScale
* Vector - CrackEdgeBumpTileScale
* Vector - BrokenSpecularColor
* Vector - BrokenDiffuseColor
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Decal Tnt Shader
### Filenames
* normal_decal_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Cpv Only Shader
### Filenames
* cpv_only.sps
### Parameters
* Vector - useTessellation
### Vertex Layouts
* PNC - Position, Normal, 1 Color Layer
* PBBNC - Position, Vertex Group, Normal, 1 Color Layer
## Ped Decal Shader
### Filenames
* ped_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Emissive Clip Shader
### Filenames
* emissive_clip.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Default Um Shader
### Filenames
* cutout_um.sps
* default_um.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - umGlobalOverrideParams
* Vector - umGlobalParams
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
* PBBNCCT - Position, Vertex Group, Normal, 2 Color Layers, 1 UV Layer
## Minimap Shader
### Filenames
* minimap.sps
### Parameters
* Vector - useTessellation
### Vertex Layouts
* PC - Position, 1 Color Layer
## Glass Normal Spec Reflect Shader
### Filenames
* glass_normal_spec_reflect.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Distance Map Shader
### Filenames
* distance_map.sps
### Parameters
* Texture - distanceMapSampler
* Vector - fillColor
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Blurredrotor Shader
### Filenames
* vehicle_blurredrotor.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - matDiffuseColor
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
## Glass Shader
### Filenames
* glass.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Cutout Fence Normal Shader
### Filenames
* cutout_fence_normal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Ped Emissive Shader
### Filenames
* ped_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - emissiveMultiplier
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Normal Terrain Wet Shader
### Filenames
* normal_terrain_wet.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Decal Detail Shader
### Filenames
* normal_spec_decal_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Cloth Shader
### Filenames
* vehicle_cloth.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Um Tnt Shader
### Filenames
* normal_um_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
* Vector - umGlobalOverrideParams
* Vector - umGlobalParams
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Vehicle Basic Shader
### Filenames
* vehicle_basic.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Trees Shader
### Filenames
* trees.sps
### Parameters
* Texture - DiffuseSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
* PBBNCCT - Position, Vertex Group, Normal, 2 Color Layers, 1 UV Layer
## Emissive Additive Alpha Shader
### Filenames
* emissive_additive_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Glass Breakable Shader
### Filenames
* glass_breakable.sps
* glass_breakable_screendooralpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - DecalTint
* Vector - CrackDecalBumpAlphaThreshold
* Vector - CrackDecalBumpAmount
* Vector - CrackEdgeBumpAmount
* Vector - CrackDecalBumpTileScale
* Vector - CrackEdgeBumpTileScale
* Vector - BrokenSpecularColor
* Vector - BrokenDiffuseColor
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Trees Normal Diffspec Shader
### Filenames
* trees_normal_diffspec.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Texture - BumpSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Vehicle Track Shader
### Filenames
* vehicle_track.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - TrackAnimUV
* Vector - matDiffuseColor
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Enveff Shader
### Filenames
* ped_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - SnowSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Water Terrainfoam Shader
### Filenames
* water_terrainfoam.sps
### Parameters
* Texture - FoamSampler
* Vector - HeightOpacity
* Vector - WaveMovement
* Vector - WaterHeight
* Vector - WaveOffset
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Generic Shader
### Filenames
* vehicle_generic.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Track Ammo Shader
### Filenames
* vehicle_track_ammo.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - 3980342766
* Vector - matDiffuseColor
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Default Mp Shader
### Filenames
* ped_default_mp.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTT - Position, Vertex Group, Normal, 2 Color Layers, 2 UV Layers
## Grass Shader
### Filenames
* grass.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureGrassSampler
* Vector - gAlphaToCoverageScale
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - _fakedGrassNormal
* Vector - uMovementParams
* Vector - fadeAlphaLOD2DistFar0
* Vector - fadeAlphaLOD2Dist
* Vector - fadeAlphaLOD1Dist
* Vector - fadeAlphaDistUmTimer
* Vector - _vecVehColl3R
* Vector - _vecVehColl3M
* Vector - _vecVehColl3B
* Vector - _vecVehColl2R
* Vector - _vecVehColl2M
* Vector - _vecVehColl2B
* Vector - _vecVehColl1R
* Vector - _vecVehColl1M
* Vector - _vecVehColl1B
* Vector - _vecVehColl0R
* Vector - _vecVehColl0M
* Vector - _vecVehColl0B
* Vector - _vecCollParams
* Vector - _dimensionLOD2
* Vector - vecPlayerPos
* Vector - vecCameraPos
* Vector - groundColor
* Vector - plantColor
* Array - None
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Vehicle Track Emissive Shader
### Filenames
* vehicle_track_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - TrackAnimUV
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Glass Spec Shader
### Filenames
* glass_spec.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint5 Enveff Shader
### Filenames
* vehicle_paint5_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
## Ped Wrinkle Enveff Shader
### Filenames
* ped_wrinkle_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - SnowSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Weapon Normal Spec Detail Tnt Shader
### Filenames
* weapon_normal_spec_detail_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - DiffuseExtraSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - useTessellation
* Vector - bumpiness
* Vector - specular2Color
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Glass Pv Shader
### Filenames
* glass_pv.sps
### Parameters
* Texture - DiffuseSampler
* Vector - DecalTint
* Vector - CrackDecalBumpAlphaThreshold
* Vector - CrackDecalBumpAmount
* Vector - CrackEdgeBumpAmount
* Vector - CrackDecalBumpTileScale
* Vector - CrackEdgeBumpTileScale
* Vector - BrokenSpecularColor
* Vector - BrokenDiffuseColor
* Vector - useTessellation
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Spec Int Pxm Shader
### Filenames
* terrain_cb_w_4lyr_spec_int_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Glass Emissive Shader
### Filenames
* glass_emissive.sps
* glass_emissive_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Weapon Normal Spec Alpha Shader
### Filenames
* weapon_normal_spec_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Pxm Shader
### Filenames
* normal_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Water Fountain Shader
### Filenames
* water_fountain.sps
### Parameters
* Vector - FogColor
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleBumpiness
### Vertex Layouts
* PT - Position, 1 UV Layer
## Reflect Shader
### Filenames
* reflect.sps
* reflect_alpha.sps
* gta_reflect_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Normal Reflect Shader
### Filenames
* normal_reflect.sps
* normal_reflect_alpha.sps
* normal_reflect_screendooralpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Spec Int Shader
### Filenames
* terrain_cb_w_4lyr_spec_int.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Ped Wrinkle Cs Shader
### Filenames
* ped_wrinkle_cs.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleMaskSampler_4
* Texture - WrinkleMaskSampler_5
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Grass Batch Shader
### Filenames
* grass_batch.sps
### Parameters
* Texture - DiffuseSampler
* Vector - gLodFadeTileScale
* Vector - gLodFadePower
* Vector - gLodFadeRange
* Vector - gLodFadeStartDist
* Vector - 2464666374
* Vector - gAlphaToCoverageScale
* Vector - gAlphaTest
* Vector - gWindBendScaleVar
* Vector - gWindBendingGlobals
* Vector - gScaleRange
* Vector - _fakedGrassNormal
* Vector - uMovementParams
* Vector - fadeAlphaDistUmTimer
* Vector - _vecVehColl3R
* Vector - _vecVehColl3M
* Vector - _vecVehColl3B
* Vector - _vecVehColl2R
* Vector - _vecVehColl2M
* Vector - _vecVehColl2B
* Vector - _vecVehColl1R
* Vector - _vecVehColl1M
* Vector - _vecVehColl1B
* Vector - _vecVehColl0R
* Vector - _vecVehColl0M
* Vector - _vecVehColl0B
* Vector - _vecCollParams
* Vector - vecPlayerPos
* Vector - vecBatchAabbDelta
* Vector - vecBatchAabbMin
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Emissivenight Geomnightonly Shader
### Filenames
* emissivenight_geomnightonly.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Ped Decal Decoration Shader
### Filenames
* ped_decal_decoration.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Vehicle Paint6 Shader
### Filenames
* vehicle_paint6.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - BumpSampler2
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Water Riverlod Shader
### Filenames
* water_riverlod.sps
### Parameters
* Texture - FlowSampler
* Texture - FogSampler
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleSpeed
* Vector - RippleBumpiness
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Normal Um Shader
### Filenames
* normal_um.sps
* normal_cutout_um.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - umGlobalOverrideParams
* Vector - umGlobalParams
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Vehicle Decal2 Shader
### Filenames
* vehicle_decal2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Weapon Emissivestrong Alpha Shader
### Filenames
* weapon_emissivestrong_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - globalAnimUV1
* Vector - globalAnimUV0
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Water Shallow Shader
### Filenames
* water_shallow.sps
### Parameters
* Texture - FlowSampler
* Texture - FogSampler
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleSpeed
* Vector - RippleBumpiness
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint1 Enveff Shader
### Filenames
* vehicle_paint1_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Terrain Cb W 4lyr 2tex Shader
### Filenames
* terrain_cb_w_4lyr_2tex.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Trees Shadow Proxy Shader
### Filenames
* trees_shadow_proxy.sps
### Parameters
* Texture - DiffuseSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
### Vertex Layouts
* PCT - Position, 1 Color Layer, 1 UV Layer
## Vehicle Mesh Enveff Shader
### Filenames
* vehicle_mesh_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specTexTileUV
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Default Enveff Shader
### Filenames
* ped_default_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - SnowSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCT - Position, Vertex Group, Normal, 2 Color Layers, 1 UV Layer
## Water Riverfoam Shader
### Filenames
* water_riverfoam.sps
### Parameters
* Texture - FoamSampler
* Vector - RippleSpeed
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Albedo Alpha Shader
### Filenames
* albedo_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Decal Shadow Only Shader
### Filenames
* decal_shadow_only.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Radar Shader
### Filenames
* radar.sps
* gta_radar.sps
### Parameters
* Texture - DiffuseSampler
* Vector - clippingPlane
* Vector - diffuseCol
### Vertex Layouts
* PCTT - Position, 1 Color Layer, 2 UV Layers
## Trees Tnt Shader
### Filenames
* trees_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Weapon Normal Spec Palette Shader
### Filenames
* weapon_normal_spec_palette.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DiffuseExtraSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - TextureSamplerDiffPal
* Vector - paletteSelector
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specular2Color
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Trees Normal Shader
### Filenames
* trees_normal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - bumpiness
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Decal Spec Only Shader
### Filenames
* decal_spec_only.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Mirror Default Shader
### Filenames
* mirror_default.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - gMirrorBounds
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Ped Palette Shader
### Filenames
* ped_palette.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Normal Spec Decal Nopuddle Shader
### Filenames
* normal_spec_decal_nopuddle.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Emissive Shader
### Filenames
* normal_spec_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Um Shader
### Filenames
* normal_spec_um.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - umGlobalOverrideParams
* Vector - umGlobalParams
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Decal Emissivenight Only Shader
### Filenames
* decal_emissivenight_only.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Ped Default Palette Shader
### Filenames
* ped_default_palette.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Water River Shader
### Filenames
* water_river.sps
### Parameters
* Texture - FlowSampler
* Texture - FogSampler
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleSpeed
* Vector - RippleBumpiness
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Weapon Normal Spec Tnt Shader
### Filenames
* weapon_normal_spec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DiffuseExtraSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specular2Color
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Cutout Hard Shader
### Filenames
* cutout_hard.sps
### Parameters
* Texture - DiffuseSampler
* Vector - useTessellation
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Normal Spec Pxm Tnt Shader
### Filenames
* normal_spec_pxm_tnt.sps
* normal_spec_tnt_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Terrain Cb W 4lyr Cm Tnt Shader
### Filenames
* terrain_cb_w_4lyr_cm_tnt.sps
### Parameters
* Texture - TintPaletteSampler
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - lookupSampler
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Vehicle Emissive Alpha Shader
### Filenames
* vehicle_emissive_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Mirror Decal Shader
### Filenames
* mirror_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - gMirrorDebugParams
* Vector - gMirrorBounds
* Vector - useTessellation
* Vector - gMirrorDistortionAmount
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Track2 Emissive Shader
### Filenames
* vehicle_track2_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - 3640659359
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
### Vertex Layouts
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Ped Cloth Shader
### Filenames
* ped_cloth.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Normal Cubemap Reflect Shader
### Filenames
* normal_cubemap_reflect.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Cubemap Reflect Shader
### Filenames
* normal_spec_cubemap_reflect.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Glass Reflect Shader
### Filenames
* glass_reflect.sps
### Parameters
* Texture - DiffuseSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Spec Twiddle Tnt Shader
### Filenames
* spec_twiddle_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Normal Diffspec Detail Shader
### Filenames
* normal_diffspec_detail.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Weapon Normal Spec Cutout Palette Shader
### Filenames
* weapon_normal_spec_cutout_palette.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DiffuseExtraSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - TextureSamplerDiffPal
* Vector - paletteSelector
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specular2Color
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Spec Shader
### Filenames
* terrain_cb_w_4lyr_spec.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Ped Fur Shader
### Filenames
* ped_fur.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - NoiseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - furBendParams
* Vector - furGlobalParams
* Vector - furAttenCoef
* Vector - furAOBlend
* Vector - furStiffness
* Vector - furSelfShadowMin
* Vector - furNoiseUVScale
* Vector - furLength
* Vector - furMaxLayers
* Vector - furMinLayers
* Vector - orderNumber
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Clouds Fast Shader
### Filenames
* clouds_fast.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gScatterG_GSquared_PhaseMult_Scale
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Diffspec Detail Dpm Shader
### Filenames
* normal_diffspec_detail_dpm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Vehicle Paint3 Enveff Shader
### Filenames
* vehicle_paint3_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Trees Normal Spec Tnt Shader
### Filenames
* trees_normal_spec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - SpecSampler
* Texture - BumpSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Clouds Animsoft Shader
### Filenames
* clouds_animsoft.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Texture - DetailDensitySampler
* Texture - DetailNormalSampler
* Texture - DetailDensity2Sampler
* Texture - DetailNormal2Sampler
* Texture - DepthMapTexSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gSoftParticleRange
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gAnimBlendWeights
* Vector - gAnimSculpt
* Vector - gAnimCombine
* Vector - gNearFarQMult
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gScatterG_GSquared_PhaseMult_Scale
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Decal Amb Only Shader
### Filenames
* decal_amb_only.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - AmbientDecalMask
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Normal Diffspec Detail Dpm Tnt Shader
### Filenames
* normal_diffspec_detail_dpm_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Water Riverocean Shader
### Filenames
* water_riverocean.sps
### Parameters
* Texture - FogSampler
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleBumpiness
### Vertex Layouts
* PCT - Position, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Cm Pxm Shader
### Filenames
* terrain_cb_w_4lyr_cm_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Texture - lookupSampler
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Vehicle Paint2 Enveff Shader
### Filenames
* vehicle_paint2_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Blurredrotor Emissive Shader
### Filenames
* vehicle_blurredrotor_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - dirtLevelMod
* Vector - emissiveMultiplier
* Vector - matDiffuseColor
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
* PNCTT - Position, Normal, 1 Color Layer, 2 UV Layers
## Terrain Cb W 4lyr Cm Pxm Tnt Shader
### Filenames
* terrain_cb_w_4lyr_cm_pxm_tnt.sps
### Parameters
* Texture - TintPaletteSampler
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Texture - lookupSampler
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Water Rivershallow Shader
### Filenames
* water_rivershallow.sps
### Parameters
* Texture - FlowSampler
* Texture - FogSampler
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleSpeed
* Vector - RippleBumpiness
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Vehicle Paint7 Enveff Shader
### Filenames
* vehicle_paint7_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - SnowSampler0
* Texture - SnowSampler1
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Terrain Cb W 4lyr 2tex Pxm Shader
### Filenames
* terrain_cb_w_4lyr_2tex_pxm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - heightMapSamplerLayer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - heightMapSamplerLayer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - heightMapSamplerLayer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - heightMapSamplerLayer3
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - heightBias3
* Vector - heightScale3
* Vector - heightBias2
* Vector - heightScale2
* Vector - heightBias1
* Vector - heightScale1
* Vector - heightBias0
* Vector - heightScale0
* Vector - parallaxSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTTT - Position, Normal, Tangent, 2 Color Layers, 3 UV Layers
## Ped Wrinkle Cloth Shader
### Filenames
* ped_wrinkle_cloth.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Normal Spec Reflect Decal Shader
### Filenames
* normal_spec_reflect_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Parallax Specmap Shader
### Filenames
* parallax_specmap.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - parallaxScaleBias
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Detail Dpm Tnt Shader
### Filenames
* normal_spec_detail_dpm_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Ped Wrinkle Cloth Enveff Shader
### Filenames
* ped_wrinkle_cloth_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - SnowSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Water Poolenv Shader
### Filenames
* water_poolenv.sps
### Parameters
* Vector - FogColor
* Vector - SpecularFalloff
* Vector - SpecularIntensity
* Vector - RippleScale
* Vector - RippleBumpiness
### Vertex Layouts
* PT - Position, 1 UV Layer
## Normal Spec Reflect Emissivenight Shader
### Filenames
* normal_spec_reflect_emissivenight.sps
* normal_spec_reflect_emissivenight_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Trees Lod Tnt Shader
### Filenames
* trees_lod_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCCT - Position, Normal, 2 Color Layers, 1 UV Layer
## Decal Diff Only Um Shader
### Filenames
* decal_diff_only_um.sps
### Parameters
* Texture - DiffuseSampler
* Vector - matMaterialColorScale
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - umGlobalOverrideParams
* Vector - umGlobalParams
### Vertex Layouts
* PCCT - Position, 2 Color Layers, 1 UV Layer
* PBBCCT - Position, Vertex Group, 2 Color Layers, 1 UV Layer
## Vehicle Paint7 Shader
### Filenames
* vehicle_paint7.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Vehicle Paint4 Emissive Shader
### Filenames
* vehicle_paint4_emissive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specular2ColorIntensity
* Vector - specular2Factor
* Vector - specTexTileUV
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - emissiveMultiplier
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DiffuseTexTileUV
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Normal Pxm Tnt Shader
### Filenames
* normal_pxm_tnt.sps
* normal_tnt_pxm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Blend 2lyr Shader
### Filenames
* blend_2lyr.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - lookupSampler
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
* PBBNCTTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Trees Normal Diffspec Tnt Shader
### Filenames
* trees_normal_diffspec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - SpecSampler
* Texture - BumpSampler
* Vector - ShadowFalloff
* Vector - AlphaTest
* Vector - AlphaScale
* Vector - SelfShadowing
* Vector - UseTreeNormals
* Vector - WindGlobalParams
* Vector - umGlobalParams
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Ped Default Cloth Shader
### Filenames
* ped_default_cloth.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCT - Position, Vertex Group, Normal, 2 Color Layers, 1 UV Layer
## Mirror Crack Shader
### Filenames
* mirror_crack.sps
### Parameters
* Texture - DiffuseSampler
* Texture - gMirrorCrackSampler
* Texture - SpecSampler
* Vector - gMirrorBounds
* Vector - useTessellation
* Vector - gMirrorCrackAmount
* Vector - specMapIntMask
* Vector - specularIntensityMult
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Glass Displacement Shader
### Filenames
* glass_displacement.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - displParams
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Spec Detail Dpm Vertdecal Tnt Shader
### Filenames
* normal_spec_detail_dpm_vertdecal_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - DiffuseSampler2
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTTT - Position, Normal, Tangent, 1 Color Layer, 4 UV Layers
## Cloth Normal Spec Tnt Shader
### Filenames
* cloth_normal_spec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Diffspec Shader
### Filenames
* normal_diffspec.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Glass Emissivenight Shader
### Filenames
* glass_emissivenight.sps
* glass_emissivenight_alpha.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - emissiveMultiplier
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Decal Pxm Tnt Shader
### Filenames
* normal_decal_pxm_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - parallaxSelfShadowAmount
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Normal Spec Dpm Shader
### Filenames
* normal_spec_dpm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Weapon Emissive Tnt Shader
### Filenames
* weapon_emissive_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Vector - matMaterialColorScale
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - emissiveMultiplier
* Vector - tintPaletteSelector
### Vertex Layouts
* PBBNCT - Position, Vertex Group, Normal, 1 Color Layer, 1 UV Layer
## Clouds Anim Shader
### Filenames
* clouds_anim.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Texture - DetailDensitySampler
* Texture - DetailNormalSampler
* Texture - DetailDensity2Sampler
* Texture - DetailNormal2Sampler
* Texture - DepthMapTexSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gSoftParticleRange
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gAnimBlendWeights
* Vector - gAnimSculpt
* Vector - gAnimCombine
* Vector - gNearFarQMult
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gScatterG_GSquared_PhaseMult_Scale
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Vehicle Paint3 Lvr Shader
### Filenames
* vehicle_paint3_lvr.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler3
* Texture - DirtSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - 1025094733
* Vector - reflectivePower
* Vector - specular2Color_DirLerp
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, 1 Color Layer, 2 UV Layers
## Normal Spec Detail Dpm Shader
### Filenames
* normal_spec_detail_dpm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Normal Spec Batch Shader
### Filenames
* normal_spec_batch.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - gLodFadeTileScale
* Vector - gLodFadePower
* Vector - gLodFadeRange
* Vector - gLodFadeStartDist
* Vector - vecBatchAabbMin
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Ped Decal Exp Shader
### Filenames
* ped_decal_expensive.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Clouds Altitude Shader
### Filenames
* clouds_altitude.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Texture - DetailDensitySampler
* Texture - DetailNormalSampler
* Texture - DetailDensity2Sampler
* Texture - DetailNormal2Sampler
* Texture - DepthMapTexSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gSoftParticleRange
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gAnimBlendWeights
* Vector - gAnimSculpt
* Vector - gAnimCombine
* Vector - gNearFarQMult
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gScatterG_GSquared_PhaseMult_Scale
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Spec Reflect Decal Shader
### Filenames
* spec_reflect_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - SpecSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Terrain Cb W 4lyr Cm Shader
### Filenames
* terrain_cb_w_4lyr_cm.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Texture - lookupSampler
* Vector - materialWetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCTTT - Position, Normal, Tangent, 1 Color Layer, 2 UV Layers
## Parallax Shader
### Filenames
* parallax.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Vector - useTessellation
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - parallaxScaleBias
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Diffspec Detail Tnt Shader
### Filenames
* normal_diffspec_detail_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - DetailSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Detail Dpm Shader
### Filenames
* normal_detail_dpm.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DetailSampler
* Texture - heightSampler
* Texture - BumpSampler
* Vector - detailSettings
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - heightBias
* Vector - heightScale
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - tessellationMultiplier
### Vertex Layouts
* PNCTTTT - Position, Normal, Tangent, 1 Color Layer, 3 UV Layers
## Vehicle Cloth2 Shader
### Filenames
* vehicle_cloth2.sps
### Parameters
* Texture - DiffuseSampler
* Texture - DamageSampler
* Texture - DiffuseSampler2
* Texture - DirtSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffTexTileUV
* Vector - envEffScale
* Vector - envEffThickness
* Vector - diffuse2SpecMod
* Vector - reflectivePower
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularFresnel
* Vector - dirtColor
* Vector - dirtLevelMod
* Vector - matDiffuseColor2
* Vector - matDiffuseColor
* Vector - DamageTextureOffset
* Vector - DamageMultiplier
* Vector - BoundRadius
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Normal Diffspec Tnt Shader
### Filenames
* normal_diffspec_tnt.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TintPaletteSampler
* Texture - BumpSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - wetnessMultiplier
* Vector - bumpiness
* Vector - SpecDesaturateExponent
* Vector - SpecDesaturateIntensity
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFresnel
* Vector - tintPaletteSelector
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Reflect Decal Shader
### Filenames
* reflect_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
### Vertex Layouts
* PNCT - Position, Normal, 1 Color Layer, 1 UV Layer
## Clouds Soft Shader
### Filenames
* clouds_soft.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Texture - DepthMapTexSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gSoftParticleRange
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gNearFarQMult
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gScatterG_GSquared_PhaseMult_Scale
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Ped Decal Nodiff Shader
### Filenames
* ped_decal_nodiff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Terrain Cb 4lyr 2tex Shader
### Filenames
* terrain_cb_4lyr_2tex.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - wetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTTT - Position, Normal, Tangent, 2 Color Layers, 2 UV Layers
## Normal Spec Wrinkle Shader
### Filenames
* normal_spec_wrinkle.sps
### Parameters
* Texture - DiffuseSampler
* Texture - WrinkleMaskSampler_0
* Texture - WrinkleMaskSampler_1
* Texture - WrinkleMaskSampler_2
* Texture - WrinkleMaskSampler_3
* Texture - WrinkleSampler_A
* Texture - WrinkleSampler_B
* Texture - BumpSampler
* Texture - SpecSampler
* Vector - HardAlphaBlend
* Vector - useTessellation
* Vector - bumpiness
* Vector - specMapIntMask
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - wrinkleMaskStrengths3
* Vector - wrinkleMaskStrengths2
* Vector - wrinkleMaskStrengths1
* Vector - wrinkleMaskStrengths0
### Vertex Layouts
* PBBNCTT - Position, Vertex Group, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Sky System Shader
### Filenames
* sky_system.sps
### Parameters
* Texture - NoiseSampler
* Texture - perlinSampler
* Texture - highDetailSampler
* Texture - StarFieldSampler
* Texture - ditherSampler
* Texture - moonSampler
* Vector - noisePhase
* Vector - noiseDensityOffset
* Vector - noiseSoftness
* Vector - noiseThreshold
* Vector - noiseScale
* Vector - noiseFrequency
* Vector - moonColor
* Vector - lunarCycle
* Vector - moonIntensity
* Vector - moonPosition
* Vector - moonDirection
* Vector - starfieldIntensity
* Vector - speedConstants
* Vector - horizonLevel
* Vector - effectsConstants
* Vector - smallCloudColorHdr
* Vector - smallCloudConstants
* Vector - cloudConstants2
* Vector - cloudConstants1
* Vector - cloudDetailConstants
* Vector - cloudShadowMinusBaseColourTimesShadowStrength
* Vector - cloudMidColour
* Vector - cloudBaseMinusMidColour
* Vector - sunPosition
* Vector - sunDirection
* Vector - sunConstants
* Vector - sunDiscColorHdr
* Vector - sunColorHdr
* Vector - sunColor
* Vector - hdrIntensity
* Vector - skyPlaneParams
* Vector - skyPlaneColor
* Vector - zenithConstants
* Vector - zenithTransitionColor
* Vector - zenithColor
* Vector - azimuthTransitionPosition
* Vector - azimuthTransitionColor
* Vector - azimuthWestColor
* Vector - azimuthEastColor
* Array - None
### Vertex Layouts
* PTT - Position, 2 UV Layers
## Clouds Fog Shader
### Filenames
* clouds_fog.sps
### Parameters
* Texture - DensitySampler
* Texture - normalSampler
* Texture - DepthMapTexSampler
* Vector - cloudLayerAnimScale3
* Vector - cloudLayerAnimScale2
* Vector - cloudLayerAnimScale1
* Vector - gSoftParticleRange
* Vector - gRescaleUV3
* Vector - gRescaleUV2
* Vector - gRescaleUV1
* Vector - gUVOffset3
* Vector - gUVOffset2
* Vector - gUVOffset1
* Vector - gCameraPos
* Vector - gNearFarQMult
* Vector - gWrapLighting_MSAARef
* Vector - gScaleDiffuseFillAmbient
* Vector - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector - gDensityShiftScale
* Vector - gBounceColor
* Vector - gAmbientColor
* Vector - gCloudColor
* Vector - gSunColor
* Vector - gSunDirection
* Vector - gWestColor
* Vector - gEastMinusWestColor
* Vector - gSkyColor
* Array - None
* Array - None
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Terrain Cb 4lyr Shader
### Filenames
* terrain_cb_4lyr.sps
### Parameters
* Texture - TextureSampler_layer0
* Texture - BumpSampler_layer0
* Texture - TextureSampler_layer1
* Texture - BumpSampler_layer1
* Texture - TextureSampler_layer2
* Texture - BumpSampler_layer2
* Texture - TextureSampler_layer3
* Texture - BumpSampler_layer3
* Vector - wetnessMultiplier
* Vector - bumpSelfShadowAmount
* Vector - bumpiness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
### Vertex Layouts
* PNCCTT - Position, Normal, Tangent, 2 Color Layers, 1 UV Layer
## Normal Reflect Decal Shader
### Filenames
* normal_reflect_decal.sps
### Parameters
* Texture - DiffuseSampler
* Texture - BumpSampler
* Texture - EnvironmentSampler
* Vector - useTessellation
* Vector - reflectivePower
* Vector - bumpiness
### Vertex Layouts
* PNCTT - Position, Normal, Tangent, 1 Color Layer, 1 UV Layer
## Ped Cloth Enveff Shader
### Filenames
* ped_cloth_enveff.sps
### Parameters
* Texture - DiffuseSampler
* Texture - TextureSamplerDiffPal
* Texture - VolumeSampler
* Texture - BumpSampler
* Texture - SpecSampler
* Texture - SnowSampler
* Vector - umGlobalParams
* Vector - envEffFatThickness
* Vector - specularIntensityMult
* Vector - specularFalloffMult
* Vector - specularFresnel
* Vector - bumpiness
* Vector - detailSettings
* Vector - StubbleControl
### Vertex Layouts
* PBBNCCTTT - Position, Vertex Group, Normal, Tangent, 2 Color Layers, 2 UV Layers


