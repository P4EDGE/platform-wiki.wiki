# Installing P4EDGE on APU

## Supported device

P4EDGE was tested with [APU4](https://pcengines.ch/apu4d4.htm).﻿

## Installation﻿
﻿
1. Download the most recent P4EDGE image for APU from the our website. 
[Releases are available here](http://p4edge.net). Be sure you download an image for APU, images for Raspberry PIs are not compatible with AMD-based hardware!
Alternatively you can bulid the latest ISO by cloning [APU-image](https://github.com/P4EDGE/image-apu) and running ```build.sh```

2. Install and run the Rufus bootable USB creator [available here](https://rufus.ie/en/) 

3. Select you USB device, and the downloaded P4Edge image, then press start.
<img src="./img/rufus.png" alt="Create bootable USB" width="400"/>

4. When the process finished plug in the USB drive to the APU and before turning it on make sure that you plugged it into your network via port1 ethernet.

5.  The installation process is fully automatic, no user input is needed. The process ends when the device turns itself on. At that point remove the USB.

- Note: Serial communication is available during setup. Any customization can be done by connecting your computer to the APU via a serial cable using the following configuration
    - data bits: 8
    - Stop bits:1
    - Parity: None
    - Flow control: None
    - Speed: 115200bps
