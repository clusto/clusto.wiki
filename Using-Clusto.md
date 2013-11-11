# Data Organization

In the Clusto database, there are two main concepts: **Entities** and **Drivers**.  An Entity is any distinct piece of your infrastructure, such as a server, rack, switch, or even the datacenter.  Entities can also represent abstract concepts like groups of servers, loadbalancing configurations, or anything you care to model.  An Entity is simply a bare object that holds attributes.  Each attribute is a piece of information about the Entity or a relationship to another entity.  For example, an attribute can store the MAC address of a server's ethernet card, and another attribute can represent a connection between that ethernet card and a switch port.

Entities are wrapped in Drivers to provide high-level functionality.  Whenever you request an Entity from Clusto, it will retrieve the entity, check its "driver" attribute, and instantiate an instance of the driver's Python class to wrap the Entity and mediate access to it.  In this way, you can provide a powerful layer of object orientation on top of each type of Entity.  Under the hood, Drivers carry out their higher level operations by manipulating their Entity's attributes.

Drivers for a number of types of hardware are shipped with Clusto.  These drivers represent the specific brands of equipment used by Digg, and are subclassed from a set of base drivers that provide basic functionality.  For example, Digg's <tt>APCRack</tt> is subclassed from <tt>basicrack</tt>.  If <tt>APCRack</tt> suits your needs, you can use it as is.  Otherwise, you can subclass <tt>basicrack</tt> to implement your own rack model.

# Creating a Server

Creating a new Entity is easy: just create an instance of the Driver class (in the ``clusto-shell``):

```pycon
>>> from clusto.drivers import *
>>> BasicServer("server1")
BasicServer(name=server1, type=server, driver=basicserver)
```

Great!  You've created a server named "server1", using the provided BasicServer Driver.  This server has been automatically added to Clusto's database.  But the code above didn't keep track of the BasicServer instance, so let's fetch it:

```pycon
>>> server = clusto.get_by_name("server1")
>>> server
BasicServer(name=server1, type=server, driver=basicserver)
```

Clusto saw that the Entity's driver was BasicServer, and it automatically instantiated an instance of BasicServer to hold the Entity.

Let's build a small infrastructure by creating a network switch, a rack, and a datacenter:

```pycon
>>> switch = BasicNetworkSwitch("switch1")
>>> rack = BasicRack("rack1")
>>> datacenter = BasicDatacenter("datacenter1")
```

Clusto understands that one Entity can contain another.  Let's add the rack to the datacenter:

```pycon
>>> datacenter.insert(rack)
```

Now, let's tell clusto that the server and the switch are in the rack.  We'll need to specify a rack position (U position) for each.  We'll put the switch at position 1 and the server at position 2:

```pycon
>>> rack.insert(switch, 1)
>>> rack.insert(server, 2)
```
# Set Up the Network
First, let's connect our server's first NIC to the switch on port 10:

```pycon
>>> server.connect_ports("nic-eth", 1, switch, 10)
```
Drivers provided with Clusto perform a number of functions not directly related to a piece of hardware.  For example, the IPManager Driver provides management and IP allocation for an entire subnet of IP addresses.  Let's create a network to manage the 10.0.0.0/8 network, so that we can allocate an IP to our server.

```pycon
>>> ipmanager = IPManager("subnet-10", baseip="10.0.0.0", netmask="255.0.0.0")
```

Next, we'll allocate the next available IP address to the server and attach it to the server's first NIC as the IP for <tt>eth0</tt>:

```pycon
>>> ipmanager.allocate(server)
Attribute(key='ip',value=-1979711486,subkey=None,number=3,datatype='int',version=20955,deleted_at_version=None)
>>> ips = server.get_ips()
>>> server.bind_ip_to_osport(ips[0], "eth0", porttype="nic-eth", portnum=1)
```