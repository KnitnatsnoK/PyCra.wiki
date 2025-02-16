## Optimizations inside PyCra

#### Rendering:
PyCra uses beta hardware-accelerated pygame(-ce) for rendering.
  
It uses classes inside ```pygame._sdl2.video```:  
```pygame._sdl2.video.Window```  
```pygame._sdl2.video.Renderer```  
```pygame._sdl2.video.Texture```  
(```pygame._sdl2.video.Image```)  

There are only a few minor changes to transform regular pygame-rendering with surfaces to the beta-way of doing it:  