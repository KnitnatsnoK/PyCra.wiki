## PyCra's window-management

PyCra uses a custom-made `Window_Manager` class to handle window-related functionality efficiently. This class provides various attributes and methods to manage window-size, positioning, UI elements, etc.

### `Window_Manager()`

#### Attributes:

- `window`: Stores the `Window` object associated with the manager.

- `window_size`: A `vec2` object representing the window's current size.

- `renderer`: An instance of `Renderer` for rendering UI elements.

- `UI_elements`: A list containing primary UI elements.

- `second_UI_elements`: A list for secondary UI elements, typically used for overlays.

- `manual_render`: A boolean indicating whether rendering should be handled manually.

- `last_action_element`: Keeps track of the last interacted UI element.

- `fullscreen`: Boolean flag for fullscreen mode.

#### Methods:

- ```set_window_size(size: vec2)```
  - Updates the window size while keeping it centered.

- ```toggle_fullscreen()```

  - Toggles between fullscreen and windowed mode.

#### Window Management Functions:

- ```quit_engine()```

  - Closes PyCra and exits the program.

- ```set_top_window(window: Window)```

  - Updates the global top_window variable.

- ```create_window(title: str, size: vec2, pos: vec2, icon: pg.Surface, manual_render: bool, **flags: bool)```

  - Creates a new window and its corresponding Window_Manager.

  - Stores the manager in ALL_WINDOW_MANAGERS.

  - Sets the newly created window as the top window.

- ```center_vec2(size: vec2, center: vec2)```

  - Calculates a centered position for a given size.

- ```center_window(window: Window, screen_size: vec2)```

  - Centers a window on the screen.

- ```set_window_size(window: Window, size: vec2)```

  - Resizes a given window while keeping it centered.

- ```window_to_top(window: Window)```

  - Brings a window to the foreground.

- ```delete_window(window: Window)```

  - Removes a window and its Window_Manager from ALL_WINDOW_MANAGERS.

  - Destroys the window and shuts down the engine if no windows remain.

- ```delete_top_window()```

  - Deletes the currently active top window.

