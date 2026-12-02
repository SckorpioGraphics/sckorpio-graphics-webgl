# Sckorpio Graphics — WebGL Graphics

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/16c5f387-b759-4543-8968-398e99b61a2f" width="100%" alt="Chapter 20 — Final Result" />
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/1246ac72-83b1-425f-a57a-c807e7ae4cde" width="100%" alt="WebGL Graphics — Complete Series" />
    </td>
  </tr>
</table>

## Overview

**WebGL Graphics** is a structured, hands-on learning series that explores the foundations of real-time graphics programming using WebGL 2.

Starting with a simple triangle, the series gradually builds an understanding of how graphics are represented, processed, transformed, and rendered on the GPU.

Rather than treating WebGL as a collection of isolated API calls, the goal is to develop a clear understanding of the rendering pipeline and progressively organize it into a reusable, object-centered rendering architecture.

By the end of the series, we will have built a foundation capable of rendering multiple objects in a camera-controlled 2D world, applying transformations, mapping textures, and working with transparency.

**Learn the fundamentals. Understand the pipeline. Build the system.**

---

## Learning Journey

The series is organized into three phases, with 20 instructional chapters and one introductory practical chapter.

### Chapter 0 — First WebGL Draw

Start from scratch. Create a WebGL 2 context, compile shaders, configure vertex data, and render the first triangle.

The goal is to understand the essential steps involved in getting something onto the screen.

### Phase 1 — WebGL Foundations

*From reusable rendering objects to a camera-based 2D world.*

| Chapter | Topic                     |
| ------- | ------------------------- |
| 01      | MeshObject & RenderSystem |
| 02      | Geometry & Indexing       |
| 03      | Primitive Topologies      |
| 04      | Dynamic Geometry          |
| 05      | Vertex Data & Color       |
| 06      | Uniforms                  |
| 07      | Multiple Objects          |
| 08      | 2D Space & Coordinates    |
| 09      | Projection Matrix         |
| 10      | View & Camera Control     |

**Goal:** Understand the rendering pipeline, organize rendering into reusable components, and establish a camera-controlled 2D world.

### Phase 2 — Transformations

*Give objects position, orientation, and scale in the world.*

| Chapter | Topic                         |
| ------- | ----------------------------- |
| 11      | Translation & Transform Class |
| 12      | Rotation                      |
| 13      | Scale                         |
| 14      | Transformation Order          |
| 15      | Model Matrix                  |

**Goal:** Understand object transformations and build a reusable Transform system that combines translation, rotation, and scale through model matrices.

### Phase 3 — Textures and Alpha

*Give the 2D world image detail and transparency.*

| Chapter | Topic                         |
| ------- | ----------------------------- |
| 16      | Textures                      |
| 17      | UV Mapping                    |
| 18      | Texture Wrapping & Repetition |
| 19      | Texture Filtering & Mipmaps   |
| 20      | Alpha & Blending              |

**Goal:** Learn how images become GPU textures, how texture coordinates work, how textures are sampled, and how transparency is rendered.

---

## What You'll Build

Throughout the series, concepts are explored through practical graphics experiments.

- Geometry built from vertices and indices.
- Different primitive topologies and dynamically updated shapes.
- Vertex colors, interpolated colors, and shader uniforms.
- A reusable `MeshObject` and `RenderSystem` architecture.
- Multiple objects rendered in a shared 2D world.
- A camera with projection and view transformations.
- A reusable `Transform` class.
- Model matrices combining translation, rotation, and scale.
- Textured geometry, UV mapping, wrapping, and mipmaps.
- Transparent textures and alpha blending.

The experiments gradually evolve from simple geometric shapes into textured graphics featuring the **Sckorpio Graphics** identity.

---

## Engineering Approach

The series follows a progressive, practical approach to graphics engineering.

**1. Understand before abstracting**

Start with the underlying WebGL operations. Understand what the GPU needs before introducing reusable architecture.

**2. Build through experiments**

Use visible, focused experiments to explore one graphics concept at a time.

**3. Organize as the system grows**

Introduce reusable components such as `MeshObject`, `RenderSystem`, and `Transform` as the rendering requirements become more sophisticated.

**4. Connect the mathematics to the visuals**

Explore coordinates, projection, camera movement, and transformations by observing their direct effects on rendered objects.

**5. Build toward a complete result**

Each phase builds on the previous one, turning individual graphics concepts into a connected rendering system.

---

## Running the Lessons

The lessons are written as JavaScript modules and run in a browser.

Clone or download the repository, navigate to its root directory, and start a local HTTP server:

```bash
python3 -m http.server 8000
```

Open the project in your browser:

```text
http://localhost:8000
```

The default lesson is **Chapter 20h**. To explore another lesson, change its module path in `index.html` to the desired chapter entry point.

> WebGL 2 support is required in your browser.

---

## What's Next?

This series establishes the graphics foundation for the next stage of the Sckorpio Graphics learning journey.

**Sckorpio Real-Time WebGL** continues beyond rendering fundamentals into topics such as:

- Animation
- Physics
- Collision
- Real-time interactive systems
- Game development foundations

The two series have distinct learning goals:

| WebGL Graphics             | Real-Time WebGL         |
| -------------------------- | ----------------------- |
| Rendering foundations      | Real-time systems       |
| Geometry and GPU data      | Animation               |
| Camera and transformations | Physics                 |
| Textures and blending      | Collision               |
| 2D rendering architecture  | Interactive experiences |

[Explore Sckorpio Real-Time WebGL](https://github.com/SckorpioGraphics/sckorpio-real-time-webgl)

---

## Sckorpio Graphics

**Explore graphics. Understand the mathematics. Engineer the rendering pipeline.**

Sckorpio Graphics is a learning and engineering initiative focused on computer graphics, real-time rendering, and graphics systems.

This series is one step in that journey.

---

\<p align="center">
&#x20; \<strong>SCORPIO GRAPHICS\</strong>\<br/>
&#x20; \<em>Building graphics from the ground up.\</em>
\</p>
