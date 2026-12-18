# Pygame Collisions & Cleanup Notes

**2026-12-19 – Hit Detection, Scoring, Game Over & Cleanup**

* **What I learned:** How to resolve bullet-enemy hits and scoring, trigger `game_over` on proximity/contact, and reset state cleanly without leftover sprites.

## Collision Flows
* **Player shots vs. enemies:** `groupcollide(enemies, bullets, False, True)` keeps enemies alive until `hp <= 0`, removes hit bullets, subtracts `len(hit_bullets)` from `enemy.hp`, adds `enemy.points` to `score`, and calls `enemy.kill()`.
* **Enemy contact & proximity:** Skip enemies with `not enemy.arrived`; if distance to player `<= trigger_radius` (`55.0`) or `enemy.rect.bottom >= player.rect.top`, set `game_over = True`.
* **Bounds & reset cleanup:** Calling `self.kill()` on off-screen sprites keeps groups light; on restart, clear groups, reset timers/`score`/state so no run state leaks.

```python
hits = pygame.sprite.groupcollide(enemy_group, bullet_group, False, True)
for enemy, hit_bullets in hits.items():
    enemy.hp -= len(hit_bullets)
    if enemy.hp <= 0:
        score += enemy.points
        enemy.kill()