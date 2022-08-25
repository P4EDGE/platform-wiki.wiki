# APU-Example #0 - Basic mirror

This example describes the reflector P4 program running on P4Edge APU with T4P4S. It implements a simple packet reflector. For every packet the switch receives it swaps the MAC and IP addresses, and sends the packet back to its origin.
The source code of the example is available under [P4Edge examples](https://github.com/P4EDGE/examples/tree/main/basic_mirror).

## Testing with APU

The following figure depicts the setup used in this example:

![Default settings of P4Edge](./img/l2switch_setup-APU.png)
![APU ports](./img/APU-Ports.png)


### Step 1 - Connecting to P4Edge

Connect the APU to your local network by plugging an ethernet cable into port 1. Make sure your computer is connected to the same network, then look up the IP address assigned to the APU.
This address can be used in the browser to access the P4Edge UI.

The easiest way to test this program is to connect APU port 2 to port3 via a cable. And set an address to port 2. Assign an IP address to port 2, and set up a static arp entry for an IP in the same subnet.
```
  ifconfig enp2s0 10.10.10.1/24
  apr -s 10.10.10.100 aa:aa:aa:bb:cc:dd
```

### Step 2 - Test with pinging

Then run the following command on the APU, and see the replies come back.
```bash
ping 10.10.10.100
```
