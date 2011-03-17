If you have more than one rack using the same layout of devices and connections between them, clusto can ease a lot of the data entry involved with creating and populating new racks with custom RackFactory classes:

```pycon
>>> from rackfactory import get_factory

>>> factory = get_factory('sv3-001')
>>> factory.connect_ports()
```

The get_factory call will get the ‘sv3-001’ rack instance from clusto and lookup an attribute of key=’rackfactory’ to determine which factory class should be used to fill in the rest of the information. The __init__ method of Digg201001RackFactory also creates network, console, and power switch instances with names based on the name of the rack.

The connect_ports method ensures that this rack is in the datacenter, that the network, console, and power instances are in this rack, and that their ports are all connected as intended. This gives us the basic structure of everything that will be identical across all racks with this layout.