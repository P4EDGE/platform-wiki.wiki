# Installing P4EDGE on Raspberry PI

## Supported Raspberry PIs

P4EDGE was tested with Raspberry PI 4 Model B. However, it may work with other ARM-based SBCs.
The recommended minimal set of equipments is the following:

1. Raspberry Pi 4 Model B - 4GB see [Raspberry Pi website](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/)

2. Raspberry Pi 4  USB-C Power Supply [see Raspberry Pi website](https://www.raspberrypi.org/products/type-c-power-supply/)

3. Micro SD Card 32GB or larger

## Preparing the SD Card

### Using Raspberry Pi Imager
1. Download the most recent P4EDGE image for Raspberry PI from the our website. 

[Releases are available here](http://p4edge.net). Be sure you download an image for Raspberry PI, images for APUs are not compatible with ARM-based hardware!

You will need to extract the image, and about 5GB of free disk space:

   a. First unzip the image:
```
      unzip p4edge-image-<version>.zip
```
   b. Untar the unzipped, still compressed image (this stage may not be required in some releases):
```
      tar xf p4edge-image-<version>.tar.xz
```
2. Install and run the Raspberry Pi Imager [available here](https://www.raspberrypi.org/software/) or [here](https://github.com/raspberrypi/rpi-imager/releases).
4. If you are using a new microSD card:

    a. Under Operating System select Erase 

    b. Under Storage select microSD

    c. Select Write

![Erase SD card](img/erasesdcard.png)

5. Under Operating System, select _Use custom_, and point to the P4EDGE image file

![Select Use Custom Image](img/usecustom.png)


6. Under Storage select microSD and click on Write. Then wait for the process to complete.

![Ready for writing](img/p4edgeimg.png)

7. Plug the SD card into the Raspberry Pi


