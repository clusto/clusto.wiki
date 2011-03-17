Clusto supports managing virtual machines and their host environments through subclasses of VMManager. At the time of writing the only working implementation is XenVMManager.

Assuming you already have some server objects and you’ve installed Xen with libvirtd on those servers, with an LVM volume group named “vg0”, the clusto side of things goes a bit like this:

```pycon
from clusto.drivers import XenVMManager, XenVirtualServer

hosts = [
       clusto.get_by_name('xenhost1')
       clusto.get_by_name('xenhost2')
       clusto.get_by_name('xenhost3')
]

# Every hypervisor MUST have the following four attributes set
for x in hosts:
       x.set_attr(key='xen', subkey='volume-group', value='vg0')   # LVM VG name
       x.set_attr(key='system', subkey='memory', value=16384)      # RAM in MB
       x.set_attr(key='system', subkey='disk', value=2000)         # Disk in GB
       x.set_attr(key='system', subkey='cpucount', value=8)        # Logical CPUs

manager = XenVMManager('xenmanager')
[manager.insert(x) for x in hosts]
```