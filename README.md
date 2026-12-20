# OpenGL Voxel Terrain Renderer

A CPU-driven **blocky voxel terrain renderer** built in C++ and OpenGL 4.1 Core.  
This project served as the baseline prototype for learning 3D rendering pipelines and procedural terrain generation before re-architecting the engine into a GPU-driven pipeline in **[Vulkan 1.3 GPU-Driven Voxel Terrain Engine](https://github.com/ChanLim2004-PC/Vulkan-Voxel-Engine)**.

<p align="center">
  <img width="500" alt="OpenGL Voxel Terrain Screenshot" src="https://github.com/user-attachments/assets/bc90d962-624e-46f8-85f1-9fd497a7f042" />
</p>

---

## Core Features

- **Dynamic Chunk Streaming (`15×15` Active Grid):** Tracks camera position to load `16×16` XZ heightmap columns within a 7-chunk radius (225 active chunks) in a `std::map`, allocating per-chunk VAOs/VBOs on entry and freeing GPU buffers on exit.
- **Cross-Chunk Hidden-Face Culling:** Samples a padded `18×18` two-layer Perlin Noise height grid (`-1..16` on X/Z) per chunk so interior and adjacent-chunk occluded block faces are skipped on the CPU before upload.
- **Textured Voxel Rendering:** Packs exposed top/side faces (`6` floats/vertex: position, UV, face-type ID) into contiguous `std::vector<GLfloat>` buffers and renders mipmapped block textures (dirt, grass side/top) loaded via `stb_image`.

---

## Baseline Comparison: OpenGL vs. Vulkan 1.3 Successor

| Aspect | OpenGL 4.1 Version *(This Repo)* | [Vulkan 1.3 Version](https://github.com/ChanLim2004-PC/Vulkan-Voxel-Engine) |
| :--- | :--- | :--- |
| **Mesh Generation** | CPU loops (`std::vector<GLfloat>`) | GPU Compute Shaders (`8×8×8` workgroups) |
| **Terrain Representation** | Blocky `16×16` heightmap columns | Smooth `32³` 3D Marching Cubes isosurfaces |
| **Visibility & Culling** | CPU neighbor hidden-face culling | GPU Compute frustum culling + `vkCmdDrawIndexedIndirectCount` |
| **Streaming & Submission** | `15×15` `std::map` load/unload, 225 `glDrawArrays` calls/frame | `22×8×22` Fixed-Slot 3D ring buffer (`safeMod3D`) + `vkCmdDrawIndirect` |

---

## Performance

Measured average FPS on **Windows (NVIDIA RTX 5070)**:

<img width="720" alt="Average FPS benchmark on RTX 5070" src="https://github.com/user-attachments/assets/8cfad1ac-bb0a-4eff-9b1d-15fab8f1813c" />

---

## Tech Stack

- **Languages:** C++, GLSL
- **Graphics API & Loader:** OpenGL 4.1 Core, GLAD
- **Libraries:** SDL3, GLM, `stb_image`

---

## Author

**Chan Lim** — B.S. Computer Science Student @ Dankook University  
**GitHub:** [@ChanLim2004-PC](https://github.com/ChanLim2004-PC)
