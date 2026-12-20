# OpenGL Voxel Terrain Renderer

A CPU-driven **blocky voxel terrain renderer** built in C++ and OpenGL.  
This project served as the baseline prototype for learning 3D rendering pipelines and procedural terrain generation before re-architecting the engine into a GPU-driven pipeline in **[Vulkan 1.3 GPU-Driven Voxel Terrain Engine](https://github.com/ChanLim2004-PC/Vulkan-Voxel-Engine)**.

<p align="center">
  <img width="500" alt="OpenGL Voxel Terrain Screenshot" src="https://github.com/user-attachments/assets/bc90d962-624e-46f8-85f1-9fd497a7f042" />
</p>

---

## Core Features

- **Chunked Heightmap Terrain (`16×16` XZ Columns):** Generates per-chunk terrain heights on the CPU using two-layer 2D Perlin Noise (high-frequency surface detail `0.05` modulated by a low-frequency macro height factor `0.012`).
- **Cross-Chunk Hidden-Face Culling:** Samples a padded `18×18` height grid (`-1..16` on X/Z) per `16×16` chunk so interior and adjacent-chunk occluded faces are skipped before vertex submission.
- **Packed CPU Vertex Assembly:** Emits only exposed top and side faces (`6` floats per vertex: `pos.xyz`, `uv.xy`, and a face-type ID distinguishing top vs. side surfaces) into a contiguous `std::vector<GLfloat>` buffer.

---

## Baseline Comparison: OpenGL vs. Vulkan 1.3 Successor

| Aspect | OpenGL Version *(This Repo)* | [Vulkan 1.3 Version](https://github.com/ChanLim2004-PC/Vulkan-Voxel-Engine) |
| :--- | :--- | :--- |
| **Mesh Generation** | CPU loops (`std::vector<GLfloat>`) | GPU Compute Shaders (`8×8×8` workgroups) |
| **Terrain Representation** | Blocky `16×16` heightmap columns | Smooth `32³` 3D Marching Cubes isosurfaces |
| **Visibility Optimization** | CPU neighbor-height face culling | GPU Compute frustum culling + `vkCmdDrawIndexedIndirectCount` |
| **Streaming & Memory** | Per-chunk CPU mesh rebuild & upload | Fixed-Slot 3D ring buffer (`safeMod3D`) + `vkCmdDrawIndirect` |

---

## Performance

Measured average FPS on **Windows (NVIDIA RTX 5070)**:

<img width="720" alt="Average FPS benchmark on RTX 5070" src="https://github.com/user-attachments/assets/8cfad1ac-bb0a-4eff-9b1d-15fab8f1813c" />

---

## Tech Stack

- **Languages:** C++, GLSL
- **Graphics API & Loader:** OpenGL, GLAD
- **Libraries:** SDL3, GLM

---

## Author

**Chan Lim** — B.S. Computer Science Student @ Dankook University  
**GitHub:** [@ChanLim2004-PC](https://github.com/ChanLim2004-PC)
