# The Basics of UniPygame

## Scenes:
Scenes are used to store entities and sprites, you have to create atleast one scene for UniPygame to even be viable for use.
The first scene you make needs the `surf` parameter, which needs the application window.
A basic window in UniPygame would look like this:
```python
from unipygame import *
import pygame


window = pygame.display.set_mode((1080,720))
scene = Scene(surf = window)

while scene.get_running():
    if Input.quit_event:
        scene.stop()
```