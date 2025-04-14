# Creating your first GameObject
PyCra uses `GameObjects` for 2D Objects in a scene.  
They can get created using a function called `create_GameObject()` imported from `objects.py`.  
There are different types of GameObjects, e.g. `DynamicObjects`, `TextureObjects`, etc.  

`Dynamic(Texture)Objects` get affected by physics, that means they fall and are moved if a collision occurs.  
A global variable `GameObject.G` controls the gravity constant of physics objects and can be changed at any time.  

Using the `KEYS`-class you can read keyboard input.  
You can choose what kind of input-type you want to read: `pressed`, `down` or `up`,
wheras `up` is released and `down` is the first frame the key was pressed.  
The functions for reading those values are: `KEYS.check_pressed()`, `KEYS.check_down()` and `KEYS.check_up()`.  
The `MOUSE`-class is used for mouse input. It holds information about the mouse position, buttons and other things.  

#### Using those informations, you can already create your first `GameObject` with a small controller script:  
``` python
# You can import necessary modules or functions from .py files in the "Scripts" folder
from assets import vec2, pg
from global_settings import G
from objects import create_DynamicTextureObject
from imports import KEYS

G.value = 0
player = create_DynamicTextureObject(scene=0, layer=0, window_manager=0, pos=vec2(200, 200), size=vec2(100), image_path="PyCra Icon.jpg")

# This function runs every frame, so don't do any 'while True - loops' if possible
def tick():
	player.vel.x = 5 * (KEYS.check_pressed(pg.K_RIGHT) - KEYS.check_pressed(pg.K_LEFT))
	player.vel.y = 5 * (KEYS.check_pressed(pg.K_DOWN) - KEYS.check_pressed(pg.K_UP))
```
This script will create a controllable `GameObject` with a Texture, that can be moved using the arrow keys.  
The line `G.value = 0` removes gravity for all `GameObjects`.  
