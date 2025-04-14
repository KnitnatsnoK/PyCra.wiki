## Engine User-Interface
#### Creating a new Project:
#### You can create a new project by following those steps: (though a test project will always be created for you)  

In the PyCra window, press the Projects button:

![pycra tutorial 0](https://github.com/user-attachments/assets/6645e554-2f05-4730-9e94-ca9ea6da45a8)  
Then, press the Create-button:

![pycra tutorial 1](https://github.com/user-attachments/assets/63e0fd6f-a620-445f-911d-8986812639bc)  
In the terminal of your editor (or in the command prompt), you will get an input-request. Enter your project name and it will be created for you:
(You can just enter nothing and nothing gets created if you clicked the button accidentally)

![image](https://github.com/user-attachments/assets/ee0540f6-ed90-41fe-93ac-9ac4759d1c5c)  

Your project structure will look like this:
```
└── 📁Example Project
    └── 📁Assets
        └── Placeholder.png
        └── PyCra Icon.jpg
    └── 📁Scenes
        └── test_scene.pkl.gz
    └── 📁Scripts
        └── assets.py
        └── caches.py
        └── CUUI.py
        └── game_handler.py
        └── global_settings.py
        └── global_values.py
        └── global_variables.py
        └── imports.py
        └── joystick_manager.py
        └── main.py
        └── objects.py
        └── sound.py
        └── UI.py
        └── value_assets.py
        └── window_manager.py
```

You may notice, that the project structure is very similar to the PyCra structure. That's because the files inside a project are identical to the game engine's files. The only difference is that instead of running PyCra with ```main.py```, you run your project with ```game_handler.py``` (inside your project!!).

###### In PyCra, you can just press on the run-button or press F5 to run the project. If you want to run the game without PyCra, you can run ```game_handler.py``` (inside your project!!) to run it.

## Programming
You can modify the main.py file inside your Project-folder located at: ```PyCra\Projects\{Project_Name}\Scripts\main.py```  
By default the main.py in your project will look like this:
``` python
# You can import necessary modules or functions from .py files in the "Scripts" folder

# This function runs every frame, so don't do any 'while True - loops' if possible
def tick():
	pass

```

You can modify this file as much as you want. Just make sure a function named ```tick()``` with no inputs exists.
  
  
**Do NOT, and I repeat do NOT change the `engine_generated` or `user_creation` boolean attributes of any function or class!!  
That would mess with the scene-saving-system and you may lose all progress!**