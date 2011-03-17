If you have more than one rack using the same layout of devices and connections between them, clusto can ease a lot of the data entry involved with creating and populating new racks with custom RackFactory classes:

```pycon
>>> from rackfactory import get_factory

>>> factory = get_factory('sv3-001')
>>> factory.connect_ports()
```