# Server architecture

### Game Engine

 * contains a list of Game objects and allows to manipulate them (create, destroy, update, list)
 * starts the network module and provides a bridge between it and games
 * loads the different actions and components from modules, and exposes them through the network module

### Game

 * is an EntityManager and thus has a list of entities and components
 * is an ActionManager and thus has a list of actions that it will apply to components
 * detects changes to any of its components and inform the Game Engine that a change occurred, sending the corresponding data along