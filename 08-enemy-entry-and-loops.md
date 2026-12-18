# Pygame Enemy Entry & Loop Motion Notes

**2026-12-19 – Formation Entry, Envelope Loops & Drift**

* **What I learned:** How an `Enemy` sprite enters toward its formation slot using a curved loop (`lerp` + `envelope`), locks onto its target, and handles drift/cleanup cleanly.

## Constructor & Setup
* **Sprite & visuals:** `super().__init__(*groups)` registers the enemy; `base_image`, `pos`, `start_pos`, and `rect` keep rendering and coordinates aligned.
* **Motion parameters:** `speed`, `hp`, `points`, `entry_dir`, `target_x`, `target_y`, `drift_speed`, `entry_duration`, and `loop_radius` configure the enemy behavior.

## Lifecycle in `update`
* **Loop entry:** Normalized progress `t` interpolates `start_pos.lerp(target, t)` and adds a circular offset scaled by `envelope = math.sin(t * math.pi)`.
* **Why `envelope`:** `sin(t * pi)` is `0` at `t = 0` and `t = 1`, so the loop starts and lands smoothly without snapping.
* **Arrival & drift:** Once `t >= 1.0`, the enemy locks onto `target` with `arrived = True`; any downward `drift_speed * dt` is a separate post-entry/dive phase, and `self.kill()` cleans up sprites past `screen_rect.bottom`.

```python
t = min(1.0, self.entry_time / max(0.001, self.entry_duration))
base_pos = self.start_pos.lerp(self.target, t)
envelope = math.sin(t * math.pi)
angle = t * math.tau
offset = pygame.Vector2(math.cos(angle), math.sin(angle)) * self.loop_radius * envelope
self.pos = base_pos + offset