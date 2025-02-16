## Optimizations inside PyCra
### Rendering:
PyCra uses beta hardware-accelerated pygame(-ce) for rendering.  

It uses classes inside ```pygame._sdl2.video```:  
```pygame._sdl2.video.Window```  
```pygame._sdl2.video.Renderer```  
```pygame._sdl2.video.Texture```  
(```pygame._sdl2.video.Image```)  

There are only a few minor changes to transform regular pygame-rendering with surfaces to the beta-way of doing it:
1. You use the `Window()` and `Renderer()` instead of `pygame.display.set_mode()`
2. You use `Renderer.clear()` and `Renderer.present()` instead of (some way of clearing the screen and) `pygame.display.update()`
3. You use `Texture()` or `Image()` instead of `pygame.Surface()`
4. To draw an image to the screen, you use `Texture.draw()` instead of `Surface.blit(screen)`

Example code:  
``` python
import pygame
from pygame._sdl2.video import Window, Renderer, Texture#, Image

window = Window(size=(640, 480)) # screen = pygame.display.set_mode((640, 480))
renderer = Renderer(window, accelerated=1)
# the accelerated=1 attribute enables even faster rendering

window.title = "pygame._sdl2.video example" # pygame.display.set_caption("pygame._sdl2.video example")

bird_surface = pygame.image.load("bird1.png")
bird_texture = Texture.from_surface(renderer, bird_surface) # this is how you transform a pygame.Surface to a Texture

bird_size = bird_texture.get_rect()[2:4] # bird_surface.get_size()

bird_position = (300, 200)

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()

    renderer.clear() # pygame.draw.rect(screen, (0, 0, 0), (0, 0, 640, 480))

    bird_texture.draw(dstrect=(bird_position[0], bird_position[1], bird_size[0], bird_size[1])) # screen.blit(bird_surface, (bird_position[0], bird_position[1], bird_size[0], bird_size[1]))

    renderer.present() # pygame.display.update()
```

Advantages of `Texture()` over `pygame.Surface()`:
- Faster rendering  
- Way faster and easier scaling of Textures (no slow `pygame.transform`)
- Easy rotation  
- Alpha blending  
- (More manipulation using `Image()`)  
