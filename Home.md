Clusto is an infrastructure organization tool.

You've got infrastructure.  Lots of it.  You've got racks, servers, switches, smart PDUs, web clusters, virtual machines, and databases, all housed in multiple colocation facilities.  You need a way to keep track of your inventory, where it is, and how it's connected, and you want to manage it with simple tools.

Clusto can help.  With Clusto, you can represent your infrastructure using a number of pre-defined types (racks, servers, switches, etc) or you can define your own types in a simple Python framework.  You can interact with your infrastructure using the included command-line tools or a browser-friendly web interface.  You can write your own tools using the clusto Python library or an HTTP/REST API.

Clusto comes with Drivers to support the following types of hardware:

* Datacenter
* Rack
* Server
* Switch
* PDU
* Virtual machines (KVM, Xen, and EC2)
* and [more...](https://github.com/clusto/clusto/tree/master/src/clusto/drivers)

Clusto is bundled with tools to help you manage your infrastructure:

* List hardware
* Get information about hardware
* Automatically discover newly added hosts
* Puppet integration
* Power-cycle via smart PDU
* Serve DHCP based on information stored in clusto
* and [more...](https://github.com/clusto/clusto/tree/master/src/scripts)


# Documentation:
### Getting Started
* [[Installation]]
* [[Using Clusto]]
* [[Examples]]
* [[Creating simple scripts]]

### Advanced Concepts 
* [[Code Documentation]]
* [[Creating a Data Center]]
* [[Command Line Tools]]
* [[DHCP Server]]
* [[SNMP Trap Listener]]
* [[Pools]]
* [[Versioning and Transactions]]
* [[Setting up a Dev Environment]]
* [[Virtual Machines]]
* [[RackFactory]]
* [[SimpleEntityNameManager]]

### Older Documentation
* [Installing Clusto](http://clusto.github.com/sphinx/getting_started.html) 
