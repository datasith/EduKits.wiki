# Raspberry Pi Hackathon Application Examples

For the purpose of the Hackathon, we'll showcase the three most popular applications of the Raspberry Pi single-board computer.

## Internet of Things (IoT)

Follow the [instructions for installing WebIOPi](https://github.com/acrobotic/Ai_Demos_RPi/tree/master/demos/gpio#webiopi). Run the `setup.sh` script and when prompted to access your Pi from over the Internet, select 'yes'. If you have already installed WebIOPi, run the `./weaved-setup.bin` to install the Weaved IoT Kit and access your device over Internet. You will need to register at [http://developer.weaved.com](http://developer.weaved.com) to access your device.

## Robotics

### List of Parts

See the spreadsheet for more info about the parts you can use for this application; the main ones are:

1. [Acrobotic Robocar Kit: Mobile Robot Kit with 6V DC MotorsZoom](https://acrobotic.com/kit-00005)
1. [DRV8835 Dual Motor Driver Kit for Raspberry Pi B+](https://acrobotic.com/rpi-00014)

The Robocar Robotics Kit is a great platform for getting started quickly.  The need for a motor driver is due to the Raspberry Pi not being able to source enough current to drive the motors directly.  We've chosen the DRV8835 Dual Motor Driver Kit for Raspberry Pi B+ as it directly plugs onto the Pi, minimizing the wiring and setup for getting started.

Follow the instructions on the Github repository for getting the motors moving:
[https://github.com/pololu/drv8835-motor-driver-rpi](https://github.com/pololu/drv8835-motor-driver-rpi)

You'll need a 6V power supply (a 4xAA battery holder is included in the Kit) to power up the motors. The wiring and placement of the driver board on the Pi should look like this:
![Robocar Robotics Paltform - Wiring](https://github.com/acrobotic/Ai_Demos_RPi/blob/master/images/wiring_markii.jpg)
![Robocar Robotics Paltform - Wiring](https://github.com/acrobotic/Ai_Demos_RPi/blob/master/images/notes_markii.jpg)

## Kiosk/Multimedia display

Other than a VESA-compatible enclosure, you don't necessarily need hardware parts to get started with a kiosk-type application. Notable examples:

1. [https://github.com/MobilityLab/TransitScreen/wiki/Raspberry-Pi](https://github.com/MobilityLab/TransitScreen/wiki/Raspberry-Pi)
1. [One way to get started drawing graphics on an external display is using pygame](https://learn.adafruit.com/pi-video-output-using-pygame/overview)
1. [Tracking the International Space Station (ISS Above)](http://issabove.com)
1. [Using PyMame for building a 1200-game Vintage Arcade](http://hackaday.io/project/2090-raspberry-pi-vintage-arcade) (DIY Kit at acrobotic.com will be available on March 27th, 2015).