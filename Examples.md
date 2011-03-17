The best way to explain what Clusto can do is to give some examples.  Examples starting with `$` are command-line examples showing the invocation of a script bundled with Clusto.  Examples starting with `>>>` are Python examples run inside clusto-shell, a script bundled with Clusto.  For the latter, you'll need to import the clusto drivers:

```console
$ clusto-shell 
>>> from clusto.drivers import *
```

# Find an item by name and list its contents
```console
$ clusto-info datacenter0
Name:                dc0
Type:                datacenter
Contents:            rack0001, rack0002, rack0003
```

```pycon
>>> datacenter = clusto.get_by_name("dc0")

>>> datacenter
EquinixDatacenter(name=dc0, type=datacenter, driver=equinixdatacenter)

>>> datacenter.contents()
[APCRack(name=rack0001, type=rack, driver=apcrack),
 APCRack(name=rack0002, type=rack, driver=apcrack),
 APCRack(name=rack0003, type=rack, driver=apcrack)]
```

# List all hosts in a datacenter
Using <tt>datacenter</tt> from the previous example:

```
>>> servers = []
>>>    for rack in datacenter.contents(clusto_types=["rack"]):
>>>        for server in rack.contents(clusto_types=["server"]):
>>>            servers.append(server)
```

Or, using list comprehensions:

```
>>> servers = [server for rack in datacenter.contents(clusto_types=["rack"]) for server in rack.contents(clusto_types=["server"])]
```

# Find a host by IP

```pycon
>>> IPManager.get_devices("10.0.0.100")
[PenguinServer(name=server4000, type=server, driver=penguinserver)]
```

# Find all IPs bound to a given server
```pycon
>>> iplist = clusto.get_by_name('s0000').get_ips()
>>> repr(iplist)
    ['10.2.128.107']
```
# Find a host by MAC address

``` console
$ clusto-info "00:11:22:33:44:55"
Name:                server4000
Type:                server
IP:                  10.0.0.100
Parents:             rack0023


nic-eth(1)           mac = 00:11:22:33:44:55
```

```pycon
>>> clusto.get_by_mac("00:11:22:33:44:55")
[PenguinServer(name=server4000, type=server, driver=penguinserver)]
```

# Add a server to a pool
```pycon
>>> pool = clusto.get_by_name('development')
>>> pool.insert(server)
```

# Remove a server from a pool
```pycon
>>> pool.remove(server)
```

# Get a list of servers in a pool
```pycon
>>> servers = clusto.get_by_name('production').contents(clusto_types=['server'])
>>> repr(servers)
    [BasicServer(name=s0014, type=server, driver=basicserver),
    BasicServer(name=s0015, type=server, driver=basicserver),
    BasicServer(name=s0016, type=server, driver=basicserver),
    BasicServer(name=s0017, type=server, driver=basicserver),
    BasicServer(name=s0018, type=server, driver=basicserver),
    BasicServer(name=s0019, type=server, driver=basicserver),
    ...
```

# Find all hosts in the "web" pool in colo 3 and print rack and position

``` pycon
>>> web_pool = clusto.get_by_name("web")
>>> for server in web_pool.contents(): \
>>>        rack = server.parents(clusto_types=["rack"]) \
>>>        datacenter = rack.parents(clusto_types=["datacenter"]) \
>>>        if datacenter.name == "colo3": \
>>>            print "Name: " + server.name \
>>>            print "Rack: " + rack.name \
>>>            print "Pos: " + str(rack.get_rack_and_u(server)['RU'])
```

# Server Creation workflow
```pycon
>>> names = clusto.get_by_name('servernames')
>>> server = names.allocate(PenguinServer)

# Put this server in a specific RU
>>> rack = clusto.get_by_name('sjc1-000')
>>> rack.insert(server, 1)

# Connect eth0 to a switch port and bind a MAC address and IP
>>> switch = clusto.get_by_name('sjc1-000-sw1')
>>> server.connect_ports('nic-eth', 0, switch, 1)
>>> server.set_port_attr('nic-eth', 0, 'mac', '00:11:22:33:44:55')
>>> server.bind_ip_to_port('1.2.3.4', 'nic-eth', 0)

# Connect power to an outlet
>>> power = clusto.get_by_name('sjc1-000-pwr1')
>>> server.connect_ports('pwr-nema-5', 0, power, 'aa1')
```

# Set an attribute on an object
```pycon
>>> pool = clusto.get_by_name('n00b_read')
>>> pool.set_attr(key='mysql', subkey='port', value=3309)
```