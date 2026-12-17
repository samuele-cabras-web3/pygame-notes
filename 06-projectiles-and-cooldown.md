# Pygame Projectiles & Cooldown Notes

**2026-12-17 — Bullet Spawning, Cooldown Spacing & Sprite Scaling**

* **What I learned:** How to spawn a single projectile column from the player's ship, space consecutive shots cleanly using a `dt`-based `fire_cooldown` timer, and balance projectile sprite scale against visual gap and silhouette.

## Single-Column Spawning & Cooldown Timing

* **Single `Bullet` instantiation:** Spawning one `Bullet` centered on the ship's nose (`self.rect.centerx`, `self.rect.top - 10`) keeps firing clean and avoids unintended overlapping streams.
* **Frame-rate independent cooldown:** Decrementing `self.fire_timer -= dt` every frame (in seconds) and resetting `self.fire_timer = self.fire_cooldown` upon firing ensures consistent fire rates regardless of FPS.
* **Controlling the visual gap:** The distance between consecutive bullets equals `speed * fire_cooldown`. Keeping `fire_cooldown` high enough relative to `bullet.rect.height` guarantees distinct projectiles instead of a continuous beam.

## Projectile Sprite Scaling & Silhouette

* **Scale affects both size and perceived gap:** Using `pygame.transform.scale(base_img, (width, height))` changes how prominent the shot looks against the ship—scaling up too tall shrinks the visible empty space between shots.
* **Asset shape matters:** A narrow line sprite looks thin even when scaled up; a wider rounded/glowing head tapering into a tail reads much more clearly on a dark background.

```python
class Player(pygame.sprite.Sprite):
    def __init__(self, x, y, *groups):
        super().__init__(*groups)
        self.fire_cooldown = 0.26
        self.fire_timer = 0.0

    def update(self, dt, keys, screen_rect, *args, **kwargs):
        self.fire_timer -= dt
        return super().update(*args, **kwargs)

    def shoot(self, bullet_group):
        up = pygame.Vector2(0, -1)
        Bullet(self.rect.centerx, self.rect.top - 10, up, bullet_group)
```