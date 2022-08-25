# Example #4 - Traffic filter

This example shows how P4Edge can be used as a simple stateless firewall or a traffic filter.

The source code of the example is available under [P4Edge examples](/https://github.com/P4EDGE/t4p4s/tree/master/example/sfirewall.p4).

## How it works

This example works as a stateless traffic filter with support for IPv4 TCP and UDP packets. Rules can be applied for many header fields, and these rules can block packets passing through the P4Edge. When the switch receives a packet it checks if any blocking rule is valid for the packet. If so, it gets dropped. Currently, the following fields are supported:

- srcMAC
- dstMAC
- ethProtocol
- srcIP
- dstIP
- ipProtocol
- tcpSrcPort
- tcpDstPort
- udpSrcPort
- udpDstPort

We use blocklisting, which involves defining which entities should be blocked. So by default, we allow everything to pass through the switch. (See Functionalities to be added during the hackathon or later chapter for improvement ideas)

## Testing

The following figure depicts the default setup of a P4Edge node:

![Default settings of P4Edge](./img/l2switch_setupAPU.png)
![APU ports](./img/APU-Ports.png)

For more detailed information check the [Simple L2 Switch example](./Example-%231-APU-Simple-L2-switch-(default-program))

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

### Step 2 - Run the example

```bash
echo 'firewall' > /root/t4p4s-switch
sudo systemctl restart t4p4s.service
```

### Step 3 - Testing without configuring

If no rules are added, everything will pass through the switch.
You can check it by running the following commands.

#### Iperf

Start an iperf server on Device1:

```bash
iperf -s 10.10.10.1
```

And try to connect to it from Device2.

```bash
iperf -c 10.10.10.1 -t 30 -i 1
```

You can also test UDP traffic with iperf, or use netcat for both cases.

### Step 4 - Filling the blocklist

The next step is to launch P4Runtime shell, that is used to insert blocklist rules. In the SSH terminal run:

```bash
t4p4s-p4rtshell firewall
```

Insert a rule to block all TCP traffic

```python
te = table_entry["MyIngress.ip_proto_filter"](action="MyIngress.drop")
te.match["hdr.ipv4.protocol"] = "6"
te.insert
```

### Step 5 - Testing the configuration

Start iperf server on Device1:

```bash
iperf -s 10.10.10.1
```

And connect to it from Device2.

```bash
iperf -c 10.10.10.1 -t 30 -i 1
```

Because TCP flows are blocked, it will not connect.

Let's check that UDP still works.

Device1:
```bash
iperf -s 10.10.10.1 -u -p 5003
```

And connect to it from Device2:.

```bash
iperf -c 10.10.10.1 -t 30 -i 1 -u -p 5003
```

### Step 6 - Add new filters and test them

Any of the previously discussed header fields can be used in the rules. Try to block the UDP 12345 port. (hint: use the udp_dstPort_filter table). Help for the table entry creation:

```python
te = table_entry["MyIngress.table_name"](action="MyIngress.function_name")
te.match["name_of_the_field_to_match"] = "value_as_string"
te.match["if_there_are_more_keys_to_match"] = "value_as_string"
te.action["action_function_parameter_name"] = "value_as_string"
te.insert
```

## Functionalities to be added during the hackathon or later

- Try to modify the P4 code to change the blocklist behavior to allowlist. Instead of allowing everything by default, block all traffic and allow only flows that match the inserted rules.
- Add support for IPv6

