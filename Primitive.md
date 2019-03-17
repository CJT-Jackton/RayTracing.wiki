Primitive is the basic render object. Every mesh in the scene is composed by a numbers of primitives. Different type of primitive has different definition. This program has two types of primitive, triangle and sphere.

## Triangle

A triangle is defined by 3 vertices, along with the normal vector, texture coordinate and color of each vertices.

```hlsl
float3 vertices[3];
float3 normals[3];
float2 uv[3];
float4 color[3];
```

## Sphere

A sphere is defined by center and radius.

```hlsl
float3 center;
float radius;
```
