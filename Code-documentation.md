# Overview

There are four basic components in the Clusto source code:

* <tt>clusto</tt>: Main API entry point.
* <tt>clusto.drivers</tt>: base and example drivers
* <tt>clusto.schema</tt>: the clusto database schema and ORM layer
* <tt>clusto.test</tt>: unit tests

# A simple script using Clusto

If you followed the instructions on the [Installing Clusto](http://clusto.github.com/sphinx/getting_started.html) page, you should have a basic clusto configuration in /etc/clusto/clusto.conf.  Clusto scripts start with a call to <tt>init_script</tt> which reads this configuration file and sets up a connection to the clusto database:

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

# <tt>clusto.drivers</tt>: base and example drivers

All Driver classes in Clusto descend from the base class <tt>Driver</tt>.  This class implements basic functionality useful to all Drivers.  Using the functions in <tt>Driver</tt>, a Driver class usually need not ever access clusto's database layer directly.  All attributes can be read and written through the methods of the Driver class.

The Driver class provides functions for the following:

* Selecting the appropriate Driver for an Entity
* Attribute listing and setting
* A "contains" relationship for all Drivers

## Driver selection

To wrap an Entity in an instance of the appropriate Driver class, one simply creates an instance of <tt>Driver</tt>:

```pycon
>>> server = clusto.get_by_name('server1')
>>> entity = server.entity
>>> entity
Entity(name=server1, driver=penguinserver, clustotype=server, version=20943, deleted_at_version=None)
>>> Driver(entity)
PenguinServer(name=server1, type=server, driver=penguinserver)
```
Usually it is not necessary to work directly with Entities like this.

Note what happened on that last line: we attempted to instantiate an instance of class <tt>Driver</tt>, but instead, we got back an instance of class <tt>PenguinServer</tt>.  <tt>Driver</tt> uses some special Python magic under the hood to pull off this sleight of hand.  <tt>Driver</tt> keeps a registry of driver names for all of its subclasses through the use of a Python "metaclass" (the __metaclass__ class attribute).  When one attempts to directly instantiate a Driver for an Entity, the <tt>Driver</tt> instance turns itself into an instance of the appropriate class (in this case, <tt>PenguinServer</tt>) by assigning to <tt>self.__class__</tt>.  This is somewhat unorthodox (but accepted and well-defined) Python trickery, but the end result is a very intuitive code interface.

## Implementing a new Driver

Let's make a new kind of rack.  This is going to be a half-height rack with just 20 rack units, made by an imaginary company called Acme.  We'll use the <tt>BasicRack</tt> driver shipped with clusto:

```python
#!/usr/bin/python

from clusto.drivers.locations.racks import BasicRack

class AcmeHalfHeighRack(BasicRack):
    # Every Driver must specify a _clusto_type
    _clusto_type = "rack"

    # Every Driver must specify a unique _driver_name.  It should be a lowercase version of the Driver name.
    _driver_name = "acmehalfheighrack"

    _properties = {'minu':1,
                   'maxu':20}
```

That's it!  BasicRack does the rest of the work.  In fact, BasicRack even provides a <tt>_clusto_type</tt> class property, so it was not strictly necessary to specify one in <tt>AcmeHalfHeightRack</tt>.  If Acme's half-height racks can do something special (perhaps remote, unattended ejection of servers?), then we can provide access to this functionality by adding class methods to <tt>AcmeHalfHeightRack</tt>.

Let's create a new half-height rack:

```pycon
>>> rack = AcmeHalfHeightRack("rack2")
>>> rack
AcmeHalfHeightRack(name=rack2, type=rack, driver=acmehalfheighrack)
```

The rack has been created and added to the database.  Now let's create a server and add it to the rack at position 10:

```pycon
>>> rack.insert(PenguinServer("server2"), 10)
```

Just to make sure our half-height rack type enforces the fact that it only has 20 positions available, let's try creating a third server and putting it in position 30:

```pycon
>>> rack.insert(PenguinServer("server3"), 30)
Traceback (most recent call last):
...
```

rack.insert() raised an exception because the specified position is too high.

Finally, let's list what's in our rack:

```pycon
>>> rack.contents()
[PenguinServer(name=server2, type=server, driver=penguinserver)]
```