# Basic Addresses

All PL2 units must have a integer address in the range 1-999.
Addresses 1001-999999 are remote network addresses.
No two units on a network may share the same address.
Addresses may be set in the design or assigned later.

To access internal functions of the PL2 client, on the local bus use an address of `-1`.
Such functions include getting and setting the address of the PL2 client.

# Networked addresses

To access a device on a connected network, you send a message to the 1000 times the destination router, plus the destination device's address.

ei: if the target router's address is `24`, and the target device's address is `103`, then the destination address in the message would be `24103`.