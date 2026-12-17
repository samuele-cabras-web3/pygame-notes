# Pygame Game Loop Order & Starfield Notes

**2026-12-17 — Deterministic Loop Ordering & Procedural Parallax Starfield**

* **What I learned:** Why `dt` calculation, input reading, logic updates, and rendering must follow a strict order inside `while running:`, and how to build a lightweight scrolling starfield using dictionaries and `dt`.

## Main Loop Order (`while running:`)

* **Read input early:** Call `keys = pygame.key.get_pressed()` and handle actions like firing or `K_ESCAPE` before passing `keys` to `player.update(...)`.
* **Calculate `dt` before updates:** Place `dt = clock.tick(fps) / 1000` before updating stars, movement, timers, and bullets so every entity uses the current frame's delta time.
* **Update before drawing:** Run `bullets.update(...)` and `player.update(...)` before rendering so sprites are always drawn at their latest positions.
* **Layering order:** Fill the black background and draw the starfield first, then draw bullets (`bullets.draw(screen)`), and draw the player last (`screen.blit(player.image, player.rect)`) so the ship stays on top.

## Procedural Parallax Starfield

* **Data structure:** Store each star as a dictionary with `x`, `y`, `speed`, and `size` inside a list.
* **Depth via speed & size:** Randomizing `speed` (e.g., `60` to `220`) and `size` (`1` or `2`) creates a simple parallax effect with minimal overhead.
* **Wrapping stars:** When `star["y"] > screen.get_height()`, reset `y` to `0` and pick a new random `x` across the screen width.

```python
for star in stars:
    star["y"] += star["speed"] * dt
    if star["y"] > screen.get_height():
        star["y"] = 0
        star["x"] = random.randint(0, screen.get_width())
    pygame.draw.circle(screen, (220, 220, 235), (int(star["x"]), int(star["y"])), star["size"])
```