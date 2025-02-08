## Engine User-Interface
#### Creating a new Project:
You can create a new project by following those steps: (though a test project will always be created for you)
In the PyCra window, press the Projects button:

![pycra tutorial 0](https://github.com/user-attachments/assets/f98d3d03-4be8-44bf-9104-5d390c490e6b)  
Then, press the Create-button:

![pycra tutorial 1](https://github.com/user-attachments/assets/6813ebb8-8758-4437-b007-2928e984e5a6)  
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
        └── 📁__pycache__
            └── main.cpython-312.pyc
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
        └── UI.py
        └── value_assets.py
        └── window_manager.py
```

## Programming
You can modify the main.py file inside your Project-folder located at: ```PyCra\Projects\{Project_Name}\Scripts\main.py```
By default the main.py in your project will look like this:
```
# You can import necessary modules or functions from .py files in the "Scripts" folder

# This function runs every frame, so don't do any 'while True - loops' if possible
def tick():
	pass

```

You can modify this file as much as you want. Just make sure a function named ```tick()``` with no inputs exists.