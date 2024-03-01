# Welcome to the spacemouse-osc wiki

## What is Spacemouse-OSC?

Spacemouse-OSC convert incoming HID data from a 3Dconnexion Spacemouse to OSC. It could help you to control external softwares with your Spacemouse.

## Knowledge Base

Spacemouse is a 6DOF device with 3 axes and buttons (number of buttons depends on your Spacemouse). Spacemouse-OSC convert the 6DOF data (x,y,z,yaw,pitch,roll) and buttons (actually the two first ones) to OSC messages.
Values of 6DOF are in the range of -1.0 to 1.0, buttons are 0 or 1.

| X axis| Y axis| Z axis| Roll| Pitch| Yaw|
|----------|----------|----------|--------|---------|-------|
| ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/translate_x_2.png) | ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/translate_z_2.png) | ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/translate_y_2.png) | ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/rotate_z_2.png) | ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/rotate_x_2.png) | ![img](https://github.com/dewiweb/spacemouse-osc/blob/main/resources/rotate_y_2.png) |

## Install Spacemouse-OSC

Install the latest version of Spacemouse-OSC for your platform (actually support macOS -not tested yet!-, Linux amd64/arm64/armv7l and Windows 64-bit).

## How to use Spacemouse-OSC?

See [Spacemouse-OSC README](https://github.com/dewiweb/Spacemouse-osc/blob/main/README.md)

[def]: https://github.com/dewiweb/spacemouse-osc/blob/main/resources/translate_x_2.png