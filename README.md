# UBC Vancouver · surface lightmaps

Streamed indirect lighting for the [unofficial campus walk](https://zijiazhang.github.io/ubc-threejs/). The [renderer and bake tools](https://github.com/ZijiaZhang/ubc-threejs) are maintained separately.

The walk now reads `v2`, a complete 12-sample bake of 6,318 meshes and 56,618 pages from one frozen campus. `v2/index.bin` lists each mesh with its page bounds, pack sizes and byte offsets. `v2/<base>/pack-<n>.bin` holds whole pages of at most 1 MiB in total, each stored as sky, daylight, evening and night WebP images in that order, so one byte range covers the sky and any earlier channels. `uv-<n>.bin` keeps the v1 format. The folders below stay online for older copies of the site.

The `v1/index.bin` gzip manifest lists only finished meshes. Coverage grows while the offline bake runs. Each group holds a compressed mesh-to-atlas mapping and opaque WebP tiles for daylight, evening, night and shared sky visibility. Numbered binary parts are concatenated in order before decoding. The walk requests nearby pages for the current time of day and keeps the existing lighting as a fallback.

Charts target 5 cm per texel. Each virtual page covers 640 × 640 texels plus a one-texel sampling border on each side. Lighting is computed at actual surface positions with four diffuse bounces. Dynamic shadows and nearby street lighting stay in the renderer.

The 11 Beaty Biodiversity Museum meshes use `beaty12/<base>/` for 12-sample pages traced in the campus scene. Their page numbers, dimensions and UVs match `v1`. The walk prefilters the whale's six pages onto shared vertices during packaging to avoid visible seams on mobile devices.

The six Library Garden terrain cells in `sedgewick12/` use matching surface and occluder heights. Bases 261249 and 261665 also have revised UVs for the south landing. The renderer ships the six matching index rows.
