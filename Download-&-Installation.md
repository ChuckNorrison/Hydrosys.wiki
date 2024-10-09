# Hydrosys4 Installation

Below there are two methods to install the SW on your raspberry, you can choose one or the other. Option1 is the simplest, you need to download the pre-compiled image and write it on the SD card. Option2 requires to enter the raspberry terminal interface, with this installation method you can set some of the installation parameters directly before installation.

## Option1: Fast installation (Recommended):

Download the SD image from this link:

[Hydrosys4 SD ](https://github.com/Hydrosys4/Master/releases/download/v3.40e/Hydrosys4-340e-buster.2022-03-12.zip)[image](https://github.com/Hydrosys4/Master/releases/download/v3.40f/Hydrosys4-340f-buster.2022-04-06.zip)

Unzip the file, you will get an *.img file.

Then write the SD image on the SD card (SD cards should be equal or larger than 8 GB),

Writing the image on the SD card is a quite simple operation, you can use [BalenaEtcher](https://www.balena.io/etcher/) which is a quite popular software. Just select the *.img file from the menu of BalenaEtcher, then select the SD card where to write the image and click Flash!.

Once finished, the SD card is ready to be plugged in the raspberry PI (PI0w,PI3,PI4). To power on the raspberry connect the USB cable.

Great, now to setup the system you just need to enter its web interface, go to the instructions on the next chapter: [Connect to the system interface.](https://hydrosysblog.wordpress.com/2020/08/17/connect-to-the-system-interface/)

## Option2: Step by step Installation (for expert users):

NOTE: The last release of RaspiOS (Bulleye) implemented several changes which broke some of the functionality of the SW (Camera, Wifi). For the moment use the previous RaspiOS (Buster) version until things get sorted out.

1. Prepare an SD card with the latest Raspbian lite OS. (NOTE: the lite version)

2. Switch on the system, login with default Raspbian username: pi , password: raspberry

2a. It is suggested to change the default password using the command: passwd

3. It is recommended to upgrade the Raspbian OS:

```
sudo apt-get update
sudo apt-get upgrade
```

4. Configure the RPI,  type the following command

```
sudo raspi-config
```

4.1 (changed in Bulleye) follow the menu and enable the camera: **Interface Options -> Legacy Camera**, enable legacy camera support -> Yes

4.2 (new) Since the raspbian (2020-02-23) it is mandatory to set the wifi locale to enable wifi which otherwise will be software blocked: **Localization Options -> Change WiFi country**. 

(Note: it is possible to check if the status of WiFi is blocked using the **_rfkill_** CLI command)

4.3 Expand the size of the filesystem: **Advanced Options -> Expand Filesystem**

4.4 Finish and confirm reboot the system. 

5. Download and install the SW using the following commands:

```
wget https://raw.githubusercontent.com/Hydrosys4/Master/master/bash/install_hydrosys4.sh

sudo chmod u+x install_hydrosys4.sh

sudo ./install_hydrosys4.sh

```

The installation will take same time. During the installation the script will ask to confirm or modify the following parameters (please take note of them because they will be used later for the configuration):

- **IP address** (default: 192.168.1.172) NOTE: the first three numbers of the IP address should be set according to your home wifi routers IP gateway addressed. Normally it is 192.168.1.xxx. The last number can be arbitrary chosen, suggested to be greater than 100.
- **Port** (default: 5172)
- **Wifi name** (default: Hydrosys4)
- **Wifi password** (default: hydrosystem)

Then additionally you can set the HostName:

- **Hostname** (default: hydrosys4-172)

It is also possible to install a MQTT broker on your raspberry if you require to use MQTT protocol to control remote sensors and actuators.

6. when installation is completed, it is required to restart the system.

The Instructions to access the web interface and configuration can be found in [Connect to the system interface](https://hydrosysblog.wordpress.com/2020/08/17/connect-to-the-system-interface/).