# Pygame `Surfaces, Rects & Bounds` Notes

### 2026-12-15 — Transparent Surfaces, Rectangles, Blitting & Screen Clamping
- **What I learned:** How to draw shapes onto a transparent `Surface` (`SRCALPHA`), manage position and boundaries with `Rect` objects, clamp movement inside `screen_rect`, and keep `player_pos` synced with `player_rect`.

#### Surfaces & Transparency (`SRCALPHA`)
- **`pygame.Surface((width, height), pygame.SRCALPHA)`:** Creates an off-screen drawing surface with per-pixel alpha transparency so the square bounding box around a drawn shape doesn't cover background pixels.
- **`pygame.draw.circle(...)`:** Draws the placeholder circle onto `player_surface` relative to that surface's own local coordinates (for example, centered at `(player_radius, player_radius)`).

#### Rectangles, Blitting & Boundary Clamping
- **`Rect` (`surface.get_rect()` / `screen.get_rect()`):** Stores position and dimensions (`x`, `y`, `width`, `height`) and makes boundary checks and positioning easy.
- **`screen_rect`:** Represents the boundaries of the main window (`800x600`) so the player's `Rect` stays inside the screen.
- **`player_rect`:** Tracks the player's rectangle and is clamped against `screen_rect` using `player_rect.clamp_ip(screen_rect)` (in-place clamping).
- **`player_pos.update(...)`:** Syncs the `Vector2` position back to `player_rect.centerx, player_rect.centery` after clamping so movement doesn't drift out of sync at the edges.
- **`screen.blit(player_surface, player_rect)`:** Draws/pastes `player_surface` (including the circle inside it) onto `screen` at the position defined by `player_rect`.

```python
import pygame

screen = pygame.display.set_mode((800, 600))
screen_rect = screen.get_rect()

player_pos = pygame.math.Vector2(400, 300)
player_radius = 40
player_surface = pygame.Surface((player_radius * 2, player_radius * 2), pygame.SRCALPHA)
pygame.draw.circle(player_surface, "white", (player_radius, player_radius), player_radius)

player_rect = player_surface.get_rect(center=(round(player_pos.x), round(player_pos.y)))

# Inside the game loop, after updating player_pos:
player_rect.center = (round(player_pos.x), round(player_pos.y))
player_rect.clamp_ip(screen_rect)
player_pos.update(player_rect.centerx, player_rect.centery)

screen.blit(player_surface, player_rect)
    