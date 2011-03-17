One of the services that ships with clusto called clusto-snmptrapd, will listen for SNMP traps from Cisco switches implementing the CISCO-MAC-NOTIFICATION-MIB which can be enabled with the following configuration on supported IOS releases:

    snmp-server enable traps mac-notification change
     snmp-server host <ip> version 2c <community>  mac-notification
     mac address-table notification change
     !
     interface <int>
        snmp trap mac-notification change added