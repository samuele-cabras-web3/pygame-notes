# Pygame `Sprite` & OOP Refactoring Notes

### 2026-12-16 — Splitting Code into Modules & Refactoring `Player` as a `Sprite`
- **What I learned:** How to organize code across multiple files (`main.py` and `actors.py`), refactor `Player` by inheriting from `pygame.sprite.Sprite`, standardize around `self.image` and `self.rect`, and forward extra arguments through `super()`.

#### Multi-File Structure & `pygame.sprite.Sprite`
- **Splitting modules (`main.py` / `actors.py`):** Separates game loop/display setup from entity classes so the codebase stays modular as new entities (like enemies) are added.
- **`pygame.sprite.Sprite` inheritance:** Gives `Player` Pygame's standard sprite interface and group compatibility instead of keeping standalone variables/functions.
- **`*groups` & `super().__init__(*groups)`:** Accepts optional sprite groups on instantiation and initializes the base `Sprite` class, registering the sprite in any passed groups.
- **`self.image` & `self.rect`:** Standard attributes expected by Pygame sprites for visual representation (`Surface` / future loaded images) and positioning/bounds.

#### `update()` & Forwarding Extra Arguments
- **`*args` and `**kwargs` in `update`:** Collect extra positional (`*args`) and keyword (`**kwargs`) arguments so the method can accept optional parameters without breaking compatibility.
- **`return super().update(*args, **kwargs)`:** Calls the parent `Sprite.update` implementation and forwards any extra positional/keyword arguments to it.

```python
import pygame


class Player(pygame.sprite.Sprite):
    def __init__(self, *groups):
        super().__init__(*groups)
        self.image = pygame.Surface((48, 48), pygame.SRCALPHA)
        self.rect = self.image.get_rect(center=(400, 300))

    def update(self, *args, **kwargs):
        return super().update(*args, **kwargs)
```
