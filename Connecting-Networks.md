# Overview

Multiple networks can be connected through a router into a 2 level system.
Only one router may connect upwards from any given network, and there can be no more than 99 routers connected on a network.
From inside a router, to access a device on a connected network you send a message to the destination network number, between 1 and 99, with the target device in the first two digits of the decimal portion of the address.
Only the addresses 101-199 are accessible in a connected network, as sub-addresses 1-99.

# Protocol

As a message moves up a layer, 100 is subtracted from the origin witch is then divided by 100, then the router address is added.
(o<sub>p</sub>-100/100)+a<sub>r</sub>

As a message moves down a layer, the router address is subtracted from the message address, witch is then multiplied by 100 and 100 is added.
((a<sub>p</sub>-a<sub>r</sub>)*100)+100

# Routers

To set the external address of a router from inside the network, send a `SET` message to address `100`, with `V0` being the new address.
To get the external address of a router, send a `GET` message to address `100`, then in the reply `V0` is the external address.
Routers can only have an external address between 1 and 99, and two routers can not share an address.
If an address is provided that is outside the allowed range, then the router will not change address.