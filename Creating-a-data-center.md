Clusto comes ready to use with Basic drivers for a variety of entities and devices most systems engineers are familiar with. These Basic drivers can be used directly if only basic functionality is desired, but are intended to be subclassed and overridden with different variables and method. It is considered a best practice to create subclasses in case you need to customize a driver later on. This is an example of a custom datacenter driver representing a colocation facility. (src/clusto/drivers/locations/datacenters/equinixdatacenter.py):

```pycon
>>> from clusto.drivers import BasicDatacenter

class EquinixDatacenter(BasicDatacenter):
       '''
       Equinix datacenter driver
       '''

       _driver_name = 'equinixdatacenter'
```

Add the following to src/clusto/drivers/locations/datacenters/\_\_init\_\_.py:

```pycon
from equinixdatacenter import *
```

This subclass is an example of a simple wrapper that does not provide additional functionality beyond distinguishing this type of datacenter from another one.

At clusto’s core, it’s a tool for gluing together other services, protocols, and logic in a data-centric way. An example of such usage would be a method that opens a ticket with the colo provider for a remote hands action. Add the following to equinixdatacenter.py:

```pycon
from smtplib import SMTP
def remote_hands(self, message, priority='low', mail_server='mail.example.com', mail_from='clusto@example.com', mail_to='remotehands@datacenter.net'):
        msg = 'From: %s\r\nTo: %s\r\nSubject: Remote hands request: %s priority\r\n\r\n%s' % (mail_from, mail_to, priority, request)
        server = SMTP(mail_server)
        server.sendmail(mail_from, mail_to, request)
        server.quit()
```

Using clusto-shell we can instantiate our new datacenter and test the remote_hands method:
```pycon
>>> from clusto.drivers import EquinixDatacenter

>>> datacenter = EquinixDatacenter('eqix-sv3')
>>> datacenter.remote_hands('Turn on power for new racks in my cage', priority='high')
```

# Adding racks to the datacenter
Rack factories are fairly specific to each organization’s environment... Common rack layouts are uncommon. For these types of highly-customized features, you’ll need to modify the files in /var/lib/clusto to suit your needs. Clusto ships with some examples of the files used by Digg.

Take a look at /var/lib/clusto/rackfactory.py to get an idea of how to programatically define rack layouts.

Continuing our example from above, let’s assume the remote hands at the datacenter plugged in your new rack and closed the ticket. Now you want to be able to manipulate the rack in clusto and start adding servers to it. Let’s go back to clusto-shell:

```pycon
from clusto.drivers import APCRack

>>> rack = APCRack('sv3-001')
>>> rack.set_attr(key='racklayout', value='201001')
>>> datacenter = get_by_name('eqix-sv3')
>>> datacenter.insert(rack)
```

That’s all you need to do to create a new rack instance and insert it into a datacenter. The set_attr for rack layout will be explained in the following section.


