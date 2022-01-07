# Overview

Multiple networks can be connected through a router into a 2 level system.
Only one router may connect upwards from any given network, and there can be no more than 999 routers connected on a network.
From inside a router, to access a device on a connected network you send a message to the destination network number plus 1000, with the target device in the first three digits of the decimal portion of the address.

# Protocol

As a message moves up a layer, the origin is then divided by 1000, then the router address is added.
(o<sub>p</sub>/1000)+a<sub>r</sub>.
In addition, 1000 is subtracted from the address.


As a message moves down a layer, the router address is subtracted from the message address, witch is then multiplied by 1000.
((a<sub>p</sub>-a<sub>r</sub>)*1000)
In addition, 1000 is added to the origin

# Routers

To set the external address of a router from inside the network, send a `SET` message to address `1000`, with `V0` being the new address.
To get the external address of a router, send a `GET` message to address `1000`, then in the reply `V0` is the external address.
If an address is provided that is outside the allowed range, then the router will not change address.