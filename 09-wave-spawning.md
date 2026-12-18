# Pygame Wave Spawning Notes

**2026-12-19 – Enemy Formations & Spawn Timing**

* **What I learned:** How to build a data-driven `wave_queue`, spawn enemies on a timer from either side (`entry_dir`), and clamp `target_y` so formations stay readable.

## Spawn Structure
* **Grid & centering:** Compute `cols` from screen width, fix `rows`, compute `grid_width` and `margin_x`, then push dicts (`target_x`, `target_y`, `entry_dir`, `speed`, `hp`, `points`) into `wave_queue`.
* **Pacing & pop:** Decrement `spawn_timer` by `dt`; when `<= 0`, pop index `0` (`wave_queue.pop(0)`) and reset `spawn_timer = spawn_interval`.
* **Safe vertical clamp:** Compute `max_y = screen_rect.height * 0.45` and `safe_target_y = min(cfg["target_y"], max_y)` before creating `Enemy`.
* **Group registration:** Passing sprite groups into `*groups` attaches each spawned enemy directly to the active update and draw groups.

```python
if wave_queue:
    spawn_timer -= dt
    if spawn_timer <= 0:
        cfg = wave_queue.pop(0)
        start_x = -40 if cfg["entry_dir"] == -1 else screen_rect.width + 40
        safe_target_y = min(float(cfg["target_y"]), screen_rect.height * 0.45)
        Enemy(
            enemy_group,
            x=start_x,
            y=55,
            target_x=cfg["target_x"],
            target_y=safe_target_y,
            entry_dir=cfg["entry_dir"],
        )
            spawn_timer = spawn_interval