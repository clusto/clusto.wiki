# Code Documentation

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

Running <tt>clusto-shell</tt> will give you an interactive python shell in which almost all of these steps have been performed.  The only step you'll need to execute is <tt>from clusto.drivers import *</tt>.

# Types and Drivers

Clusto implements two mechanisms to distinguish between kinds of entities: **types** and **drivers**.  Every Driver declares its type name and driver name in the class declaration, using the <tt>\_driver_name</tt> and <tt>\_clusto_type</tt> class attributes.  No two Drivers may share the same driver name, because it is this name that is stored in the database and used to determine which Driver class to instantiate for an Entity.  

Type names have no such restriction, so you can use Types to refer to classes of hardware.  For example, if you have multiple brands of network switch, all with type name "networkswitch", then you can refer to switches without regard to brand by using the Type "networkswitch".

You can see a list of loaded Drivers by examining <tt>clusto.driverlist</tt>.  You can see a list of types by examining the keys of <tt>clusto.typelist</tt>.  <tt>typelist</tt>, like <tt>driverlist</tt> is a dict mapping names to Driver classes.  However, since multiple Drivers can use the same Type, only the most recently imported Driver of a given type will be listed in <tt>typelist</tt>.

# <tt>clusto</tt>: Main API entry point

The <tt>clusto</tt> module contains functions to handle the connection to the backend database (<tt>clusto.connect</tt>, <tt>clusto.begin_transaction</tt>, <tt>clusto.commit</tt>) and functions to find Entities in a variety of ways (<tt>clusto.get\_\*</tt>).  The latter functions all use the Clusto database ORM to find one or more Entities, and then they wrap each Entity in a Driver instance.  Here's an overview of the <tt>clusto.get\_\*</tt> functions:

## <tt>clusto.get_by_name</tt>

Every Entity in Clusto has a name, and no two Entities may have the same name, even if they have different Drivers.  This function finds an entity with the exact name specified and returns the Entity wrapped in an instance of its Driver class.  If the entity is not found, a LookupError is raised.

## <tt>clusto.get_entities</tt>

This function provides a way to get a list of entities, filtered in a variety of ways.  You can specify one or more of the following filters as arguments to <tt>get_entities</tt>:

* <tt>names</tt>: A list of exact name sof entities to match.
* <tt>clusto_types</tt>: A list of Type names to match.  Entities must be of one of the Types specified in order to match.  You may also specify a Driver to specify that Entities of the same type as that Driver should be found.  For example, <tt>clusto_types=[APCRack]</tt> will find all Entities that are **racks**, not just those that have the Driver APCRack.
* <tt>clusto_drivers</tt>: A list of Drivers to match.  Note that the Driver class heirarchy is ignored; searching for a Driver will not return Entities of a Driver type descendant from that Driver.  For example, specifying <tt>clusto_drivers=[BasicRack]</tt> will not find you any APCRack Entities.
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

Note what happened on that last line: we attempted to instantiate class <tt>Driver</tt>, but instead, we got back an instance of class <tt>PenguinServer</tt>.  <tt>Driver</tt> uses some special Python magic under the hood to pull off this sleight of hand.  <tt>Driver</tt> keeps a registry of driver names for all of its subclasses through the use of a Python "metaclass" (the \_\_metaclass\_\_ class attribute).  When one attempts to directly instantiate a Driver for an Entity, the <tt>Driver</tt> instance turns itself into an instance of the appropriate class (in this case, <tt>PenguinServer</tt>) by assigning to <tt>self.\_\_class\_\_</tt>.  This is somewhat unorthodox (but accepted and well-defined) Python trickery, and the end result is a very intuitive code interface.

## Implementing a new Driver

Let's make a new kind of rack.  This is going to be a half-height rack with just 20 rack units, made by an imaginary company called Acme.  We'll subclass the <tt>BasicRack</tt> driver shipped with clusto:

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

That's it!  BasicRack does the rest of the work.  In fact, BasicRack even provides a <tt>\_clusto_type</tt> class property, so it was not strictly necessary to specify one in <tt>AcmeHalfHeightRack</tt>.  If Acme's half-height racks can do something special (perhaps remote, unattended ejection of servers?), then we can provide access to this functionality by adding methods to <tt>AcmeHalfHeightRack</tt>.

Let's create a new half-height rack:

```pycon
>>> rack = AcmeHalfHeightRack("rack2")
>>> rack
AcmeHalfHeightRack(name=rack2, type=rack, driver=acmehalfheighrack)
```

The rack has been created and added to the database.  Now let's create a server and add it to the rack at position 10:

```pycon
>>> server2 = PenguinServer("server2")
>>> rack.insert(server2,  10)
```

Just to make sure our half-height rack type enforces the fact that it only has 20 positions available, let's try creating a third server and putting it in position 30:

```
>>> server3 = PenguinServer("server3")
>>> rack.insert(server3, 30)
Traceback (most recent call last):
[...]
```

rack.insert() raised an exception because the specified position is too high.

Finally, let's list what's in our rack:

```pycon
>>> rack.contents()
[PenguinServer(name=server2, type=server, driver=penguinserver)]
```

# The "contains" Relationship

By default, any Entity can contain any other Entity.  For example, a datacenter can contain a rack:

```pycon
>>> datacenter = EquinixDatacenter("dc2")
>>> rack = APCRack("rack2")
>>> datacenter.insert(rack)
```

You can test whether one Entity contains another by using the standard python **in** operator:

```pycon
>>> rack in datacenter
True
```

Clusto uses the terms "parent" and "child" to describe the "contains" relationship.  If A contains B, then A is the "parent" of B.  If A also contains C, then B and C are "siblings".  The Driver class provides the following functions to make use of the "contains" relationship:

* <tt>driver.contents()</tt>: Returns a list of every Entity contained in this Entity.  Pass <tt>search_children=True</tt> to request that contents be retrieved from this Entity's contents, and from their contents, as far down the tree as possible.  For example, requesting a datacenter's contents with <tt>search_children</tt> will return every Entity contained inside that datacenter.  Note, this operation can be slow.
* <tt>driver.parents()</tt>: Returns a list of every Entity that contains this Entity.  Pass <tt>search_parents=True</tt> to follow the parent relationship up as far as it goes, much like <tt>search_children</tt>.

By default, every Driver provides an <tt>insert()</tt> that allows it to contain any kind of Driver.  Additionally, any given Entity can only be contained in one other Entity, so it is not possible to add a server to multiple racks.  A Driver class can override <tt>insert()</tt> to restrict the types of Entities that can be inserted into it, or relax the constraint that an Entity can have only one parent.  The Pool driver overrides <tt>insert()</tt> to allow an Entity to be a member of multiple Pools.

# Attributes

Attributes are the method of storing information about an Entity.  A Driver provides a high level interface to a piece of equipment (or a logical unit like a virtual server), and it implements this behind the scenes by reading and writing Attributes.

Attributes have four components:

* **key**: Any text string.  This is often used to identify the Driver that cares about this Attribute.
* **subkey**: Any text string.  This is often used to differentiate between the types of Attributes a Driver may store.
* **value**: A piece of data.  This can be a Python <tt>string</tt>, an <tt>int</tt>, a <tt>datetime</tt>, or another Entity (or Driver-wrapped Entity).  In the case of an Entity, the Attribute constitutes a _relationship_.  This is how connections between Entities are made.  The "contains" relationship uses a _relationship_ Attribute with a key of <tt>\_contains</tt>.
* **number**: Distinct from an integer **value**, this field enables the creation of an ordered list of Attributes sharing the same **key** and **subkey**.  For example, Racks use this to indicate a device's rack position.

