---
title: Tiny Flight
date: 2026-11-14
summary: A mini flight simulator in a single 10 KB HTML file, with a gate course and ten hidden landmarks.
---

A small flight simulator that fits in one HTML file of about 10 KB, with no
assets and no libraries. When the page loads it generates everything with
WebGL2: a landscape of mountains, lakes and forests, drawn in a low-resolution
dithered style, with a day and night cycle.

- **Gates:** fly through striped rings to score. Each gate is worth fewer points
  the longer you take to reach it.
- **Landmarks:** ten are hidden around the map, from a lighthouse to a plane
  wreck. You get no hints.
- **Autopilot:** take your hands off the controls for six seconds and it goes
  looking for valleys.

**Controls:** arrow keys or WASD to steer (down pulls the nose up), or drag with
the mouse or a finger. `C` switches between chase and cockpit view. You need a
browser with WebGL2.

[Play Tiny Flight →]({{ "/mini-sites/tiny_flight.html" | relative_url }})

Source code: [github.com/sbremer/tiny_flight](https://github.com/sbremer/tiny_flight)
