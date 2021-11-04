# Welcome to the libchar wiki!

## How to use

All the code in enclosed in the file `libchar.py`. The easiest way to use the library is to have the file in the same directory as your code, and then import the library at the start.

### Setup
Initialise the game screen with `libchar.setup()`. Optional arguments `width`, `height`, and `init_background` can be passed to specify the width, height, and background image (specified as a filepath to the resource) of the game screen.

### Agents
Objects in your game are represented as agents in libchar. Creating a new object - for example an enemy, or projectile - is as simple as creating a new agent for it using `libchar.Agent(image)`, where `image` is a path to an image that should be used to represent the Agent.

Agents have their own position, velocity and rotation, and will be automatically moved and drawn each frame by the library.

Calling `libchar.update()` will progress the game by one frame. Agents will be redrawn, and their positions updated based on their velocity. You'll probably want to place this function inside a `while True:` loop, to step your game every frame.

Agents can be assigned any number of user-defined tag strings, using `Agent.add_tag(tag)`. Tags act like labels for your agents, allowing to group together similar objects. For example, all enemies in your game might be assigned a tag "enemy". `Agent.is_colliding_tag(tag)` allows you to check if a certain agent is touching any other agent with some tag `tag`.


