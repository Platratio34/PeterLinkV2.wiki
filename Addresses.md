# Basic Addresses

All PL2 units must have a integer address in the range 101-999.
Addresses 1-99 are remote network addresses, and 100 address from the inside.
No two units on a network may share the same address.
Addresses may be set in the design or assigned later.

To access internal functions of the PL2 client, on the local bus use an address of `-1`.
Such functions include getting and setting the address of the PL2 client

# Networked addresses

To access a device on another network, it must be in the range 101-199.
The address from inside an inner network or on the outer network is comprised of the destination router address, and the destination device address minus 100, separated by the decimal point.

ei: if the target router's address is `24`, and the target device's address is `103`, then the destination address in the message would be `21.03`.