# APU-Example #1 - Simple L2 Switch

This example describes the default P4 program running on P4Edge with T4P4S. It implements two core functionalities of a simple L2 switch: 1) MAC learning (control plane support is needed) and 2) forwarding of Ethernet frames.

To this end, it consists of two tables: `smac` and `dmac`. Table `smac` stores the source MAC addresses learned by the switch and sends digest messages to the control plane for each unseen source MAC. Table `dmac` is used for forwarding Ethernet frames toward the proper direction (egress port) or applies broadcasting (Note: broadcasting in T4P4S is implemented by setting the egress port to 100). As an extension, packet dropping is also allowed in both tables, so that MAC-based filtering would also be possible.

P4 source code: [P4Edge examples](https://github.com/P4EDGE/examples/tree/main/basic_mirror).

## Testing with APU

The following figure depicts the setup used in this example:

![Default settings of P4Edge](https://user-images.githubusercontent.com/10487828/187144809-3968cfe7-2ed1-4d79-b7af-8a41c8041a83.jpg)
![APU ports](./img/APU-Ports.png)


### Step 1 - Connecting to P4Edge

Connect the the APU to your local network by plugging an ethernet cable to port 1. Make sure that your computer is connected to the same network, then lookup the IP address assigned to the APU.
This address can be used in the browser to access the P4Edge UI.

By default APU uses port 3 and port 4. Connect a device to each of these ports, and assign ip addresses to both of these devices.
```
Device1:
  ifconfig 10.10.10.1/24
Device2:
  ifconfig 10.10.10.2/24
```

### Step 2 - Test with pinging

Then run the following command on Device1
```bash
ping 10.10.10.2
```

ICMP Echo requests go through the T4P4S switch and terminate at Device2, while Echo replies follow the opposite way back to Device1.

### Step 3 - Test with blocking ICMP replies

The L2 switch program broadcasts all the incoming packets.

In our simple setup, it only relays packets between the two ports of T4P4S switch.
In this scenario, we simply add a table entry to table `smac` to drop packets coming from Device2 and see what happens with ICMP Echo replies.

We first check the MAC address of Device2. To this end, run the following command in the SSH terminal:

```bash
ifconfig | grep ether
```

Right after "ether" you should find the MAC address of the device.

Then, we launch P4Runtime shell that can be used to fill tables. In the SSH terminal:

```bash
t4p4s-p4rtshell l2switch
```

In the P4Runtime shell you can use various commands to read, write and modify objects in the P4 pipeline. For more details, see [the Github site of P4Runtime shell](https://github.com/p4lang/p4runtime-shell). In our case the following commands can be used to create a table entry, set the key and the action and add it to the table:

```python
te = table_entry["ingress.smac"](action="ingress.drop")
te.match["hdr.ethernet.srcAddr"] = "<mac address>"
te.insert
```

As you can see this setup will drop all packets where the Ethernet source MAC is <mac address>. Replacing this with the MAC of Device2, the ICMP Echo replies will be dropped. The P4Runtime shell can be left by the 'exit' command.

## Functionalities to be added during the hackathon or later

- VLAN support
- MAC learning control plane (P4Runtime shell cannot handle digests)

