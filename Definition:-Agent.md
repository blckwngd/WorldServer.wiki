An agent, in terms of WorldServer, is a scripted entity that can move and act in the virtual world.
An external program is required to run the agent - i.e. a piece of Javascript that is executed in a webbrowser or a server.
This program connects to the Server, spawns an agent, controls its movements and actions, and reacts to events.

***

For example, to have a monster roam the streets of your city, you must create an agent, which spawns an Object at its given location that provides an animated 3d model of the monster. Then the agent performs tasks like changing direction and attacking players, while updating the associated objects properties (animation, position etc).

***

It must be noted, that each user (or player), who interacts with the virtual space through some kind of viewer software, is represented by an agent himself. The agent code is implemented in the viewer and translates head movements, keyboard events or gestures to actions in the virtual space.