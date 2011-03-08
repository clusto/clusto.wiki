# Overview

There are four basic components in the Clusto source code:

* <tt>clusto</tt>: Main API entry point.
* <tt>clusto.drivers</tt>: base and example drivers
* <tt>clusto.schema</tt>: the clusto database schema and ORM layer
* <tt>clusto.test</tt>: unit tests

# A simple script using Clusto

If you followed the instructions on the [Installing Clusto](http://clusto.org/getting_started.html) page, you should have a basic clusto configuration in /etc/clusto/clusto.conf.  Clusto scripts start with a call to <tt>init_script</tt> which reads this configuration file and sets up a connection to the clusto database:

```python
#!/usr/bin/python

import clusto
from clusto.drivers import *
from clusto.scripthelpers import init_script

init_script()
```

Running <tt>clusto-shell</tt> will give you an interactive python shell in which almost all of these steps have been performed.  The only step you'll need to execute in <tt>clusto-shell</tt> is <tt>from clusto.drivers import *</tt>.

# Types and Drivers

Clusto implements two mechanisms to distinguish between kinds of entities: **types** and **drivers**.  Every Driver declares its type name and driver name in the class declaration, using the <tt>_driver_name</tt> and <tt>_clusto_type</tt> class attributes.  No two Drivers may share the same driver name, because it is this name that is stored in the database and used to determine which Driver class to instantiate for an Entity.  

Type names have no such restriction, so you can use Clusto Types to refer to classes of hardware.  For example, if you have multiple brands of network switch, all with type name "switch", then you can refer to switches without regard to brand by using the clusto type "switch".

You can see a list of loaded Drivers by examining <tt>clusto.driverlist</tt>.  You can see a list of types by examining the keys of <tt>clusto.typelist</tt>.  <tt>typelist</tt>, like <tt>driverlist</tt> is a dict mapping names to Driver classes.  However, since multiple Drivers can use the same type name, only the most recently imported Driver of a given type will be listed in <tt>typelist</tt>.

# <tt>clusto</tt>: Main API entry point

The Clusto module contains functions to handle the connection to the backend database (<tt>clusto.connect</tt>, <tt>clusto.begin_transaction</tt>, <tt>clusto.commit</tt>) and functions to find Entities in a variety of ways (<tt>clusto.get_*</tt>).  The latter functions all use the Clusto database ORM to find one or more Entities, and then wrap them in a Driver instance.  Here's an overview of the <tt>clusto.get_*</tt> functions:

## <tt>clusto.get_by_name</tt>

Every Entity in Clusto has a name, and no two Entities may have the same name, even if they have different Drivers.  This function finds an entity with the exact name specified and returns the Entity wrapped in an instance of its Driver class if found.  If the entity is not found, a LookupError is raised.

## <tt>clusto.get_entities</tt>

This function provides a way to get a list of entities, filtered in a variety of ways.  You can specify one or more of the following filters as arguments to <tt>get_entities</tt>:

* <tt>names</tt>: A list of exact name sof entities to match.
* <tt>clusto_types</tt>: A list of Type names to match.  Entities must be of one of the Types specified in order to match.  You may also specify a Driver type to specify that Entities of the same type as that Driver should be found.  For example, <tt>clusto_types=[APCRack]</tt> will find **all** Entities that are racks, not just those that have the driver APCRack.
* <tt>clusto_drivers</tt>: A list of Driver types to match.  Note that the Driver class heirarchy is ignored; searching for a Driver will not return Entities of a Driver type descendant from that Driver.  For example, specifying <tt>clusto_drivers=[BasicRack]</tt> will not find you any APCRack Entities.
* <tt>attrs</tt>: A list of attribute specifications to match.  Each member of the list passed should be a dictionary with one or more of the following keys: <tt>key</tt>, <tt>number</tt>, <tt>subkey</tt>, and <tt>value</tt>.  More on Attributes later.

Examples:

Fetch one server by name:

```pycon
>>> clusto.get_by_name("server1")
[PenguinServer(name=server1, type=server, driver=penguinserver)]
```

Fetch all switches and servers:

```pycon
>>> clusto.get_entities(clusto_types=['server', 'networkswitch'])
[PenguinServer(name=server1, type=server, driver=penguinserver),
 Cisco2960(name=switch1, type=networkswitch, driver=cisco2960)]
```

The same example, this time without knowing the type names for PenguinServer and Cisco2960:

```pycon
>>> clusto.get_entities(clusto_types=[PenguinServer, Cisco2960])
[PenguinServer(name=server1, type=server, driver=penguinserver),
 Cisco2960(name=switch1, type=networkswitch, driver=cisco2960)]
## <tt>clusto.get_by_mac</tt>, <tt>clusto.get_by_serial</tt>
```

The next example is subtly different.  Where the above would return any kind of server or network switch, this will search only for PenguinServers and Cisco2960s:

```pycon
>>> clusto.get_entities(clusto_drivers=[PenguinServer, Cisco2960])
[PenguinServer(name=server1, type=server, driver=penguinserver),
 Cisco2960(name=switch1, type=networkswitch, driver=cisco2960)]
```

## <tt>clusto.get_by_mac</tt>, <tt>clusto.get_by_serial</tt>

These functions are shortcuts for <tt>clusto.get_entities</tt>.  They run <tt>get_entities</tt> with the <tt>attrs</tt> arguments necessary to search for hosts by MAC address or serial number.

## <tt>clusto.get</tt>

This is a simple catch-all "give me some hosts" function.  You can pass one of the following, and receive a list of entities that match:

* name
* serial number
* IP address
* MAC address

This function is used by the script <tt>clusto-info</tt> to find information about an Entity.
