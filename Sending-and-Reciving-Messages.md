# With a PL2 Client

Set composite number channel 1 of the local input to the target address, number channel 2 to the command, and number channels 3-12 to V0-V9.
Then set boolean channel 1 to true for at least 1 tick.
If there is a response it should show up on the local output bus within 20 ticks.
[This](https://github.com/Platratio34/PeterLinkV2/wiki/Composit-signals#from-pl2-client) table shows the local bus setup.

# Transmitting on the Radio

Set the composite input to the radio based on [this](https://github.com/Platratio34/PeterLinkV2/wiki/Composit-signals#over-radio) table.
Then set composite boolean channel 1 to true for at least 2 ticks and set the antenna transmit to true.

# Listing to the Radio

To listen for a rely to a message, if composite boolean channel 1 is true, check if composite number channel 1 matches the address you are listening for.
In order to prevent issues, it is recommended to round the address you are checking, because it can get slightly off if it has passed through a router.