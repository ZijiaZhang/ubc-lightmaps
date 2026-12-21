# UBC Vancouver · surface lightmaps

Streamed indirect lighting for the [unofficial campus walk](https://zijiazhang.github.io/ubc-threejs/). The [renderer and bake tools](https://github.com/ZijiaZhang/ubc-threejs) are maintained separately.

The `v1/index.bin` gzip manifest lists only finished meshes. Coverage grows while the offline bake runs. Each group holds a compressed mesh-to-atlas mapping and opaque WebP tiles for daylight, evening, night and shared sky visibility. Numbered binary parts are concatenated in order before decoding. The walk requests nearby pages for the current time of day and keeps the existing lighting as a fallback.

Charts target 5 cm per texel. Each virtual page covers 640 × 640 texels plus a one-texel sampling border on each side. Lighting is computed at actual surface positions with four diffuse bounces. Dynamic shadows and nearby street lighting stay in the renderer.
