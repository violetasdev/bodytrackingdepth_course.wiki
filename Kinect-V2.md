In this document, you will find the first steps in the configuration of your device. All the steps are being executed on a computer with **Windows 10 installed**. Remember to read the requirements for your device. 

## Requirements
The [recommended requirements](https://docs.microsoft.com/en-us/previous-versions/windows/kinect/dn782036(v=ieb.10)?redirectedfrom=MSDN) to use the device connected to a computer are as follow:

| Requirement          | Detail                                           |
|:---------------------|:-------------------------------------------------|
| **Operative system** | Windows 8.1 or higher                            |
| **Processor**        | Intel Core I7 3.1 GHz or higher x64              |
| **RAM**              | 4 GB                                             |
| **Graphics driver**  | Graphics driver support for OpenGL 4.4 or DirectX 11.0 |
| **Graphics card**    | NVIDIA GEFORCE GTX 1050 or equivalent            |
| **USB connector**    | USB 3.0 port __this is very important__          |
| **Additional**       | Along with the device, you should use an **adapter for connecting the device directly to the PC** |

## Basic Install
1. Connect the device properly to the adapter.
2. Connect the adapter to the computer using a USB 3.0 port. To verify which port your computer has, search for Device Manager in your Windows applications and check the Universal Serial Bus Controller menu.

<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/general/usb%20device%20manager.png" width=40%>


3. The computer will recognize your device, and it will automatically install the drivers for your Kinect V2. Check the links section in this page if you have trouble.
4. Once the process is finished and the system confirms the installation of the device with the message “_Your device is ready,_”.
5. Download the [Kinect for Windows SDK](https://www.microsoft.com/en-us/download/details.aspx?id=44561). You can alternatively search for it on the Internet as ___**Kinect SDK 2.0**___.

<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/Kinectv2/kinect%20sdk.png" width=40%>


6. Install the program.

## Testing configuration
1. Search in the computer the SDK
<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/Kinectv2/kinect%20sdk%20explorer.png" width=40%>

2. Open the SDK program. 
<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/Kinectv2/kinect%20sdk%20%20browser.png" width=40%>

3. Select the option ___**Kinect Configuration Verifier**___
4. Confirm in the last item of the verification, that you are receiving both the RGB and the depth streams

<img src="https://github.com/violetasdev/bodytrackingdepth_course/blob/master/wiki/Kinectv2/kinect_sdk_configuration.png" width=40%>

## Links (Updated 06.2021)
* [Updated Tutorials 2021](https://github.com/violetasdev/bodytrackingdepth_course/tree/master/KinectV2/docs)
* [Kinect for Windows SDK](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
* [Kinect for Windows Developer resources](https://developer.microsoft.com/en-us/windows/kinect/)
* [Kinect Runtime 2.2](https://www.microsoft.com/en-us/download/details.aspx?id=57578) (Drivers if your computer don't recognize the device automatically)

