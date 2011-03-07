The best way to explain what Clusto can do is to give some examples.  Examples starting with "$" are command-line examples showing the invocation of a script bundled with Clusto.  Examples starting with ">>>" are Python examples run inside clusto-shell, a script bundled with Clusto.

# Find a host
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