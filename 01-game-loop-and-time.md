# Pygame `Game Loop & Time` Notes

### 2026-12-15 — Window Setup, Main Loop & Frame-Rate Independence (`dt`)
- **What I learned:** How to initialize Pygame, create a game window, run the continuous game loop, handle window close events, and use `Clock` and `dt` (delta time) so movement speed stays consistent across different computers.

#### Window & Initialization
- **`pygame.init()`:** Starts up all Pygame modules before using display, time, or input functions.
- **`pygame.display.set_mode((800, 600))`:** Creates the main display `Surface` (`screen`) with a width of `800` pixels and height of `600` pixels.
- **`screen.fill("blue")`:** Clears the previous frame by painting the entire screen with a solid background color before drawing the new frame.

#### Main Game Loop & Events
- **`while running:`:** The continuous loop that updates game logic and redraws the screen every frame until `running` becomes `False`.
- **`pygame.event.get()`:** Reads all queued user/system events in the current frame (such as clicking the window's close button).
- **`pygame.QUIT`:** Event triggered when the player closes the window, used to set `running = False` and exit the loop cleanly.

#### FPS & Delta Time (`dt`)
- **`pygame.time.Clock()`:** Tracks time between frames and lets us cap the frame rate.
- **`fps = 60`:** Target number of frames per second.
- **`dt` (Delta Time):** Time elapsed since the previous frame, measured in **seconds** (converting milliseconds to seconds). Multiplying movement speed by `dt` makes movement frame-rate independent (e.g., `300` pixels per second instead of `300` pixels per frame).

```python
import pygame

pygame.init()

screen = pygame.display.set_mode((800, 600))
clock = pygame.time.Clock()

running = True
fps = 60
dt = 0

while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    screen.fill("blue")

    # Update & draw logic goes here

    pygame.display.flip()
    dt = clock.tick(fps) / 1000