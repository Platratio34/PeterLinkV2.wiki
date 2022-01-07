# Basic Addresses

All PL2 units must have a integer address in the range 1-999.
Addresses 1001-1999 are remote network addresses.
No two units on a network may share the same address.
Addresses may be set in the design or assigned later.

To access internal functions of the PL2 client, on the local bus use an address of `-1`.
Such functions include getting and setting the address of the PL2 client.

# Networked addresses

To access a device on a connected network, you send a message to the destination router plus 1000, with the destination device in the decimals.
The address from inside an inner network or on the outer network is comprised of the destination router address plus 1000, and the destination device address, separated by the decimal point.

ei: if the target router's address is `24`, and the target device's address is `103`, then the destination address in the message would be `1024.103`.