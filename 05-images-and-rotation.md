# Pygame Images, Rotation & Git Ignore Notes

**2026-12-16 — Image Scaling, Angle Calculation, Rotation & `.gitignore`**

- **What I learned:** How to keep a clean master image (`self.original_image`) for repeated rotations without quality loss or bounding-box drift, compute rotation angles against `self.original_head_dir`, recenter `self.rect`, and keep repositories clean with `.gitignore`.

## Image Scaling & Rotation

- **Original vs. working surface:** Load and scale the sprite once into `self.original_image`, then generate `self.image` from it each frame so rotating an already-rotated `self.image` doesn't degrade quality or resize unexpectedly.
- **Head direction (`self.original_head_dir`):** Stores the direction vector the unrotated sprite points toward (e.g., up) so angle calculations match the sprite's visual front.
- **Angle & `rect` update:** Compute the angle between movement/aim direction and `self.original_head_dir`, rotate `self.original_image` with `pygame.transform.rotate(...)`, and update `self.rect` keeping its center aligned with `self.pos`.

## Repository Hygiene (`.gitignore`)

- **Ignored artifacts:** Excludes generated or local-only files (`__pycache__/`, virtual environments, OS/editor temp files) from commits.
- **Placement & tracked files:** Put `.gitignore` in the repository root; if a file was already committed earlier, untrack it explicitly with `git rm --cached`.

```python
import pygame


class Player(pygame.sprite.Sprite):
    def __init__(self, pos, *groups):
        super().__init__(*groups)
        self.pos = pygame.Vector2(pos)
        self.original_head_dir = pygame.Vector2(0, -1)
        self.original_image = pygame.Surface((48, 48), pygame.SRCALPHA)
        self.image = self.original_image.copy()
        self.rect = self.image.get_rect(center=self.pos)

    def rotate_to(self, direction: pygame.Vector2):
        if direction.length_squared() > 0:
            angle = self.original_head_dir.angle_to(direction)
            self.image = pygame.transform.rotate(self.original_image, -angle)
            self.rect = self.image.get_rect(center=self.pos)
```
