# Azure Kinect

In this document, you will find the first steps in the configuration of your device. All the steps are being executed on a computer with **Windows 10 installed**. Remember to read the requirements for your device. 

## Specifications
The [recommended requirements](https://docs.microsoft.com/en-us/azure/kinect-dk/system-requirements) to use the device connected to a computer are as follow:

| Requirement          | Detail                                           |
|:---------------------|:-------------------------------------------------|
| **Operative system** | Windows 10, Linux Ubuntu 18.04                   |
| **Development environment requirements** | Visual Studio 2013 or higher |
| **Processor**        | Seventh Gen Intel® CoreTM i5 Processor (Quad Core 2.4 GHz or faster) |
| **RAM**              | 4 GB                                             |
| **Graphics driver**  | Graphics driver support for OpenGL 4.4 or DirectX 11.0 |
| **Graphics card**    | NVIDIA GEFORCE GTX 1050 or equivalent            |
| **USB connector**    | USB 3.0 port __this is very important__          |
| **Additional**       |  Along with the device, you should use an **adapter for connecting the device directly to the PC** |

## Basic Install
1. Connect the USB-C cable to the camera.
2. Connect the camera to the computer using a USB 3.0 port. To verify which port your computer has, search for Device Manager in your Windows applications and check the Universal Serial Bus Controller menu.
<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/general/usb%20device%20manager.png" width=40%>


3. The computer will recognize your device, and it will automatically install the drivers for your Azure Kinect.
4. Once the process is finished and the system confirms the installation of the device with the message “_Your device is ready,_”.
5. Download the [Azure Kinect Sensor SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK/blob/develop/docs/usage.md). You can alternatively search for it on the Internet as ___**Azure Kinect Sensor SDK**___.
6. Install the program.

## Testing configuration
1. Search in the computer the Azure Viewer SDK
2. Open the Azure Viewer SDK program 
3. On the top left, you should be able to see the serial number of your device.
4. Check that you are receiving both the RGB and the depth streams

## Links (Updated 05.2021)
* [Azure Kinect Documentation](https://docs.microsoft.com/en-us/azure/kinect-dk/)
* [Azure Kinect Sensor SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK/blob/develop/docs/usage.md)