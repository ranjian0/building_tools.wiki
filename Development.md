# **Building Tool Development Guide**

## 1. Getting Started

> A basic understanding of Github, Git and blender python api is required.

- Make sure you have the following:
    1. [Blender.](https://www.blender.org/)
    2. [Git.](https://git-scm.com/downloads)
    3. Text Editor / IDE of your choice for python.

        e.g
        [Sublime Text](https://www.sublimetext.com/),
        [Visual Studio code](https://code.visualstudio.com/),
        [Pycharm](https://www.jetbrains.com/pycharm/) etc.

    4. [Github](https://www.github.com) account.

- Navigate to this project's [repository](https://github.com/ranjian0/building_tool).

- Fork the project.

- Navigate to the newly created fork in your Github account.

- Clone the project into your local machine.

## 2. Project Structure

The source code for building tool is laid out in an obvious manner.

    .building
        .window
            __init__.py
            window.py
            window_ops.py
            window_props.py
            window_types.py

        ...

        __init__.py
        arch.py
        custom.py
        frame.py
        generic.py
        material.py
    
    .road
        .road
            .__init__.py
            .road.py
            .road_ops.py
            .road_props.py
        __init__.py
        array.py

    .utils
        util_common.py
        util_geometry.py
        util_material.py
        util_mesh.py

        ...
    __init__.py

In the root folder `__init__.py` can be found which servers as the addon initialization. You can expect to find:

* The addon `bl_info` used by Blender's Python API for addon meta data.
* UI definition for the addon's main panels.
* `register` and `unregister` functions.

Also in the root folder, a `utils` folder. This contains a collection of useful reusable modules and functions. Great effort has been taken to keep related functionality in common files.

Finaly, the guts of the addon is a folder called `core`. This folder contains collections of modules alongside some python files. The files include:
* `__init__.py`
* `register.py` - provides a centralized place to register classes.
* `generic.py` - contains all properties that are used by more than one module.

The modules include:

* `balcony`
* `door`
* `fill`
* `floor`
* `floorplan`
* `multigroup`
* `railing`
* `roof`
* `stairs`
* `window`

with more to be added.

Most modules contain the following 5 python files:
* `__init__.py`
* `mod.py` - contains a class to `build` geometry and `validate` the blender context.
* `mod_ops.py` - contains operators required by the module
* `mod_props.py` - contains properties required by the module.
* `mod_types.py` - contains helper functions used by the module operator.

where `mod` is the name of the module.

## 3. Environment Setup

To start contributing to the development of `Building Tool` you need to have the appropriate environment setup. Developing blender addons can be a somewhat tricky especially when using an external editor. I will provide a short overview of my setup for developing `Building Tool`.

1. You will need to get [ScriptWatcher](https://github.com/wisaac407/blender-script-watcher).
>A very handy blender addon I stumbled across that watches your project files in blender and runs your addon when you make changes.

2. Once ScriptWatcher is installed in blender, locate the ScriptWacher panel which should be in the `Properties` editor under the `Scene` tab.

3. Point ScriptWacher to the `__init__.py` file at the root of your local `Building Tool` development sources. Click `Watch Script` to run `Building Tool` in the current blender workspace.

To avoid having to repeat this steps every time, you can save the current blender workspace as a file, say `building_tool_dev.blend`. Then in the SciptWatcher settings, enable the `Watch on startup` checkbox. Now every time you open the _.blend_ file, everything will already be setup.

## 4. Making Changes

At this point, making changes to the building tools source code should not be a scary endeavour. You should be able to fix issues, add new features and refactor appropriately.

It is advisable of course to take the time to understand the portions of code you would like to change. Be sure to maintain a style consistent with the rest of the source code. I personally use `black` to handle python style, but occasionaly prefer the freedom of deciding on my own.

Unfortunately, there are no tests available to prevent blunders during development. This means that it's up to the developer to ensure that changes do what is intended.

In general, the following hints apply:
* Run `Blender` from a terminal. This allows you to watch all output from the addon including errors when testing functionality.

* Make small changes and test often.

* If adding/removing new classes, ensure you register/unregister them. Errors relating to this issue are usually vague and not helpful.

* When adding new properties, caution should be taken when defining `update` functions. Blenders documentation warns users about `Infinite Recursion`, but errors relating to this issue can be vague and seem unrelated to recursion.

* If you feel that a piece of code is used often or that it could be usefull in other areas of the addon, consider adding it in the `utils` module.

* As part of a consistent style, I have made greate effort to keep the length of functions reasonable. Less that `40 lines` is preffered.

## 5. Submitting Pull Requests

Once you are happy with the changes you have made, push them to your fork and create a pull request.