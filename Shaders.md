## Built-in variables
```c++
"WorldViewProjMatrix",		// World * view * projection
"ViewMatrix",			// Camera view matrix
"ViewProjMatrix",		// View * projection
"WorldMatrix",			// Model to world matrix
"ProjectionMatrix",		// Camera projection matrix
"ReflectViewProjMatrix",        // World * reflect_view * projection
"WorldReflectViewProjMatrix",	// World * reflect_view * projection matrix,
"CameraRightVector",		// Camera "Right" direction
"CameraUpVector",		// Camera "Up" direction
"CameraPosition",		// Camera world position
"CameraDirection",		// Camera "Forward" direction
"Time",				
"FrameTime",			
"ZNearZFarFov",			
"ObjectPosition",		
"ObjMinBoxPoint",
"ObjMaxBoxPoint",
"ShadowMapLightViewProjMatrix",	
"ShadowMapTextureMatrix",	
"BoneMatrixs4x3",		
"ShadowMapLightPos",		
"ShadowMapLightDirection",	
"WindowSize",			
"RenderTargetParams",		// Render Target params  xy = size in pixels, zw = 1 / size in pixels
"TexturePixelSize",
"Transparency",
"FogColor",			
"FogStart",					
"FogEnd",				
"FogDensity",					
"GlobalAmbient",		// Global ambient value of lighting
"GlobalLightIntensity"		// Global intensity value of lighting
```

### Usage syntax
`ParamNameAuto UserParamName Built-InName DefaultValue`
### Example
```c++
ParamNameAuto wvp WorldViewProjMatrix 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0 1.0/
ParamNameAuto ZNearZFar ZNearZFarFov 0.16/
```