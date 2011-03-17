There are a number of interactive clusto commands you can use for inspecting and manipulating the database. A lot of them are broken because we haven’t used them in a while. Feel free to fix them when you’re done reading this doc.

# Clusto Info
Gives a quick overview of the important attributes of an object identified by name, IP, or MAC address:
```
$ clusto info s0233
Name:                s0233
Type:                server
IP:                  10.2.129.191
Parents:             sjc1-017, production, rofl-gamma, wtf-gamma, zomg-gamma-nokill

Serial:              P1238090236
Memory:              16 GB
Disk:                1500 GB (3)
CPU Cores:           8

nic-eth(1)           mac = 00:a0:d1:e8:57:70
nic-eth(2)           mac = 00:a0:d1:e8:57:71
```
