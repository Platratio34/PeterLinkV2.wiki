# Overview

Multiple networks can be connected through a router into a 2 level system.
Only one router may connect upwards from any given network, and there can be no more than 999 routers connected on a network.
From inside a router, to access a device on a connected network you send a message to the destination network number times 1000, plus the target device address.

# Protocol

As a message moves up a layer, 1000 times the router address is added to the origin.


As a message moves down a layer, the router address times 1000 is subtracted from the message address.

# Routers

To set the external address of a router from inside the network, send a `SET` message to address `1000`, with `V0` being the new address.
To get the external address of a router, send a `GET` message to address `1000`, then in the reply `V0` is the external address.
If an address is provided that is outside the allowed range, then the router will not change address.