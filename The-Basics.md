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


scene.Awake()
while scene.get_running():
    scene.Update(fps_limit = 60)
    if Input.quit_event:
        scene.stop()
```
As you can see, there is a lot too unpack, however most of this will be explained later.
The `scene.get_running()` returns a `True` if the program still should be active, otherwise the function will return `False`

## Entities:
Now youre probably wondering, how can you render objects to the scene?
Well, you can add this to your code after you defined your scene:
```python
#An entity is defined with the Entity class
box = Entity(scene = scene, color = pygame.Color(255,255,255), rect = pygame.Rect(100,100,50,50))
```
This will create an entity in the scene specified, and will be rendered to the screen, without you needing to change the loop