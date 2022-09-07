# APU measurements

## System overview
- Kernel version: Linux p4edge 5.10.0-17-amd64 #1 SMP Debian 5.10.136-1 (2022-08-13) x86_64 GNU/Linux
- CPU: AMD GX-412TC SOC
- RAM: 4GB
- Interfaces: Intel Corporation I211 Gigabit Network Connection (rev 03)

![Default settings of P4Edge](./img/l2switch_setup-APU.jpg)
![APU ports](./img/APU-Ports.png)

## Test commands
Connect the APU to your local network by plugging an ethernet cable into port 1. Make sure your computer is connected to the same network, then look up the IP address assigned to the APU. This address can be used in the browser to access the P4Edge UI.

The easiest way to test this program is to connect APU port 2 to port3 via a cable. And set an address to port 2. Assign an IP address to port 2, and set up a static arp entry for an IP in the same subnet.

### Ping
```
ifconfig enp2s0 10.10.10.1/24
apr -s 10.10.10.100 aa:aa:aa:bb:cc:dd

ping 10.10.10.100
```

### Ipref
```
ifconfig enp2s0 10.10.10.1/24
apr -s 10.10.10.100 aa:aa:aa:bb:cc:dd

iperf -s 10.10.10.1
```

New terminal
```
iperf -c 10.10.10.20 -P 20 -t 10
```

## Results

|                   | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        | Ping        |    Iperf    |    Iperf    |    Iperf    |
|-------------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|-------------|:-----------:|:-----------:|:-----------:|
|                   |     ebpf    |     ebpf    |     ebpf    |     ebpf    |    t4p4s    |    t4p4s    |    t4p4s    |    t4p4s    | bmv2        | bmv2        | bmv2        | bmv2        |             |             |             |
|                   | min         | avg         | max         | mdev        | min         | avg         | max         | mdev        | min         | avg         | max         | mdev        | ebpf        | t4p4s       | bmv2        |
| Reflector         | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Mirror            | 0,345       | 0,481       | 0,651       | 0,059       | 0,268       | 0,398       | 0,539       | 0,076       | N/A | N/A | N/A | N/A | 906Mbps     | 816Mbps     | N/A |
| Calculator        | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Traffic filter    | 0,381       | 0,497       | 0,591       | 0,055       | 0,223       | 0,404       | 0,675       | 0,107       | N/A | N/A | N/A | N/A | 905Mbps     | 576Mbps     | N/A |
| L2fwd             | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |
| Stateful firewall | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |

# RPi measurements