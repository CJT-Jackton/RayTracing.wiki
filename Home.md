Offline rendering application by ray tracing.

### Features
- Spatial data structure (k-d tree)
- Photon mapping
- Procedural texture

## Getting started

Set up the render image resolution.

```c++
Screen::SetResolution( 800, 600 );
```

Create a new scene.

```c++
Scene scene( "RayTracingScene" );
```

Create a sphere and put it into the scene.

```c++
GameObject sphere1 = GameObject( "Sphere 1" );
sphere1.MoveToScene( scene );

// Move the GameObject.
sphere1.GetComponent< Transform >()->Translate( -3.413f, 1.326f, -9.88f );

// Add a Renderer component so the GameObject can be render.
Renderer* renderer1 = sphere1.AddComponent< Renderer >();

// Create a new material for the sphere.
std::shared_ptr< Material > M_Sphere{ new Material( new Phong() ) };
renderer1->material = M_Sphere;
renderer1->GetMaterial()->UseShader( Shader::Phong );

// Set up the shader parameters.
Phong* shader1 = ( Phong* ) renderer1->GetMaterial()->shader;
shader1->shininess = 1.0f;
shader1->kd = 1.0f;
shader1->ks = 1.0f;

// Create a Mesh for the GameObject
renderer1->mesh = std::make_shared< Mesh >( Mesh() );
renderer1->GetMesh()->renderer = renderer1;
std::unique_ptr< Sphere > p = std::make_unique< Sphere >();
p->radius = .5f;
renderer1->GetMesh()->AddPrimitive( std::move( p ) );
```

Add some lighting to the scene.

```c++
GameObject dLight = GameObject( "Directional Light" );
dLight.MoveToScene( scene );

dLight.GetComponent< Transform >()->Rotate( 40.0f, 15.0f, 0.0f );

// Add a Light component so the GameObject emit light.
Light* light = dLight.AddComponent< Light >();
light->type = Light::Directional;
light->color = float4( 1.0f, 0.9568627f, 0.8392157f, 1.0f );
light->color = float4( 1.0f, 1.0f, 1.0f, 1.0f );
light->intensity = 1.0f;
```

Add a camera.

```c++
Camera camera1;
camera1.MoveToScene( scene );

camera1.GetComponent< Transform >()->Translate( -3.428f, 1.283f, -12.022f );
camera1.GetComponent< Transform >()->Rotate( 25.1f, 120.0f, 0.0f );
```

Render the scene through a camera.

```c++
Camera::main = Camera::allCameras[ 0 ];
Camera::main->Render();
```

Save the render into an image.

```c++
Texture2D color = Texture2D( Screen::width, Screen::height );
BYTE* ptr = Camera::main->targetTexture.colorBuffer.GetNativeRenderBufferPtr();
color.LoadRawTextureData( ptr );
color.SaveTextureToPNG( scene.name + ".png" );
```

## Requirements

C++14 or higher. Tested on MSVC v141, no tested on other comilper yet. 

- [hlsl++](https://github.com/redorav/hlslpp)    Vector, Matrix library provided a HLSL like syntax.
- [libpng](http://www.libpng.org/pub/png/libpng.html)    Library to handle .PNG file.
- [png++](https://www.nongnu.org/pngpp/)   C++ wrapper for libpng library.
