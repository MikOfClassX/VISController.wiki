## **VISController® - VideoInputSwitcher Controller for Android - © ClassX Development**

_The Video Input Switcher controller (VISController) is a little yet powerful app for Android OS, compatible with phones and tablets._
_The aim of the app is to let users control the ClassX VideoInputSwitcher® plugin with an easy gui that's about 1:1 the real user interface we can find on LiveBoard®._

The app itself has been created with AppInventor® and uses the LBControl TCP/IP protocol of [ClassX LiveBoard](https://www.classxcg.com/). It possible to download application source blocks from https://github.com/MikOfClassX/VISController

## How to run VISController on your phone or tablet device

**INSTALLATION**
- Download the VISController apk https://github.com/MikOfClassX/VISController/raw/main/VISController.apk
- Install the APK (it will require that you allow install from unknown sources in the device settings)
- Open the VISController app

![](https://github.com/MikOfClassX/VISController/raw/main/media/VISController_setup.gif)

**NETWORK SETTINGS (VISController)**
- Mandatory: the device must be connected to the same network of the LiveBoard workstation
- Type "ipconfig" in cmd to get the IP address of the LiveBoard workstation (i.e. 192.168.1.12)
- Click VISController "settings" button and set the LiveBoard workstation IP address and comunication port (i.e. 301 by default. Check the LiveBoard prefs)
- In LiveBoard, create a VideoInputSwitcher plugin and set its name to "Video Input Switcher" (this is the default)
- Click VISController "connect" button and you'll get a green light if the connection with LiveBoard is working
- Done. The VideoInputSwitcher is now under control of the VISController

