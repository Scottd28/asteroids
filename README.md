 <div align="center">

# Asteroids

**A Java recreation of the classic 2D arcade game.**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![AWT](https://img.shields.io/badge/Graphics-Java_AWT-blue?style=flat-square)](https://docs.oracle.com/javase/)

</div>

---

## About

A recreation of the classic *Asteroids* arcade game, built in Java using `java.awt`. The project explores object-oriented programming through a real-time game loop, custom vector graphics, collision detection, and entity-based game mechanics.

## Features

- **Vector Graphics:** Custom polygon rendering, rotation, and movement using trigonometry.
- **Collision Detection:** Ray-casting point-in-polygon collision checks.
- **Game Loop:** Double-buffered rendering for smooth animation.
- **Screen Wrapping:** Continuous movement across viewport boundaries.
- **HUD:** Live score, lives, frame counter, and collision status.
- **Object-Oriented Design:** Inheritance, interfaces, and polymorphism across game entities.

## Gameplay

<div align="center">

<img width="1610" height="1150" alt="image" src="https://github.com/user-attachments/assets/059b67f5-8e8b-4d00-b964-8e96b1eb29dc" />
<img width="1576" height="1200" alt="image" src="https://github.com/user-attachments/assets/a5edaa46-1b8f-49c8-9752-eaf6c0f69fb7" />

</div>

## Controls

| Key | Action |
|---|---|
| `↑` | Thrust forward |
| `↓` | Move backward |
| `←` | Rotate counter-clockwise |
| `→` | Rotate clockwise |
| `Space` | Shoot |

## Run Locally

**Requirements:** JDK 8 or later.

```bash
git clone https://github.com/Scottd28/asteroids.git
cd asteroids
javac *.java
java Asteroids
```

## Architecture

| Class | Responsibility |
|---|---|
| `Asteroids` | Game initialization, entities, score, and collisions |
| `Game` | AWT window, rendering, and game loop |
| `Shape` | Shared interface for drawable entities |
| `Polygon` / `Circle` | Geometry, transformations, and collision detection |
| `Ship` | Player movement and keyboard input |
| `Asteroid` | Asteroid movement and screen wrapping |
| `Star` | Background starfield |
| `Point` | Coordinate and geometric transformations |

---
### Contributors

<a href="https://github.com/Scottd28/ChatRoom/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Scottd28/ChatRoom" alt="Contributors" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

Original game framework by Dan Leyzberg and Art Simon.
