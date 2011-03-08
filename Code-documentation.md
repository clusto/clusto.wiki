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

# <tt>clusto</tt>: Main API entry point

The Clusto module contains functions to handle the connection to the backend database (<tt>clusto.connect</tt>, <tt>clusto.begin_transaction</tt>, <tt>clusto.commit</tt>) and functions to find Entities in a variety of ways (<tt>clusto.get_*</tt>).  The latter functions all use the Clusto database ORM to find one or more Entities, and then wrap them in a Driver instance.  Here's an overview of the <tt>clusto.get_*</tt> functions:

## <tt>clusto.get_by_name</tt>

Every Entity in Clusto has a name, and no two Entities may have the same name, even if they have different Drivers.  This function finds an entity with the exact name specified and returns the Entity wrapped in an instance of its Driver class if found.  If the entity is not found, a LookupError is raised.

## <tt>clusto.get_entities</tt>

This function provides a way to get a list of entities, filtered in a variety of ways.  You can specify one or more of the following filters as arguments to <tt>get_entities</tt>:

* <tt>names</tt>: A list of exact name sof entities to match.
* <tt>clusto_types</tt>: 

## <tt>clusto.get_by_mac</tt>, <tt>clusto.get_by_serial</tt>

These functions attempt to find 