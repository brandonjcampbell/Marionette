# Marionette

**Puppet animation for still images. One HTML file, no dependencies.**

Drop in a single illustration and bring it to life — breathing, swaying, flickering — without redrawing a frame. Built for game dev, where you have a hundred pieces of art and no animator.

Open `index.html` in a browser. That's the install.

## Workflow

Five modes, left to right:

| Mode | What you do |
|---|---|
| **Depth Map** | Load the source image and a depth map (or paint one). Depth drives parallax and focal depth-of-field: a part further back follows a bend less, so turns read as volume. Depth never lights the picture. |
| **Skeleton** | Place nodes and connect them into a rig. A root node anchors the puppet. |
| **Weight Paint** | Paint how much each pixel follows each node, so a swaying arm doesn't drag the torso with it. |
| **Animate** | Give every node a motion: an angle, an effect (translate, etc.), and a waveform — sine, custom-drawn, whatever — with amplitude, frequency, and phase. A camera node adds global drift and focus. Everything is periodic, so it loops forever with no keyframes. |
| **Card** | Preview the animated puppet on a 350×490 card frame, for games that present characters as cards. |

The depth controls start where the Godot runtime (VisitorsLite's puppet) plays by default: depth on, strength 0.5×, blur 6px, read as the mean of a 3×3 grid of taps spaced that far apart, so a rig looks here the way it moves in the game.

**Bake** collects every frequency in the rig, finds the loop length, and renders the animation out as a sprite strip. Save/load keeps the whole project (image, depth, skeleton, weights, waveforms) as JSON.

## Why waveforms instead of keyframes

Idle animation for a character portrait is almost always *periodic*: breathing, blinking, flame, water, wind. Keyframes are the wrong tool for that — you end up hand-placing the same cycle over and over. A waveform per node is one line of parameters, loops perfectly by construction, and composes: a slow sway plus a fast flicker is two waveforms, not a timeline.

## Status

Working and in active use for my own game art. Rough edges are rough. Designed mobile-first for the touch-friendly controls, but it's at home on a desktop with a big canvas.
