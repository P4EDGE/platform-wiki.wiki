
# P4Edge examples on APU

In this Wiki page, we briefly introduce five different example P4 programs and show how to execute and test them on your APU-bassed P4Edge node. The P4 codes and the helper scripts are available in  [the examples folder of P4Edge's T4P4S GitHub repository](https://github.com/P4EDGE/t4p4s/tree/master/examples).

## Commands after startup (to be automated...)
```
sudo apt install lsof
pip install more-itertools
sudo modprobe uio_pci_generic
sudo dpdk-devbind.py -b uio_pci_generic 0000:03:00.0
sudo dpdk-devbind.py -b uio_pci_generic 0000:04:00.0
```

## APU port configuration
By default P4Edge uses port 3 (0000:03:00.0) and port 4 (0000:04:00.0)
This configuration allows us to connect the APU to the network on either port 1 or port 2. If one uses a USB to Ethernet adapter all the other ports can be used. To enable these ports first run the following commands

	dpdk-devbind.py -b uio_pci_generic 0000:01:00.0
	dpdk-devbind.py -b uio_pci_generic 0000:02:00.0

Then edit: /root/t4p4s/examples/p4edge/apu-examples.cfg and change:
 - apueal_2 to apueal_4
 - apuports_2 to apuports_4

## [](https://github.com/P4EDGE/platform-wiki/wiki/Examples-for-Raspberry-PI-target#list-of-examples)List of examples

-   [Simple L2 Switch](https://github.com/P4EDGE/platform-wiki/wiki/Example-%231---APU-Simple-L2-switch-(default-program))
-   [ARP and ICMP responder](https://github.com/P4EDGE/platform-wiki/wiki/Example-%232---APU-ARP-and-ICMP-responder)
-   [Calculator](https://github.com/P4EDGE/platform-wiki/wiki/Example-%233---APU-Calculator)
-   [Traffic filter](https://github.com/P4EDGE/platform-wiki/wiki/Example-%234---APU-Traffic-filter)
- [Sensor control](https://github.com/P4EDGE/platform-wiki/wiki/Example-%236---Apu-sensor-control)
