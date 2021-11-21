# Default Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* default.sps
* cutout.sps
* alpha.sps
* gta_default.sps
* default_noedge.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBB - Position, BlendWeights, BlendIndices
# Required Fields
# Vehicle Mesh Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_mesh.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Normal Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec.sps
* normal_spec_cutout.sps
* normal_spec_alpha.sps
* normal_spec_screendooralpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Trees Lod Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
## Shader Files Supported
* trees_lod.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Trees Lod2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - UseTreeNormals
* Vector parameter - treeLod2Normal
* Vector parameter - treeLod2Params
## Shader Files Supported
* trees_lod2.sps
### Vertex Layouts Supported
# PNCCTTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, TexCoord2, TexCoord3
# Required Fields
*2 Color Layers
*4 UV Layers
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, TexCoord3
# Required Fields
*1 Color Layer
*4 UV Layers
# Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* spec.sps
* spec_alpha.sps
* spec_screendooralpha.sps
* gta_spec.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* decal.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Default Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_default.sps
* ped_default_cutout.sps
### Vertex Layouts Supported
# PBBNCCT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Normal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal.sps
* normal_cutout.sps
* normal_alpha.sps
* normal_screendooralpha.sps
* gta_normal.sps
* water_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Tire Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - tyreDeformParams2
* Vector parameter - tyreDeformParams
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* vehicle_tire.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Paint4 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint4.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Normal Spec Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_detail.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Vehicle Paint1 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Vector parameter - specular2Color
* Array parameter - None
## Shader Files Supported
* vehicle_paint1.sps
* vehicle_nosplash.sps
* vehicle_nowater.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Normal Spec Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_spec_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Mesh2 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specTexTileUV
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_mesh2_enveff.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# PBBNCTTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Normal Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Default Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* default_spec.sps
* spec_const.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* emissive.sps
* emissive_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Interior2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - specularFresnel
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_interior2.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr 2tex Blend Pxm Spm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Texture parameter - lookupSampler
* Vector parameter - useTessellation
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specIntensityAdjust
* Vector parameter - specularIntensityMultSpecMap
* Vector parameter - specularIntensityMult
* Vector parameter - specFalloffAdjust
* Vector parameter - specularFalloffMultSpecMap
## Shader Files Supported
* terrain_cb_w_4lyr_2tex_blend_pxm_spm.sps
### Vertex Layouts Supported
# PNCCTTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*3 UV Layers
# Terrain Cb W 4lyr 2tex Blend Lod Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - lookupSampler
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_2tex_blend_lod.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1
# Required Fields
*2 Color Layers
*2 UV Layers
# Vehicle Detail2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DetailSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_detail2.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Shuts Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Vector parameter - bumpiness
* Array parameter - None
## Shader Files Supported
* vehicle_shuts.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint3 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint3.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Badges Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_badges.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Default Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* cutout_tnt.sps
* default_tnt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Lightsemissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* vehicle_lightsemissive.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Cable Shader
## Shader Parameters
* Texture parameter - textureSamp
* Vector parameter - alphaTestValue
* Vector parameter - shader_cableEmissive
* Vector parameter - shader_cableAmbient
* Vector parameter - shader_cableDiffuse2
* Vector parameter - shader_cableDiffuse
* Vector parameter - shader_windAmount
* Vector parameter - shader_fadeExponent
* Vector parameter - shader_radiusScale
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* cable.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Vehglass Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_vehglass.sps
* vehicle_lights.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2
# Required Fields
*1 Color Layer
*3 UV Layers
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2
# Required Fields
*1 Color Layer
*3 UV Layers
# Ped Hair Spiked Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - AnisoNoiseSpecSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - AnisotropicAlphaBias
* Vector parameter - envEffFatThickness
* Vector parameter - orderNumber
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - specularNoiseMapUVScaleFactor
* Vector parameter - anisotropicSpecularColour
* Vector parameter - anisotropicSpecularExponent
* Vector parameter - anisotropicSpecularIntensity
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_hair_spiked.sps
### Vertex Layouts Supported
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Normal Spec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_tnt.sps
* normal_spec_cutout_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Decal Pxm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_decal_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Terrain Cb W 4lyr 2tex Blend Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - lookupSampler
* Vector parameter - useTessellation
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_2tex_blend.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Default Terrain Wet Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* default_terrain_wet.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Vehglass Inner Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_vehglass_inner.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Licenseplate Shader
## Shader Parameters
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - PlateBgSampler
* Texture parameter - PlateBgBumpSampler
* Texture parameter - FontSampler
* Texture parameter - FontNormalSampler
* Vector parameter - DistEpsilonScaleMin
* Vector parameter - DistMapCenterVal
* Vector parameter - FontNormalScale
* Vector parameter - LicensePlateFontTint
* Vector parameter - LicensePlateFontExtents
* Vector parameter - NumLetters
* Vector parameter - LetterSize
* Vector parameter - LetterIndex2
* Vector parameter - LetterIndex1
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_licenseplate.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Glass Env Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* glass_env.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Decal Pxm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_spec_decal_pxm.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Terrain Cb W 4lyr Lod Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - TextureSampler_layer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_lod.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Normal Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_detail.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Dash Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* vehicle_dash_emissive.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Emissive Opaque Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_emissive_opaque.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Decal Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* decal_tnt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissivenight Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* emissivenight.sps
* emissivenight_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Dash Emissive Opaque Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_dash_emissive_opaque.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_decal.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissive Additive Uv Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* emissive_additive_uv_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Cloth Normal Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* cloth_normal_spec.sps
* cloth_normal_spec_cutout.sps
* cloth_normal_spec_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_reflect.sps
* normal_spec_reflect_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Pxm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Cloth Default Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
## Shader Files Supported
* cloth_default.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_alpha.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Trees Normal Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Texture parameter - BumpSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* trees_normal_spec.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Spec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* spec_tnt.sps
* cutout_spec_tnt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissive Speclum Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* emissive_speclum.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint2.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Detail Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_detail_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Default Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Vector parameter - detailSettings
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
## Shader Files Supported
* default_detail.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint8 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - DirtBumpSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint8.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# PBBNCTTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Terrain Cb W 4lyr Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_pxm.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Decal Normal Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* decal_normal_only.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Cutout Fence Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
## Shader Files Supported
* cutout_fence.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Pxm Spm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specIntensityAdjust
* Vector parameter - specularIntensityMultSpecMap
* Vector parameter - specularIntensityMult
* Vector parameter - specFalloffAdjust
* Vector parameter - specularFalloffMultSpecMap
## Shader Files Supported
* terrain_cb_w_4lyr_pxm_spm.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Grass Fur Mask Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - ComboHeightSamplerFur01
* Texture parameter - ComboHeightSamplerFur23
* Texture parameter - ComboHeightSamplerFur45
* Texture parameter - ComboHeightSamplerFur67
* Texture parameter - FurMaskSampler
* Texture parameter - DiffuseHfSampler
* Texture parameter - StippleSampler
* Vector parameter - furShadow47
* Vector parameter - furShadow03
* Vector parameter - furAlphaClip47
* Vector parameter - furAlphaClip03
* Vector parameter - furAlphaDistance
* Vector parameter - furUvScales
* Vector parameter - furLayerParams
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* grass_fur_mask.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Normal Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_tnt.sps
* normal_tnt_alpha.sps
* normal_cutout_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Spec Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_spec_pxm.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Ptfx Model Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* ptfx_model.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Grass Fur Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - ComboHeightSamplerFur01
* Texture parameter - ComboHeightSamplerFur23
* Texture parameter - ComboHeightSamplerFur45
* Texture parameter - ComboHeightSamplerFur67
* Texture parameter - StippleSampler
* Vector parameter - furShadow47
* Vector parameter - furShadow03
* Vector parameter - furAlphaClip47
* Vector parameter - furAlphaClip03
* Vector parameter - furAlphaDistance
* Vector parameter - furUvScales
* Vector parameter - furLayerParams
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* grass_fur.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Interior Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularFresnel
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_interior.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Spec Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* spec_decal.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint6 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler2
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint6_enveff.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Hair Cutout Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - AnisoNoiseSpecSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - AnisotropicAlphaBias
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - specularNoiseMapUVScaleFactor
* Vector parameter - anisotropicSpecularColour
* Vector parameter - anisotropicSpecularExponent
* Vector parameter - anisotropicSpecularIntensity
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_hair_cutout_alpha.sps
### Vertex Layouts Supported
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Decal Dirt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - DirtDecalMask
## Shader Files Supported
* decal_dirt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Decal Emissive Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* decal_emissive_only.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr 2tex Blend Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Texture parameter - lookupSampler
* Vector parameter - useTessellation
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_2tex_blend_pxm.sps
### Vertex Layouts Supported
# PNCCTTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*3 UV Layers
# Weapon Normal Spec Detail Palette Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - DiffuseExtraSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - TextureSamplerDiffPal
* Vector parameter - detailSettings
* Vector parameter - paletteSelector
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specular2Color
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* weapon_normal_spec_detail_palette.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Cloth Spec Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* cloth_spec_cutout.sps
* cloth_spec_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissivestrong Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* emissivestrong.sps
* emissivestrong_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Track2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - 3640659359
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_track2.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Wrinkle Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_wrinkle.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Vehicle Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DetailSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_detail.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Spec Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* spec_reflect.sps
* spec_reflect_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Cutout Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_cutout.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint4 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint4_enveff.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Decal Glue Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* decal_glue.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Decal Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_decal_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Emissive Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* emissive_alpha_tnt.sps
* emissive_tnt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint9 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - DirtBumpSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint9.sps
### Vertex Layouts Supported
# PBBNCTTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Ped Nopeddamagedecals Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_nopeddamagedecals.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Terrain Cb W 4lyr Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Glass Pv Env Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - DecalTint
* Vector parameter - CrackDecalBumpAlphaThreshold
* Vector parameter - CrackDecalBumpAmount
* Vector parameter - CrackEdgeBumpAmount
* Vector parameter - CrackDecalBumpTileScale
* Vector parameter - CrackEdgeBumpTileScale
* Vector parameter - BrokenSpecularColor
* Vector parameter - BrokenDiffuseColor
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_pv_env.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Decal Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_decal_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Cpv Only Shader
## Shader Parameters
* Vector parameter - useTessellation
## Shader Files Supported
* cpv_only.sps
### Vertex Layouts Supported
# PNC - Position, Normal, Colour0
# Required Fields
*1 Color Layer
# PBBNC - Position, BlendWeights, BlendIndices, Normal, Colour0
# Required Fields
*1 Color Layer
# Ped Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_decal.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Emissive Clip Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* emissive_clip.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Default Um Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - umGlobalOverrideParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* cutout_um.sps
* default_um.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# PBBNCCT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Minimap Shader
## Shader Parameters
* Vector parameter - useTessellation
## Shader Files Supported
* minimap.sps
### Vertex Layouts Supported
# PC - Position, Colour0
# Required Fields
*1 Color Layer
# Glass Normal Spec Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_normal_spec_reflect.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Distance Map Shader
## Shader Parameters
* Texture parameter - distanceMapSampler
* Vector parameter - fillColor
## Shader Files Supported
* distance_map.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Blurredrotor Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_blurredrotor.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Glass Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Cutout Fence Normal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* cutout_fence_normal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - emissiveMultiplier
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_emissive.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Normal Terrain Wet Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_terrain_wet.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Decal Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_decal_detail.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Cloth Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_cloth.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Um Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
* Vector parameter - umGlobalOverrideParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* normal_um_tnt.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Basic Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_basic.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Trees Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* trees.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# PBBNCCT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Emissive Additive Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* emissive_additive_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Glass Breakable Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - DecalTint
* Vector parameter - CrackDecalBumpAlphaThreshold
* Vector parameter - CrackDecalBumpAmount
* Vector parameter - CrackEdgeBumpAmount
* Vector parameter - CrackDecalBumpTileScale
* Vector parameter - CrackEdgeBumpTileScale
* Vector parameter - BrokenSpecularColor
* Vector parameter - BrokenDiffuseColor
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_breakable.sps
* glass_breakable_screendooralpha.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Trees Normal Diffspec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Texture parameter - BumpSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* trees_normal_diffspec.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Vehicle Track Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - TrackAnimUV
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_track.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - SnowSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_enveff.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Water Terrainfoam Shader
## Shader Parameters
* Texture parameter - FoamSampler
* Vector parameter - HeightOpacity
* Vector parameter - WaveMovement
* Vector parameter - WaterHeight
* Vector parameter - WaveOffset
## Shader Files Supported
* water_terrainfoam.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Generic Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_generic.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Track Ammo Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - 3980342766
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_track_ammo.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Default Mp Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_default_mp.sps
### Vertex Layouts Supported
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1
# Required Fields
*2 Color Layers
*2 UV Layers
# Grass Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureGrassSampler
* Vector parameter - gAlphaToCoverageScale
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - _fakedGrassNormal
* Vector parameter - uMovementParams
* Vector parameter - fadeAlphaLOD2DistFar0
* Vector parameter - fadeAlphaLOD2Dist
* Vector parameter - fadeAlphaLOD1Dist
* Vector parameter - fadeAlphaDistUmTimer
* Vector parameter - _vecVehColl3R
* Vector parameter - _vecVehColl3M
* Vector parameter - _vecVehColl3B
* Vector parameter - _vecVehColl2R
* Vector parameter - _vecVehColl2M
* Vector parameter - _vecVehColl2B
* Vector parameter - _vecVehColl1R
* Vector parameter - _vecVehColl1M
* Vector parameter - _vecVehColl1B
* Vector parameter - _vecVehColl0R
* Vector parameter - _vecVehColl0M
* Vector parameter - _vecVehColl0B
* Vector parameter - _vecCollParams
* Vector parameter - _dimensionLOD2
* Vector parameter - vecPlayerPos
* Vector parameter - vecCameraPos
* Vector parameter - groundColor
* Vector parameter - plantColor
* Array parameter - None
## Shader Files Supported
* grass.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Vehicle Track Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - TrackAnimUV
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_track_emissive.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Glass Spec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_spec.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint5 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint5_enveff.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Wrinkle Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - SnowSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_wrinkle_enveff.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Weapon Normal Spec Detail Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - DiffuseExtraSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specular2Color
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* weapon_normal_spec_detail_tnt.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Glass Pv Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - DecalTint
* Vector parameter - CrackDecalBumpAlphaThreshold
* Vector parameter - CrackDecalBumpAmount
* Vector parameter - CrackEdgeBumpAmount
* Vector parameter - CrackDecalBumpTileScale
* Vector parameter - CrackEdgeBumpTileScale
* Vector parameter - BrokenSpecularColor
* Vector parameter - BrokenDiffuseColor
* Vector parameter - useTessellation
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_pv.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Spec Int Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_spec_int_pxm.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Glass Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* glass_emissive.sps
* glass_emissive_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Weapon Normal Spec Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* weapon_normal_spec_alpha.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Pxm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* normal_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Water Fountain Shader
## Shader Parameters
* Vector parameter - FogColor
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_fountain.sps
### Vertex Layouts Supported
# PT - Position, TexCoord0
# Required Fields
*1 UV Layer
# Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
## Shader Files Supported
* reflect.sps
* reflect_alpha.sps
* gta_reflect_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
## Shader Files Supported
* normal_reflect.sps
* normal_reflect_alpha.sps
* normal_reflect_screendooralpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Spec Int Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_spec_int.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Ped Wrinkle Cs Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleMaskSampler_4
* Texture parameter - WrinkleMaskSampler_5
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_wrinkle_cs.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Grass Batch Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - gLodFadeTileScale
* Vector parameter - gLodFadePower
* Vector parameter - gLodFadeRange
* Vector parameter - gLodFadeStartDist
* Vector parameter - 2464666374
* Vector parameter - gAlphaToCoverageScale
* Vector parameter - gAlphaTest
* Vector parameter - gWindBendScaleVar
* Vector parameter - gWindBendingGlobals
* Vector parameter - gScaleRange
* Vector parameter - _fakedGrassNormal
* Vector parameter - uMovementParams
* Vector parameter - fadeAlphaDistUmTimer
* Vector parameter - _vecVehColl3R
* Vector parameter - _vecVehColl3M
* Vector parameter - _vecVehColl3B
* Vector parameter - _vecVehColl2R
* Vector parameter - _vecVehColl2M
* Vector parameter - _vecVehColl2B
* Vector parameter - _vecVehColl1R
* Vector parameter - _vecVehColl1M
* Vector parameter - _vecVehColl1B
* Vector parameter - _vecVehColl0R
* Vector parameter - _vecVehColl0M
* Vector parameter - _vecVehColl0B
* Vector parameter - _vecCollParams
* Vector parameter - vecPlayerPos
* Vector parameter - vecBatchAabbDelta
* Vector parameter - vecBatchAabbMin
## Shader Files Supported
* grass_batch.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Emissivenight Geomnightonly Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* emissivenight_geomnightonly.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Decal Decoration Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_decal_decoration.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Vehicle Paint6 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler2
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint6.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Water Riverlod Shader
## Shader Parameters
* Texture parameter - FlowSampler
* Texture parameter - FogSampler
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleSpeed
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_riverlod.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Um Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - umGlobalOverrideParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* normal_um.sps
* normal_cutout_um.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Vehicle Decal2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_decal2.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Weapon Emissivestrong Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - globalAnimUV1
* Vector parameter - globalAnimUV0
## Shader Files Supported
* weapon_emissivestrong_alpha.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Water Shallow Shader
## Shader Parameters
* Texture parameter - FlowSampler
* Texture parameter - FogSampler
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleSpeed
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_shallow.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint1 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint1_enveff.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Terrain Cb W 4lyr 2tex Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_2tex.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Trees Shadow Proxy Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* trees_shadow_proxy.sps
### Vertex Layouts Supported
# PCT - Position, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Mesh Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specTexTileUV
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_mesh_enveff.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Default Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - SnowSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_default_enveff.sps
### Vertex Layouts Supported
# PBBNCCT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Water Riverfoam Shader
## Shader Parameters
* Texture parameter - FoamSampler
* Vector parameter - RippleSpeed
## Shader Files Supported
* water_riverfoam.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Albedo Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
## Shader Files Supported
* albedo_alpha.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Decal Shadow Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
## Shader Files Supported
* decal_shadow_only.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Radar Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - clippingPlane
* Vector parameter - diffuseCol
## Shader Files Supported
* radar.sps
* gta_radar.sps
### Vertex Layouts Supported
# PCTT - Position, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Trees Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* trees_tnt.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Weapon Normal Spec Palette Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DiffuseExtraSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - TextureSamplerDiffPal
* Vector parameter - paletteSelector
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specular2Color
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* weapon_normal_spec_palette.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Trees Normal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - bumpiness
## Shader Files Supported
* trees_normal.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Decal Spec Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* decal_spec_only.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Mirror Default Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - gMirrorBounds
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
## Shader Files Supported
* mirror_default.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Palette Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_palette.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Normal Spec Decal Nopuddle Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_decal_nopuddle.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* normal_spec_emissive.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Um Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - umGlobalOverrideParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* normal_spec_um.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Decal Emissivenight Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* decal_emissivenight_only.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Default Palette Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_default_palette.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Water River Shader
## Shader Parameters
* Texture parameter - FlowSampler
* Texture parameter - FogSampler
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleSpeed
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_river.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Weapon Normal Spec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DiffuseExtraSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specular2Color
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* weapon_normal_spec_tnt.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Cutout Hard Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - useTessellation
## Shader Files Supported
* cutout_hard.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Pxm Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_pxm_tnt.sps
* normal_spec_tnt_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Terrain Cb W 4lyr Cm Tnt Shader
## Shader Parameters
* Texture parameter - TintPaletteSampler
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - lookupSampler
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* terrain_cb_w_4lyr_cm_tnt.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Emissive Alpha Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_emissive_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Mirror Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - gMirrorDebugParams
* Vector parameter - gMirrorBounds
* Vector parameter - useTessellation
* Vector parameter - gMirrorDistortionAmount
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specularFresnel
## Shader Files Supported
* mirror_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Track2 Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - 3640659359
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_track2_emissive.sps
### Vertex Layouts Supported
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Ped Cloth Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_cloth.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Normal Cubemap Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
## Shader Files Supported
* normal_cubemap_reflect.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Cubemap Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_cubemap_reflect.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Glass Reflect Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_reflect.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Spec Twiddle Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* spec_twiddle_tnt.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Detail Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_diffspec_detail.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Weapon Normal Spec Cutout Palette Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DiffuseExtraSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - TextureSamplerDiffPal
* Vector parameter - paletteSelector
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specular2Color
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* weapon_normal_spec_cutout_palette.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Spec Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_spec.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Ped Fur Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - NoiseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - furBendParams
* Vector parameter - furGlobalParams
* Vector parameter - furAttenCoef
* Vector parameter - furAOBlend
* Vector parameter - furStiffness
* Vector parameter - furSelfShadowMin
* Vector parameter - furNoiseUVScale
* Vector parameter - furLength
* Vector parameter - furMaxLayers
* Vector parameter - furMinLayers
* Vector parameter - orderNumber
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_fur.sps
### Vertex Layouts Supported
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Clouds Fast Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gScatterG_GSquared_PhaseMult_Scale
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_fast.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Detail Dpm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
## Shader Files Supported
* normal_diffspec_detail_dpm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Vehicle Paint3 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint3_enveff.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Trees Normal Spec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - SpecSampler
* Texture parameter - BumpSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* trees_normal_spec_tnt.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Clouds Animsoft Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Texture parameter - DetailDensitySampler
* Texture parameter - DetailNormalSampler
* Texture parameter - DetailDensity2Sampler
* Texture parameter - DetailNormal2Sampler
* Texture parameter - DepthMapTexSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gSoftParticleRange
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gAnimBlendWeights
* Vector parameter - gAnimSculpt
* Vector parameter - gAnimCombine
* Vector parameter - gNearFarQMult
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gScatterG_GSquared_PhaseMult_Scale
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_animsoft.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Decal Amb Only Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - AmbientDecalMask
## Shader Files Supported
* decal_amb_only.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Detail Dpm Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_diffspec_detail_dpm_tnt.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Water Riverocean Shader
## Shader Parameters
* Texture parameter - FogSampler
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_riverocean.sps
### Vertex Layouts Supported
# PCT - Position, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Cm Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Texture parameter - lookupSampler
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_cm_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord3, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Vehicle Paint2 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint2_enveff.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Blurredrotor Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - dirtLevelMod
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor
## Shader Files Supported
* vehicle_blurredrotor_emissive.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# PNCTT - Position, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Terrain Cb W 4lyr Cm Pxm Tnt Shader
## Shader Parameters
* Texture parameter - TintPaletteSampler
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Texture parameter - lookupSampler
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* terrain_cb_w_4lyr_cm_pxm_tnt.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord3, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Water Rivershallow Shader
## Shader Parameters
* Texture parameter - FlowSampler
* Texture parameter - FogSampler
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleSpeed
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_rivershallow.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint7 Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - SnowSampler0
* Texture parameter - SnowSampler1
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint7_enveff.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Terrain Cb W 4lyr 2tex Pxm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - heightMapSamplerLayer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - heightMapSamplerLayer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - heightMapSamplerLayer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - heightMapSamplerLayer3
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - heightBias3
* Vector parameter - heightScale3
* Vector parameter - heightBias2
* Vector parameter - heightScale2
* Vector parameter - heightBias1
* Vector parameter - heightScale1
* Vector parameter - heightBias0
* Vector parameter - heightScale0
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_2tex_pxm.sps
### Vertex Layouts Supported
# PNCCTTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, TexCoord3, Tangent
# Required Fields
*2 Color Layers
*3 UV Layers
# Ped Wrinkle Cloth Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_wrinkle_cloth.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Normal Spec Reflect Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_reflect_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Parallax Specmap Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - parallaxScaleBias
## Shader Files Supported
* parallax_specmap.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Detail Dpm Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_detail_dpm_tnt.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Ped Wrinkle Cloth Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - SnowSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_wrinkle_cloth_enveff.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Water Poolenv Shader
## Shader Parameters
* Vector parameter - FogColor
* Vector parameter - SpecularFalloff
* Vector parameter - SpecularIntensity
* Vector parameter - RippleScale
* Vector parameter - RippleBumpiness
## Shader Files Supported
* water_poolenv.sps
### Vertex Layouts Supported
# PT - Position, TexCoord0
# Required Fields
*1 UV Layer
# Normal Spec Reflect Emissivenight Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* normal_spec_reflect_emissivenight.sps
* normal_spec_reflect_emissivenight_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Trees Lod Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* trees_lod_tnt.sps
### Vertex Layouts Supported
# PNCCT - Position, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Decal Diff Only Um Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - umGlobalOverrideParams
* Vector parameter - umGlobalParams
## Shader Files Supported
* decal_diff_only_um.sps
### Vertex Layouts Supported
# PCCT - Position, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# PBBCCT - Position, BlendWeights, BlendIndices, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Vehicle Paint7 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint7.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Vehicle Paint4 Emissive Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specular2ColorIntensity
* Vector parameter - specular2Factor
* Vector parameter - specTexTileUV
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - emissiveMultiplier
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DiffuseTexTileUV
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint4_emissive.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Normal Pxm Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_pxm_tnt.sps
* normal_tnt_pxm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Blend 2lyr Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - lookupSampler
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* blend_2lyr.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# PBBNCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Trees Normal Diffspec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - SpecSampler
* Texture parameter - BumpSampler
* Vector parameter - ShadowFalloff
* Vector parameter - AlphaTest
* Vector parameter - AlphaScale
* Vector parameter - SelfShadowing
* Vector parameter - UseTreeNormals
* Vector parameter - WindGlobalParams
* Vector parameter - umGlobalParams
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* trees_normal_diffspec_tnt.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Ped Default Cloth Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_default_cloth.sps
### Vertex Layouts Supported
# PBBNCCT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0
# Required Fields
*2 Color Layers
*1 UV Layer
# Mirror Crack Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - gMirrorCrackSampler
* Texture parameter - SpecSampler
* Vector parameter - gMirrorBounds
* Vector parameter - useTessellation
* Vector parameter - gMirrorCrackAmount
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
## Shader Files Supported
* mirror_crack.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Glass Displacement Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - displParams
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* glass_displacement.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Spec Detail Dpm Vertdecal Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_spec_detail_dpm_vertdecal_tnt.sps
### Vertex Layouts Supported
# PNCTTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*4 UV Layers
# Cloth Normal Spec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* cloth_normal_spec_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_diffspec.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Glass Emissivenight Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - emissiveMultiplier
## Shader Files Supported
* glass_emissivenight.sps
* glass_emissivenight_alpha.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Decal Pxm Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - parallaxSelfShadowAmount
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_decal_pxm_tnt.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, TexCoord2, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Normal Spec Dpm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
## Shader Files Supported
* normal_spec_dpm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Weapon Emissive Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Vector parameter - matMaterialColorScale
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - emissiveMultiplier
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* weapon_emissive_tnt.sps
### Vertex Layouts Supported
# PBBNCT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Clouds Anim Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Texture parameter - DetailDensitySampler
* Texture parameter - DetailNormalSampler
* Texture parameter - DetailDensity2Sampler
* Texture parameter - DetailNormal2Sampler
* Texture parameter - DepthMapTexSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gSoftParticleRange
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gAnimBlendWeights
* Vector parameter - gAnimSculpt
* Vector parameter - gAnimCombine
* Vector parameter - gNearFarQMult
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gScatterG_GSquared_PhaseMult_Scale
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_anim.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Vehicle Paint3 Lvr Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler3
* Texture parameter - DirtSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - 1025094733
* Vector parameter - reflectivePower
* Vector parameter - specular2Color_DirLerp
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_paint3_lvr.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, TexCoord1
# Required Fields
*1 Color Layer
*2 UV Layers
# Normal Spec Detail Dpm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
## Shader Files Supported
* normal_spec_detail_dpm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Normal Spec Batch Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - gLodFadeTileScale
* Vector parameter - gLodFadePower
* Vector parameter - gLodFadeRange
* Vector parameter - gLodFadeStartDist
* Vector parameter - vecBatchAabbMin
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* normal_spec_batch.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Ped Decal Exp Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_decal_expensive.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Clouds Altitude Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Texture parameter - DetailDensitySampler
* Texture parameter - DetailNormalSampler
* Texture parameter - DetailDensity2Sampler
* Texture parameter - DetailNormal2Sampler
* Texture parameter - DepthMapTexSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gSoftParticleRange
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gAnimBlendWeights
* Vector parameter - gAnimSculpt
* Vector parameter - gAnimCombine
* Vector parameter - gNearFarQMult
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gScatterG_GSquared_PhaseMult_Scale
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_altitude.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Spec Reflect Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - SpecSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
## Shader Files Supported
* spec_reflect_decal.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb W 4lyr Cm Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Texture parameter - lookupSampler
* Vector parameter - materialWetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_w_4lyr_cm.sps
### Vertex Layouts Supported
# PNCTTT - Position, Normal, Colour0, TexCoord0, TexCoord1, Tangent
# Required Fields
*1 Color Layer
*2 UV Layers
# Parallax Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - parallaxScaleBias
## Shader Files Supported
* parallax.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Detail Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - DetailSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_diffspec_detail_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Detail Dpm Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DetailSampler
* Texture parameter - heightSampler
* Texture parameter - BumpSampler
* Vector parameter - detailSettings
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - heightBias
* Vector parameter - heightScale
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - tessellationMultiplier
## Shader Files Supported
* normal_detail_dpm.sps
### Vertex Layouts Supported
# PNCTTTT - Position, Normal, Colour0, TexCoord0, TexCoord4, TexCoord5, Tangent
# Required Fields
*1 Color Layer
*3 UV Layers
# Vehicle Cloth2 Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - DamageSampler
* Texture parameter - DiffuseSampler2
* Texture parameter - DirtSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffTexTileUV
* Vector parameter - envEffScale
* Vector parameter - envEffThickness
* Vector parameter - diffuse2SpecMod
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularFresnel
* Vector parameter - dirtColor
* Vector parameter - dirtLevelMod
* Vector parameter - matDiffuseColor2
* Vector parameter - matDiffuseColor
* Vector parameter - DamageTextureOffset
* Vector parameter - DamageMultiplier
* Vector parameter - BoundRadius
* Array parameter - None
## Shader Files Supported
* vehicle_cloth2.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Normal Diffspec Tnt Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TintPaletteSampler
* Texture parameter - BumpSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpiness
* Vector parameter - SpecDesaturateExponent
* Vector parameter - SpecDesaturateIntensity
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFresnel
* Vector parameter - tintPaletteSelector
## Shader Files Supported
* normal_diffspec_tnt.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Reflect Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
## Shader Files Supported
* reflect_decal.sps
### Vertex Layouts Supported
# PNCT - Position, Normal, Colour0, TexCoord0
# Required Fields
*1 Color Layer
*1 UV Layer
# Clouds Soft Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Texture parameter - DepthMapTexSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gSoftParticleRange
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gNearFarQMult
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gScatterG_GSquared_PhaseMult_Scale
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_soft.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Decal Nodiff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_decal_nodiff.sps
### Vertex Layouts Supported
# PBBNCCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Terrain Cb 4lyr 2tex Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_4lyr_2tex.sps
### Vertex Layouts Supported
# PNCCTTT - Position, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
# Normal Spec Wrinkle Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - WrinkleMaskSampler_0
* Texture parameter - WrinkleMaskSampler_1
* Texture parameter - WrinkleMaskSampler_2
* Texture parameter - WrinkleMaskSampler_3
* Texture parameter - WrinkleSampler_A
* Texture parameter - WrinkleSampler_B
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Vector parameter - HardAlphaBlend
* Vector parameter - useTessellation
* Vector parameter - bumpiness
* Vector parameter - specMapIntMask
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - wrinkleMaskStrengths3
* Vector parameter - wrinkleMaskStrengths2
* Vector parameter - wrinkleMaskStrengths1
* Vector parameter - wrinkleMaskStrengths0
## Shader Files Supported
* normal_spec_wrinkle.sps
### Vertex Layouts Supported
# PBBNCTT - Position, BlendWeights, BlendIndices, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Sky System Shader
## Shader Parameters
* Texture parameter - NoiseSampler
* Texture parameter - perlinSampler
* Texture parameter - highDetailSampler
* Texture parameter - StarFieldSampler
* Texture parameter - ditherSampler
* Texture parameter - moonSampler
* Vector parameter - noisePhase
* Vector parameter - noiseDensityOffset
* Vector parameter - noiseSoftness
* Vector parameter - noiseThreshold
* Vector parameter - noiseScale
* Vector parameter - noiseFrequency
* Vector parameter - moonColor
* Vector parameter - lunarCycle
* Vector parameter - moonIntensity
* Vector parameter - moonPosition
* Vector parameter - moonDirection
* Vector parameter - starfieldIntensity
* Vector parameter - speedConstants
* Vector parameter - horizonLevel
* Vector parameter - effectsConstants
* Vector parameter - smallCloudColorHdr
* Vector parameter - smallCloudConstants
* Vector parameter - cloudConstants2
* Vector parameter - cloudConstants1
* Vector parameter - cloudDetailConstants
* Vector parameter - cloudShadowMinusBaseColourTimesShadowStrength
* Vector parameter - cloudMidColour
* Vector parameter - cloudBaseMinusMidColour
* Vector parameter - sunPosition
* Vector parameter - sunDirection
* Vector parameter - sunConstants
* Vector parameter - sunDiscColorHdr
* Vector parameter - sunColorHdr
* Vector parameter - sunColor
* Vector parameter - hdrIntensity
* Vector parameter - skyPlaneParams
* Vector parameter - skyPlaneColor
* Vector parameter - zenithConstants
* Vector parameter - zenithTransitionColor
* Vector parameter - zenithColor
* Vector parameter - azimuthTransitionPosition
* Vector parameter - azimuthTransitionColor
* Vector parameter - azimuthWestColor
* Vector parameter - azimuthEastColor
* Array parameter - None
## Shader Files Supported
* sky_system.sps
### Vertex Layouts Supported
# PTT - Position, TexCoord0, TexCoord1
# Required Fields
*2 UV Layers
# Clouds Fog Shader
## Shader Parameters
* Texture parameter - DensitySampler
* Texture parameter - normalSampler
* Texture parameter - DepthMapTexSampler
* Vector parameter - cloudLayerAnimScale3
* Vector parameter - cloudLayerAnimScale2
* Vector parameter - cloudLayerAnimScale1
* Vector parameter - gSoftParticleRange
* Vector parameter - gRescaleUV3
* Vector parameter - gRescaleUV2
* Vector parameter - gRescaleUV1
* Vector parameter - gUVOffset3
* Vector parameter - gUVOffset2
* Vector parameter - gUVOffset1
* Vector parameter - gCameraPos
* Vector parameter - gNearFarQMult
* Vector parameter - gWrapLighting_MSAARef
* Vector parameter - gScaleDiffuseFillAmbient
* Vector parameter - gPiercingLightPower_Strength_NormalStrength_Thickness
* Vector parameter - gDensityShiftScale
* Vector parameter - gBounceColor
* Vector parameter - gAmbientColor
* Vector parameter - gCloudColor
* Vector parameter - gSunColor
* Vector parameter - gSunDirection
* Vector parameter - gWestColor
* Vector parameter - gEastMinusWestColor
* Vector parameter - gSkyColor
* Array parameter - None
* Array parameter - None
## Shader Files Supported
* clouds_fog.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Terrain Cb 4lyr Shader
## Shader Parameters
* Texture parameter - TextureSampler_layer0
* Texture parameter - BumpSampler_layer0
* Texture parameter - TextureSampler_layer1
* Texture parameter - BumpSampler_layer1
* Texture parameter - TextureSampler_layer2
* Texture parameter - BumpSampler_layer2
* Texture parameter - TextureSampler_layer3
* Texture parameter - BumpSampler_layer3
* Vector parameter - wetnessMultiplier
* Vector parameter - bumpSelfShadowAmount
* Vector parameter - bumpiness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
## Shader Files Supported
* terrain_cb_4lyr.sps
### Vertex Layouts Supported
# PNCCTT - Position, Normal, Colour0, Colour1, TexCoord0, Tangent
# Required Fields
*2 Color Layers
*1 UV Layer
# Normal Reflect Decal Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - BumpSampler
* Texture parameter - EnvironmentSampler
* Vector parameter - useTessellation
* Vector parameter - reflectivePower
* Vector parameter - bumpiness
## Shader Files Supported
* normal_reflect_decal.sps
### Vertex Layouts Supported
# PNCTT - Position, Normal, Colour0, TexCoord0, Tangent
# Required Fields
*1 Color Layer
*1 UV Layer
# Ped Cloth Enveff Shader
## Shader Parameters
* Texture parameter - DiffuseSampler
* Texture parameter - TextureSamplerDiffPal
* Texture parameter - VolumeSampler
* Texture parameter - BumpSampler
* Texture parameter - SpecSampler
* Texture parameter - SnowSampler
* Vector parameter - umGlobalParams
* Vector parameter - envEffFatThickness
* Vector parameter - specularIntensityMult
* Vector parameter - specularFalloffMult
* Vector parameter - specularFresnel
* Vector parameter - bumpiness
* Vector parameter - detailSettings
* Vector parameter - StubbleControl
## Shader Files Supported
* ped_cloth_enveff.sps
### Vertex Layouts Supported
# PBBNCCTTT - Position, BlendWeights, BlendIndices, Normal, Colour0, Colour1, TexCoord0, TexCoord1, Tangent
# Required Fields
*2 Color Layers
*2 UV Layers
