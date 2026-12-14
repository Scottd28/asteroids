 <div align="center">

<img src="assets/gameplay_1.png" alt="Asteroids gameplay" width="500">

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

<img src="assets/gameplay_1.png" alt="Asteroids gameplay" width="80%">

<img src="assets/gameplay_2.png" alt="Asteroids collision detection" width="80%">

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

## Contributor

<div align="center">

<img src="assets/profile-circle.png" alt="Scott Ruiz" width="110">

**Scott Ruiz**

</div>

## Acknowledgments

Original game framework by Dan Leyzberg and Art Simon.
