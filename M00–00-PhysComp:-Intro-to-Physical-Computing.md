https://drive.google.com/open?id=1o2LRPDoVqLY-f8-CEluiKkq7tRDeY0lP

## External Links

1. [Raspberry Pi Homepage](http://www.raspberrypi.org/)
1. [Raspberry Pi Official Documentaion](http://www.raspberrypi.org/documentation/)
1. [Raspberry Pi Forums](http://www.raspberrypi.org/forums/)
1. [Raspberry Pi StackExchange](https://raspberrypi.stackexchange.com)
1. [Raspberry Pi 2 Model B](http://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
1. [Raspberry Pi Code](https://github.com/raspberrypi)
1. [Raspberry Pi Unofficial Wiki](http://elinux.org/RPi_Hub)
1. [Raspberry Pi Pinout](http://pi.gadgetoid.com/pinout)
1. [Acrobotic Hackathon Kit](https://acrobotic.com/categories/hackathon?limit=all&mode=list)

## From 0 to Running with Raspberry Pi 2

0. Assemble [PiTray](https://github.com/acrobotic/Ai_Enclosure_RPi/tree/master/RPiB%2B/PiTray_WD) enclosure by following the [assembly instructions](https://github.com/acrobotic/Ai_Enclosure_RPi/blob/master/RPiB%2B/PiTray_WD/PiTray_Assembly_Instruction.pdf).
1. Insert NOOBS (New Out Of the Box Software) microSD card.
1. Connect [monitor](https://acrobotic.com/dis-00002) using [HDMI to DVI](https://acrobotic.com/cbl-00016).
1. Connect [mini wireless keyboard and touchpad](https://acrobotic.com/acs-00009) RF USB transceiver.
1. Connect [wireless USB adapter](https://acrobotic.com/acs-00001).
1. Connect the [5V/2A micro-USB wall adapter](https://acrobotic.com/pwr-00012) to micro-USB host port.
![quick start guide connections](https://github.com/acrobotic/Ai_RPi_Examples/wiki/qsg-0.png)
1. Change default GB/UK language and keyboard layout to US. 
![NOOBS with language and keyboard selection highlighted](https://github.com/acrobotic/Ai_RPi_Examples/wiki/noobs.png)
1. Click Install.
1. After installation is complete installer will reboot.
1. On first boot, the Raspberry Pi Configuration Tool (`raspi-config`) will start.
![raspi-config menu](https://github.com/acrobotic/Ai_RPi_Examples/wiki/raspi-config.png)
1. Select "Enable Boot the Desktop/Scratch" and select "Desktop Log in as user 'pi' at the graphical desktop".
1. Select Finish.
1. Select Yes to allow reboot.

* The default login for Raspbian is username `pi` with the password `raspberry`.
* If you did not enable the graphical user interface to start automatically, type `startx`. Use `sudo raspi-config` from a terminal to configure the automatic startup of the graphical interface.

## Configuration

### Remote Access Console

SSH is enabled by default. See http://www.raspberrypi.org/documentation/remote-access/ssh/ for information on SSH clients.

### Remote Access GUI

1. `sudo apt-get update`
1. `sudo apt-get install x11vnc`
1. `mkdir -p /home/pi/.config/autostart`
1. `leafpad /home/pi/.config/autostart/vnc.desktop`
1. Enter the following

    ````
    [Desktop Entry]
    Type=Application
    Name=VNC
    Exec=x11vnc -display :0 -forever
    StartupNotify=false
    ````


### Setup WiFi on Corporate WPA2 Network using TLS Client Certificate 

1. Log in to a Windows workstation using your personal Windows domain credentials,
1. Click the Start button, Run, then type `mmc`.
1. Click File > "Add/Remove Snap in...".
1. Click Certificates.
1. Click Add.
1. Select "My User Account".
1. Click Finish.
1. Expand "Certificates - Current User" > Personal > Certificate.
1. Right-click the personal certificate
1. Left-click All Tasks > Export... (Intended Purpose = Client Authentication)
1. Select "Yes, export the Private Key". 
1. Click Next.
1. Select Choose "Include all certificates in the certification path if possible" and "Export all extended properties".
1. Enter a password and confirm the password.
1. Click Browse to save the file to your desktop or the location you prefer.
1. Enter the file name `mycert.pfx`.
1. Click Finish.
1. Transfer certificate file `mycert.pfx` to the Raspberry Pi `/home/pi` directory. 
 * If you have a wired Ethernet connection established and an SSH client on the **host** computer: `scp mycert.pfx  pi@respberrypi.local:/home/pi/`
1. Open a terminal.
1. `cd /home/pi`
1. `openssl pkcs12 -in mycert.pfx -clcerts -out user.pem`
1. Enter password used when exporting PFX certificate.
1. Enter same (or new) password for the PEM certificate. 
1. `openssl pkcs12 -in mycert.pfx -cacerts -nokeys -out myca.crt`
1. Enter password used when exporting PFX certificate.
1. `sudo mv myca.crt /usr/local/share/ca-certificates/`
1. `sudo leafpad /etc/wpa_supplicant/wpa_supplicant.conf`
1. Edit contents to contain the following. Where `ssid` is the name of your wireless network and identity if your fully qualified domain username (e.g. `username@domain.example.com`). If this file already exists, skip the first two lines below.

    ````
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    
    network={
            ssid="myssid"
            key_mgmt=WPA-EAP
            pairwise=TKIP
            eap=TLS
            identity="username@domain.example.com"
            client_cert="/home/pi/user.pem"
            private_key="/home/pi/user.pem"
            private_key_passwd="my key password"
            ca_cert="/usr/local/share/ca-certificates/myca.crt"
    }
    ````
1. `sudo leafpad /etc/network/interfaces`
1. Add the following on line 2.

    ````
    auto wlan0
    ````
1. `sudo service networking restart` (if you are connected via SSH or VNC, you will be disconnected)
1. Use `ifconfig wlan0` to determine your current wireless IP address.

### Speak IP Address On Boot

1. Open a terminal.
1. `sudo apt-get install festival festvox-kallpc16k`
1. `leafpad /home/pi/sayip.sh`
1. Enter the following.

    ````
    #!/usr/bin/env bash
    # Say the IP address
    _IP=$(hostname -I)
    if [ "$_IP" ]; then
      MY_IP=`hostname -I | sed -e 's/\./ dot /g' -e 's/[0123456789]/ & /g'`
      echo "Hello, this is Raspberry Pie. My I P address is $MY_IP" | /usr/bin/festival --tts
    fi
    exit 0
    ````
1. `chmod +x /home/pi/sayip.sh`
1. `sudo leafpad /etc/network/interfaces`
1. Append the following to both the `iface eth0` and `iface wlan0` stanza.

    ````
    post-up /home/pi/sayip.sh
    ````
1. `amixer cset numid=3 1`
1. Connect a speaker or headphones to the audio jack.
1. Test your script by running `/home/pi/sayip.sh`
1. `sudo reboot`

### Set Timezone

1. `sudo dpkg-reconfigure tzdata`
1. Select "America/Los_Angeles"

### Synchronize with Network Time Server

This will keep your clock synchronized with the `pool.ntp.org` NTP time server. This will persist across reboots.

1. `sudo apt-get update`
1. `sudo apt-get install ntpdate`

### Disable video blank

1. Open a terminal.
1. `sudo leafpad /etc/X11/xinit/xinitrc` (or `/etc/xdg/lxsession/LXDE/autostart`)
1. Enter the following
    
    ````
    @xset s off
    @xset -dpms
    @xset s noblank
    ````
1. `sudo leafpad /etc/lightdm/lightdm.conf`
1. Enter the following under the `[SeatDefault]` section
    
    ````
    xserver-command=X -s 0 dpms
    ````

### Auto-start Console Program

1. Open a terminal.
1. `sudo leafpad /etc/rc.local`
1. Before the `exit 0` (last line), add the absolute path to your program followed by an ampersand (e.g. `/path/to/program.sh &`) to the script you wish to have started automatically on boot.

### Auto-start GUI Program

1. Open a terminal.
1. `mkdir -p /home/pi/.config/autostart/`
1. `leafpad /home/pi/.config/autostart/program.desktop`
1. Add the following (`Exec` to point to the absolute path to your program).

    ````
    [Desktop Entry] 
    Type=Application
    Exec=/path/to/program.sh
    ````

### Auto-start Console Program in a GUI Terminal

This is useful during development because it allows you to easily see your console program terminal output and to be able to terminate it easily (`Ctrl-C`).

1. Open a terminal.
1. `mkdir -p /home/pi/.config/autostart/`
1. `leafpad /home/pi/.config/autostart/console_program.desktop`

    ````
    [Desktop Entry]
    Type=Application
    Terminal=false
    Exec=lxterminal --command "/path/to/console/program.sh"
    ````

### Disable `sudo` Password

See #SUDOERS at http://www.raspberrypi.org/documentation/linux/usage/users.md.

## Specifications

### CPU and Memory

* Broadcom BCM2836 SoC
 * 900MHz quad-core ARM Cortex-A7 CPU (ARMv7 instruction set)
 * Hardware floating point
* 1GB LPDDR2 RAM (shared with GPU)
* VideoCore IV 3D graphics core
 * Broadcom VideoCore IV @ 250 MHz, OpenGL ES 2.0 (24 GFLOPS), 1080p30 MPEG-2 and VC-1 decoder (with license), 1080p30 h.264/MPEG-4 AVC high-profile decoder and encoder

* No on-board flash memory

### I/O

* 4 USB 2.0 ports
* 40 GPIO pins 2.54 mm (100 mil) expansion header: 2x20 strip
 * Providing 27 GPIO pins as well as +3.3 V, +5 V and GND supply lines
![GPIO header pin-out](https://github.com/acrobotic/Ai_RPi_Examples/wiki/GPIO_Pi2-element14.com.png)
* Full-sized HDMI (rev 1.3 & 1.4) port
* 10/100 Ethernet port
* Combined 3.5mm audio jack and composite video
* Camera interface (CSI)
* Display interface (DSI)
* MicroSD (SDIO) card slot
* JTAG (not populated)

* Only one PWM channel (GPIO18)
* No analog input/output :frowning: 
 * For analog to digital input **and** output conversion or if you require a smooth analog output, get an [8-bit ADC/DAC I2C device](https://acrobotic.com/brk-00050). 
 * For analog input and PWM output, add an Arduino to your project using a [Proto Hat](https://acrobotic.com/rpi-00010), [4-channel MOSFET level shifter](https://acrobotic.com/acr-00011), and a [Breaduino](https://acrobotic.com/kit-00006).