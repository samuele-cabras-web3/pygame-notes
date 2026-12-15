# Pygame `Vectors & Movement` Notes

### 2026-12-15 — Direction Vectors, Diagonal Normalization & Frame-Rate Movement
- **What I learned:** How to represent position and movement direction using `pygame.math.Vector2`, read keyboard input, normalize diagonal vectors so diagonal movement isn't faster, and check non-zero vectors efficiently with `magnitude_squared()`.

#### Position & Direction (`Vector2`)
- **`pygame.math.Vector2(x, y)`:** Stores 2D coordinates or direction components `(x, y)` cleanly instead of juggling separate variables or immutable tuples.
- **`player_pos`:** Holds the current 2D position of the player (for example, starting at the center of the screen).
- **`player_dir`:** Holds the movement direction vector for the current frame. Resetting it to `(0, 0)` at the start of the movement step prevents old key presses from sticking.

#### Keyboard Input & Diagonal Speed
- **`pygame.key.get_pressed()`:** Returns the current state of all keys so we can check held keys like `W`, `A`, `S`, `D` or arrow keys during the frame.
- **Diagonal normalization (`vector.normalize()`):** Moving diagonally (`x` and `y` both non-zero) creates a vector with length greater than `1`, making diagonal movement faster. Normalizing scales the vector to length `1` while keeping its direction.
- **`magnitude_squared()`:** Returns the squared length of a vector (`x² + y²`) without computing a square root (`sqrt`). Checking `player_dir.magnitude_squared() > 0` is a clean, fast way to check whether the player is actually trying to move before calling `.normalize()` (avoiding zero-length vector errors).

#### Applying Movement with `dt`
- **`player_speed`:** Movement speed in **pixels per second** (e.g., `300`).
- **Movement formula:** `player_pos += player_dir * player_speed * dt` moves the player smoothly at the same real-world speed regardless of frame rate.

```python
import pygame

player_pos = pygame.math.Vector2(400, 300)
player_dir = pygame.math.Vector2(0, 0)
player_speed = 300