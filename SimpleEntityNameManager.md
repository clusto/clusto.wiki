In order to automatically discover and create new server objects, Clusto needs to be able to generate new names for objects. SimpleEntityNameManagers provide an allocate(Driver) method that creates a new instance and generates a name for it.

```pycon
>>> from clusto.drivers import SimpleEntityNameManager, PenguinServer

>>> names = SimpleEntityNameManager('servernames', basename='s', digits=4)
>>> server = names.allocate(PenguinServer)
```
This will create a new server instance with a name like “s0000”