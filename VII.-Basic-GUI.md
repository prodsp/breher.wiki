The installation process for the Automatic Beer Brewer involves cross-compiling the Qt libraries for Raspberry Pi and building the C++ backend and QML front end applications.
# SW Requirements
* Raspberry Pi OS (Raspbian)
* Ubuntu 22.04.2 LTS
# Cross-compiling Qt Libraries
For cross-compiling I followed the [Qt Wiki for Rapsberry Pi cross-compiliation](https://wiki.qt.io/Cross-Compile_Qt_6_for_Raspberry_Pi).
* Set up an Ubuntu virtual machine on your development machine.
* Install the necessary tools and libraries for cross-compilation.
* Download the Qt source code for the desired version.
* Configure the cross-compilation environment for Raspberry Pi 4.
* Build the Qt libraries using the cross-compilation toolchain.
* Transfer the compiled Qt libraries to the Raspberry Pi.
# C++ backend
The following libraries are used in the application:
* QtCore, QtQuick
* libsensors(With a small Linux device tree modification)

The Qt C++ backend is ideal for this application, for it's event handling capabilities, and it's low resurce requirements. This layer communicates with the kernel and the sensors, and connects these devices to the QML front-end.
# QML frontend
The GUI is developed using QML for quick and easy developement. In the future a GUI webstream is possible using OpenGL in QML.
The QML frontend is introducing a simple and easy-to-use graphical interface that controls and monitors various components. This interface allows you to control 10 valves, adjusting how open or closed they are from 0 to 100%. It also lets you start or stop 2 pumps with just a few clicks. You can control a solenoid effortlessly, opening or closing it whenever necessary. Additionally, it helps regulate the temperature in the system by managing two high-power heating elements.

![brehergui](https://github.com/prodsp/breher/assets/134526070/28306593-575a-4727-93e6-36fe35fd77ef)
