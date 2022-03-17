# 1. Overview of Industrial Android
The Android OS is already the most widely used operating system in the world today, in some consumer electronic products such as mobile phones and tablets, to dominate, due to its strong ecology, friendly UI interface, convenient control, extensive support for 5G, WIFI and other modules, as well as open source and free, in recent years, the industrial industry to Android The demand for the system is also increasing, and the Android system has been more and more widely used in industry-related products, and its importance has become increasingly prominent. Especially in retail, industrial HMI, smart healthcare, logistics and other industries, the demand for industrial Android has exploded.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158570412-7f298d44-b43a-4ac3-bfaf-563fe67db4cd.png">

But in actual use, because the industrial industry application scenarios and mobile phones and other terminal equipment use scenarios are very different, our customers in the industry to use Android have encountered some native Android can not meet the function, the need to modify the Android system, customized, in order to better use the industrial site. However, for upper-level developers, they are generally more familiar with the business logic of upper-level application development and industry, and they know very little about the development of the underlying and framework layers of Android, and it is difficult to transform the system according to industrial needs, which has also become a pain point that the Android system must solve in industrial applications. It can be said that to create an Android system suitable for industrial application scenarios, there is a very large urgent need for the current industrial Android application.

Let's first go back to the industrial application scenarios, compared to the mobile phone and other terminal consumer electronics Android products, what are the differences:

* The scene is unattended
* Device deployment is decentralized
* Enterprise-level security guarantee
* Kiosk support
* Industrial peripheral support
* Industrial communication protocol support
* Stability and reliability
* x86 , ARM multi-platform support
Based on some of the above industrial scenarios, it extends the corresponding industrial needs, such as remote device management, Kiosk mode, industrial protocol support, security solutions, etc., based on these market needs, many industrial control manufacturers or industry software integrators, such as: Zebra, Elo, Honeywell, etc., have provided or are continuing to improve industrial Android System Solutions, hoping to become a leader in industrial Android solutions, to gain a larger market share, and there are also some pure software companies that can provide industrial Android solutions, such as Airwatch, SOTI, APPtec360, etc., I believe that we have also seen the importance and growth of this market.

For Advantech, we have recognized the importance of the Android system in industrial applications in 2020, or even earlier, because Advantech has many embedded products suitable for retail, in-vehicle, industrial HMI and other scenarios, in recent years, Advantech has also vigorously launched ARM products, in these industry scenarios, many customers have been introduced roid system, the demand for Android has become an explosive trend, we have received demand, in the past two years significantly rapid growth, so in the industrial Android solutions, Advantech must be able to provide a highly stable and reliable one-stop industrial Android solutions, which provide including industrial peripheral module SDK Development packages, Android device management solutions, Android APP distribution and deployment, Android device cloud edge collaboration and other overall solutions and development kits that are closely related to industrial needs, and according to the development trend and market feedback, continuous improvement and improvement, in order to continue to increase the competitiveness of Android products in the market.

Advantech hopes to build the core capabilities of Industrial Android by providing Industrial Android solutions and development services, creating a complete Android end-to-cloud solution, and combining AD&W hardware products into a fully validated completion solution to help customers quickly build their leading Industrial Android System solutions.

# 2. Advantech Android General Introduction
## 2.1 What is Advantech Industrial Android Solution
One-stop industrial Android solution, according to the application requirements of industrial scenarios, Advantech has carried out professional optimization for standard Android systems, including stability, reliability improvement, startup speed optimization, industrial peripheral support, enterprise-level security settings and other system-level optimization. At the same time, it provides a variety of industrial requirements solutions such as Kiosk mode management, remote desktop, remote application OTA, remote device management, private application store, and rapid data cloud migration. So that customers can quickly according to the needs, focus on business logic, quickly complete the development and integration of system solutions, and achieve rapid product release and landing.

## 2.2 Advantages
* Perfect industrial peripheral module and peripheral support
* Enterprise-level Android system security settings
* Provide industrial application development SDK and reference sample programs
* Various industrial applications with added value software (Kiosk management, remote desktop, anomaly detection......). 
* Provide remote device management solutions
* Provide a private Android app store
* Open data migration to the cloud and cloud-side collaboration solutions

## 2.3 System Architecture
<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158542022-32c44a29-686b-4e57-8418-46ed40e4d282.png">

## 2.4 Support for hardware products
The Android software solution introduced later can theoretically support all Advantech Android products, and has been tested and validated on a variety of Advantech Android products, including X86, NXP iMX6/iMX8, Rockchip Rk3288/3399, QUALCOMM and some other platforms are supported.

Proven Advantech products include:

* AIM series industrial tablets (Android 6, Android 10).
* PPC/TPC industrial HMI products (Android 6, Android 8, Android 10).
* ITA Rail Transit Products (Android 10).
* UPOS Smart Retail (Android 6, Android 8, Android 10).
* Smart medical products (Android 6, Android 8, Android 10).
* In-car products (Android 6, Android 8, Android 10).

Advantech also supports customization of software and supporting hardware.

## 2.5 Requirements Scenarios
Advantech Industrial Android solutions can meet the following usage scenarios and requirements:

* Scenarios that need to connect various industrial peripherals
* Scenarios where kiosk solutions need to be made
* Scenarios where Android devices need to be set up for enterprise-level security
* Scenarios where remote application management and update are required
* Scenarios where you need to push files remotely
* Scenarios where remote device monitoring and management need to be done
* Scenarios where data migration to the cloud is required based on android system

<img width="452" alt="image" src="https://user-images.githubusercontent.com/20899121/158544823-a77f9efd-24ff-41d4-9484-33627c95d46a.png">

# 3. Android device-side value-added scheme
## 3.1 Industrial Peripheral Support and Development Kits
(1) Android supports industrial peripherals
Advantech Android supports a variety of common industrial modules, and for modules that require secondary development, it provides secondary development SDKs and sample programs. For details, please contact Advantech Sales for further information.

* [Barcode reader](https://www.advantech.com.cn/products/barcode-scanner/sub_a102408c-aee6-4fbb-9c09-53e7bc9f0bc2)
* [iDoor module (WIFI, Bluetooth, GPS, CAN, serial port, GPIO...)](https://www.advantech.com.cn/products/advantech-idoor-module/sub_efdb96af-a8f7-4cde-9592-dbf5c9794d16)
* [Printer](https://www.advantech.com.cn/products/thermal-printer/sub_d5b17c00-57dc-4201-856d-f9115a6efc2a)
* [4G/5G](https://www.advantech.com.cn/products/aiw-300-series-(lte-4g-5g)/sub_0201e448-2599-465f-bb70-88d04b84917c)
* [WIFI/BT](https://www.advantech.com.cn/products/aiw-100-series-(wi-fi-4-5-6-6e)/sub_1-2r51yz)
* [RFID](https://www.advantech.com.cn/search/?q=RFID&st=product&sst=Products)
* [Vehicle Docking Station(CAN, 串口，GPIO,GPS...)](https://www.advantech.com.cn/search/?q=Vehicle%2BDocking&st=product&sst=Products)

The types of peripherals and modules that Android can support are not limited to the above, if you use Advantech products, we also provide customized support services.

(2) Advantech MRM (Mobile Resource Management) SDK development kit
The MRM Development Kit provides a variety of APIs, including power management, DIO, CAN, display, etc., please refer to the following URL for MRM related detailed instructions and reference code:<br>
MRM Development Documentation: https://github.com/AIM-Android/MrmSdk/wiki<br>
MRM Development Reference Code: https://github.com/AIM-Android/MrmSdk<br>
MrM development kits require supporting hardware, if there is a need, you can contact the local sales for details.

(3) Advantech Scan Code Gun SDK Development Kit
* Supports Newland EM 2096 and Honeywell n3680
* Support SDK-based development (broadcast messages).
* Support keyboard input mode
* Provides scannerWedge applications to configure the scanner
* Provide SDK-based development kits and reference source code:

Detailed description and reference code: https://github.com/AIM-Android/ScannerWedgeSample

(4) Serial port SDK
The SDK of serial port on Android is standard, you can refer to some examples on GitHub to develop serial port applications.
The following is the Android serial port development reference code on GitHub
https://github.com/kongqw/AndroidSerialPort<br>
https://github.com/cepr/android-serialport-api

## 3.2 Enterprise-level security configuration management
Do you care deeply about data security for enterprise devices? Do you want to limit certain capabilities of your device? Do you want all devices to have the same settings? Do you want device consumers to always use devices within the limits of the company's capabilities? For industrial Android devices, I think security is definitely the top priority, is the first consideration of everyone, for example, you may need to completely disable the ADB debugging function, you may need to disable the USB function in normal use, only when needed to open, or you do not allow device users to install APP applications to industrial equipment at will. Or uninstall existing applications at will, you do not want the user of the device to connect the device to the insecure WIFI, but can only connect to the fixed set of WIFI, or the complexity of the system password setting has a certain mandatory requirement, can not set a simple password, etc., I think, should be a lot of industrial Android Customers have such a need, hope to achieve these security-related settings, and only the administrator can set, after setting, the general device user can not change these settings, even if he can fully operate the device, can open the system settings page, can not change these security settings.

If the above security scenarios are your needs, then Advantech SecurePolicySetting Enterprise Security Configuration Management Solution, its rich setting functions will meet your various setting requirements for Android system security.

In fact, Google officially also realizes the needs of this enterprise, for the enterprise Android application scenario, launched the enterprise security related AER certification and enterprise mobile management EMM program, Advantech SecurePolicySetting program, officially based on /b25>An implementation of Google's security method does not require any huge human, physical, and financial resources to pass Google's GMS, AER-related certification, in addition, in Chinese mainland and other areas that cannot use Google services, it will not be possible to use Google-related solutions, Advantech tting, it can not only make universal settings and system settings for Android devices, but most importantly, it can make security settings at the level of enterprise management of the device, which cannot be completed by standard settings apps. tting application can be a special way to obtain the Device Owner permission to become a DPC application, after which it can set the Android device at a high level, thereby limiting the scope of the device user's manipulation of the device. Improve device security, for example: SecurePolicySetting can disable the device's Bluetooth, GPS, camera capabilities; can limit the ability of USB transmission; can lock the device to the target WIFI; ...... lock screen password, screen hibernation time, time and time zone, lock screen notification These capabilities can be combined with specific application scenario combinations to extend the display of personalized enterprise device management solutions.
On an Android device, the settings added by Advantech SecurePolicySetting cannot be changed by the device holder or other software, only the administrator can change it in the background with the help of other software, this feature ensures the security of the SecurePolicySetting settings, and will not be changed by the device holder. It will not be tampered with by other applications, nor will it be invalidated by reboot, so that the device is completely managed by the enterprise administrator, which is also the embodiment of "security".

In addition, SecurePolicySetting can also combine the Advantech AppHub remote device management software to create the EMM enterprise-level management software proposed by Google, which is very suitable for scenarios with high requirements for enterprise device security.

### 3.2.1 Setting Content
Advantech enterprise security settings can set many security options, and continue to increase and improve, and currently support the following security settings:

1) Bluetooth
Turn On and off Bluetooth, disable Bluetooth function.
Disabling the Bluetooth function can disable the device Bluetooth in any way, and Bluetooth transmission is no longer a security risk for device data.

2) WiFi
Turn on and off WiFi, disable WiFi, lock to specified WiFi, etc.
Locking the WiFi guarantees that the device is always connected to the target WiFi and cannot be switched.

3) USB
Disable USB transfer.
It is possible to disable the acquisition of device internal data through USB to protect the security of device data.

4) Positioning
Turn on targeting and disable targeting.

5) ADB
Turn on ADB and disable ADB.
Turning on ADB puts the device into developer mode for developers to operate, and disabling ADB prevents the device from being turned on in any way to take deep control of the device.

6) Lock screen page
Minimum complexity requirements for lock screen passwords, minimum length requirements for lock screen passwords, Disable unlocking by trusted agents, Suppress notifications, And set unlock methods.

The purpose is to improve the quality of the lock screen password, disable other clever unlocking methods, and protect the security of the device by raising the unlock threshold.

7) Screen timeout

Set the timeout, set an optional timeout range, and disable modification of the timeout.
You can pin the device lock screen timeout to a value or range.

8) Volume and backlighting
Adjust volume, Disable volume adjustment, Disable microphone and mute, Adjust backlight, Auto backlight.

9) Time zone
Automatic time zones and times, Disable time zone and time modification.

10) Miscellaneous
Disable camera, disable screenshots, disable auto-password filling, record device security logs, auto-rotate screen.

Disabling cameras, screenshots, and password padding can protect device data security, and security logs can record device behavior, which is convenient for understanding the operation of the device and analyzing abnormal conditions.

More safety settings are being added.

### 3.2.2 One-stop configuration management tool
Advantech SecurePolicySetting is a background service program without a UI interface, which needs to be combined with other configuration tool software to complete the device setting work. At present, we have provided two solutions to interact with SecurePolicySetting to complete the relevant setting actions, as shown in the following figure:

<img width="446" alt="image" src="https://user-images.githubusercontent.com/20899121/158547301-3dba85ec-5f6c-418f-a01c-c17a910807aa.png">

Figure: Device security management scenario

From the above figure, you can see that there are two ways to set up enterprise-level security for Android devices, and customers can choose the right solution according to their needs:

One is to combine the AppHub remote device management solution to set the security of android devices from the remote end

l One is to directly set the security settings of the device on the hand by scanning the code through the mobile APP
1) Remote provisioning scheme based on AppHub

AppHub is a remote device management system, there are many functions, security settings is only one of its functions, detailed information can view the content of chapter 4, AppHub needs to deploy an AppHub server, the server can centrally manage a lot of Android devices, administrators access AppHub through the browser /b23>Server, you can realize the management of Android devices, for the security setting function, is the same, the management of the web through the web, on the web page security settings, and then remotely push the security settings to the Android device, of course, there is a premise here, that is, android devices need to install agent client software , and the AppHub server to establish a network connection, so as to achieve the purpose of remotely configuring the device.

AppHub also supports exporting configurations to .yaml files, where users can share files to replicate a set of configurations across multiple devices, which is ideal for configuration needs within the same enterprise or the same type of device. Through AppHub, batch settings for Android devices can also be achieved.

The following are the functions that have been implemented for the Android platform, users can visit the AppHub webpage, set the device on the webpage, and the relevant function setting interface is as follows:

* Network-related settings

<img width="444" alt="image" src="https://user-images.githubusercontent.com/20899121/158547436-8699296f-50ff-4ae6-91ae-020f1e0c71be.png">

* System-related settings

<img width="442" alt="image" src="https://user-images.githubusercontent.com/20899121/158547556-4ca41d9e-9977-4549-9e23-1384f8c62dfa.png">

* Safety-related settings

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158547642-db49d4ff-3ebd-427f-aeec-f1c814a7e910.png">

Through the settings on the web side, these configurations can be pushed to the device, and the device side can be effective, and the user on the device side cannot change these settings and security policies.

2) On-site setting scheme based on mobile APP

Mobile app can set the options and web settings are the same, but do not need to build a centralized server, only need to use an Android phone, install an App, you can install the industrial Android device security settings and configuration, very program, but can not do remote configuration of the device, Be sure that your phone and device are on the same network. The relevant configuration interface is as follows:

* Network configuration:

<img width="229" alt="image" src="https://user-images.githubusercontent.com/20899121/158547763-f15586d7-7e00-4329-8dce-2acf501e7bb2.png">

* System configuration:

<img width="221" alt="image" src="https://user-images.githubusercontent.com/20899121/158547813-fc713f1c-3144-4002-aeb5-ea0b6ce5fe31.png">

* Security settings:

<img width="231" alt="image" src="https://user-images.githubusercontent.com/20899121/158547874-2cf13d0c-e448-4340-b2c3-3a672ac2e46c.png">

Figure: DeviceStaging configures the device interface

After the configuration settings on the mobile phone side, these configurations can be quickly transmitted to the Android device side by scanning the code and taking effect on the device side. Similarly, the user on the device side cannot change these settings. At the same time, the mobile application can also save these configurations, and when needed, you can call up the configuration file and directly configure it to the device that needs to be required.

### 3.2.3 Open secondary development interface
If customers feel that neither of the above configuration tools is very satisfactory, or want to integrate configuration functions into their own solutions, they can also choose to develop proprietary configuration tool software. SecurePolicySetting provides an SDK development package, using which customers can develop configuration tools that meet their own needs, and can also manipulate SecurePolicySetting to achieve device security configuration purposes.

### 3.2.4 Application Scenarios
SecurePolicySetting focuses on device settings, and according to the current software architecture, it supports single and batch item setting scenarios. However, combined with user scenarios, we recommend file-based (batch item) device configuration or customized EMM (enterprise mobility management) enterprise management solutions.

The so-called file-based configuration means that customers can first analyze their own needs and list specific configuration requirements; secondly, use DeviceStaging/AppHub to combine different configuration items and create corresponding configuration files; and finally send the planned configuration files to the target device group without discrimination after processing, so as to achieve unified setting management of devices in the jurisdiction.

In the EMM solution, we can customize the system for customers, and pre-install SecurePolicySetting, preset configuration files, and enforce the relevant settings after the first boot of the device, so that all devices can be guaranteed to have the same configuration during the use stage, avoiding equipment users from operating on the device that the enterprise does not allow, which is more secure for enterprise management equipment. At present, SecurePolicySetting has supported more than 30 settings, and more settings are being unlocked, and customers interested in enterprise device management in the future can use the SecurePolicySetting EMM solution to achieve more functions.

## 3.3 Kiosk setting management
Kiosk management tool can set any application to boot full-screen automatic full-screen launch, Android system status bar and navigation bar will also be automatically hidden, if the device works in this mode, we are called Kiosk mode.

In daily life, we can also see a lot of equipment working in Kiosk mode, such as: self-service machines, digital advertising machines, navigation equipment, ATMs, POS cash registers and so on. There are also some scenes that we usually do not see, if the factory production line, industrial automation site equipment, a version will also work in Kiosk mode, that is, boot to run business programs, rather than boot to the system desktop.

Kiosk management software function: that is, you can set the guest's third-party App to become a kiosk APP, automatically start the app after booting, the general kiosk application scenario has higher security requirements, so you want to exit the kiosk mode, An administrator is required to enter the correct password to exit.

Functions and benefits of Advantech kiosk management solution:

* You can set any APP application to kiosk boot automatic full-screen launch application, automatically hide the status bar and navigation bar
* Provides a Web browser-based Kiosk application that can be made into a whitelist for WEB application URL access
* l For management tools, passwords can be set according to needs;
* l You can disable uninstallation and install App applications;
* l You can set the whitelist of the management App application;
* l System parameters can be modified;

The main interface of the management tool is as follows:

<img width="439" alt="image" src="https://user-images.githubusercontent.com/20899121/158548501-f0e24739-d7f5-43a1-9d64-c590ce12171b.png">

In the above figure, select the App you need to set to Kiosk mode to set it, and the selected App can start automatically full screen.

If you want to open the browser directly and visit a web page, we have built a webview component into the Kiosk management tool (Firefox, chrome and other browsers, can not automatically hide the browser's own menus, toolbars, navigation bars, etc., so it is impossible to do the real Kiosk). Through our built-in webview component, you can do a real web Kiosk, the relevant operations are as follows:

Webview URL, click WebStation Setup in the image below
<img width="448" alt="image" src="https://user-images.githubusercontent.com/20899121/158548549-989aba05-907b-4d1c-9b22-76d5bab933d8.png">

Enter the web page that you want Webview to visit by default

<img width="468" alt="image" src="https://user-images.githubusercontent.com/20899121/158548604-48c78b7c-e5a1-442c-8869-7dcc9a7744e4.png">

Select the WebStation icon and set it to the Kiosk app, and WebStation will display it in full screen and display the web page you just set up. Even after restarting, WebStation will automatically start full screen and display the webpage.

<img width="449" alt="image" src="https://user-images.githubusercontent.com/20899121/158548641-3f4f8eb3-1d77-4305-aecb-0deb6cec7441.png">

This is the effect of the display, you can open to, you can no longer see the Android desktop, nor can you see the status bar and navigation bar of the Android device.

<img width="449" alt="image" src="https://user-images.githubusercontent.com/20899121/158548682-2a8cbfe1-7e3c-4526-949d-9ed7fb36eab4.png">

You can also set other applications as Kiosk applications, such as setting third-party Firefox as a kiosk APP, select Firefox, click Lock & Launch, you can complete the setting:

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158551397-3290f424-913c-49bf-9011-bc47a363bb69.png">

<img width="447" alt="image" src="https://user-images.githubusercontent.com/20899121/158551398-be191c81-3b38-4445-aeec-22346869f5c7.png">

Once set, every time you boot it will automatically start full screen, so if you have to fall back to the desktop, do some operations, or modify the setting of another APP as Kiosk App, how to quit?

Exit kiosk mode-related operations:

The gesture in the upper left corner of the screen, pulling from left to right, and lasting more than a second, triggers the handler that exits kiosk mode, bringing up a dialog box for entering the password.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158551445-bd6c8ab8-da79-44be-83c1-6d518ef69738.png">

Once you have entered the correct password, you can exit. Passwords can be set and modified by administrators.

<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158551525-4c3d6a85-0626-496c-bc20-9a1f312ac94e.png">

If you need to remotely set up and control the Kiosk mode of the device, we provide AppHub remote device management solutions to meet your needs, see Chapter 4 for details.

## 3.4 Remote Desktop
Have you ever encountered the need to operate your Android device remotely? In fact, the general Android phone users, should not have such a demand, because the mobile phone is a personal private device, should not want someone can remotely connect to your mobile phone, but if there is an industrial Android device, in fact, the remote desktop this demand is still relatively common, with the remote desktop function, you can remotely operate the device, when there is a problem, you can also remotely solve the problem, when The Android system itself, there is no such function, and, as an industrial Android system, the security of remote desktops must also be considered, if you have such a need, it just so happens that the Advantech Industrial Android system has a built-in Android Agent, Android Agent /b22>This remote desktop feature is integrated.

You can see the Remote Assistance option on the main interface of the Android Agent App, which is exactly what our remote desktop features are, as shown below:

<img width="447" alt="image" src="https://user-images.githubusercontent.com/20899121/158551669-189ff197-2097-4d8a-97e2-06b8fc8437ed.png">

Once you're on the feature page, you'll see a Switch switch that lets you turn on the remote desktop feature.

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158551711-0858a69e-0079-43f2-8e58-7dbdab0f6a21.png">

When you open Switch, you'll see a Message for Address and Password. Address is the address that the remote client needs to access when connecting to your device, password is a random password, when you access the device through the client, you need to provide this password, which also ensures the security of the device.

<img width="455" alt="image" src="https://user-images.githubusercontent.com/20899121/158551783-c8e0a7b5-0b7a-4b76-a5d7-b1d148647dbd.png">

After turning on the remote assistance function on the device side above, you can access the device through the VNC client on any remote device (our remote desktop function is based on the standard VNC protocol), of course, the VNC client program needs to be in the same network as the device. There are many kinds of VNC client programs, and we recommend using the VNC Viewer. Enter the address provided on the device side of the VNC Viewer page below.

<img width="438" alt="image" src="https://user-images.githubusercontent.com/20899121/158551819-23f654d8-2107-4cd4-a4c7-8e7934eb3cdc.png">

Click Enter, you can see the following screen, please enter the password information prompted by the device in the input box.

<img width="366" alt="image" src="https://user-images.githubusercontent.com/20899121/158551865-ac0108bb-adf8-4b6b-b5b2-b1490fbe939d.png">

Finally, click the OK button and you will be able to see the screen of the remote device and operate it.

<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158551923-8371b513-ccc4-43a4-884e-e4b7a301eb3b.png">

If you need cross-network VNC remote desktop, it is recommended to use our AppHub remote device management solution, in which a web-based remote desktop solution is provided, on the remote device, as long as it is through the browser, you can remotely access the Android system, please refer to Chapter 4 for details.

## 3.5 Screen Anomaly Detection
In life, we often see a lot of unattended advertising machines that dynamically play animations. But have you ever encountered this kind of problem, that is, the advertising machine crashed or the advertising screen was stuck. Device managers can not stare at each device in real time to determine whether the advertising machine is working properly, whether the video advertisement is still playing normally in real time, so it will be difficult to find immediately after the problem occurs, even if someone reports the fault, it is difficult to solve the problem at the first time, and usually needs to run to the phenomenon to deal with. But if the device has our screen anomaly detection app installed, it is easy to find this kind of problem, and combined with The AppHub feature, the problem can be solved remotely.

Our screen anomaly detection application can crawl the device screen and then make an algorithmic comparison to discern whether the video played by the device is still playing normally. If the playback abnormality is found, the abnormal information will be reported to the AppHub Server or the AppHub mobile application, so that the staff can easily get the event of the abnormal playback of the device animation at the first time, and then the cause of the problem can be viewed remotely through the AppHub Server, and the problem can be solved remotely.

The screen anomaly detection solution opens up an integrated interface and can also be integrated with the customer's solution. Implement screen anomaly detection in customer scenarios.

For AppHub remote device management, please refer to Section 4.

## 3.6 Serial Port Test Tools
In industrial equipment, it is often inseparable from the serial port, and the industrial products we see will also include the serial port interface. In the Windows/Linux system, there will be many very useful serial port tools to facilitate us to use the serial port of the device. But we rarely encounter such apps in Android systems, so it will be very inconvenient to use the serial port of Android devices. In response to this problem, we have developed a serial port tool that can run under the Android system to facilitate customers to apply and test the serial port of Android devices.

The tool is divided into two working modes, one is the general serial communication mode, and the other is the Loopback self-test mode, which is selected in the APP UI. Here is the main interface of the app:

<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158552075-d97ca61f-3c79-4f9f-b162-149d0fafb677.png">

Users can select the serial port node they want to control in the COM Port column, select the baud rate when sending and receiving data in the Baud Rate column, and then select the working mode of the app through Common and Loopback in the radio box. The current screen is the Common working mode, which mainly communicates with the user serial port. In this working mode, the user needs to connect the serial port of the device with the serial port of other devices, and the device has the same baud rate, and then click the Open button to open the serial port and establish a connection with the serial port of the other device. Then you can receive the data sent by the other party's serial port in the Recover Windows window. And you can also write down the data you need to send in the Send Windows window and then send the data to each other through the serial port by clicking the Send button. If you need to rewrite the data, tapping the Clean button can clear the contents of Send Windows.

The following picture is the LoopBack working mode, which is mainly used to self-test the serial port of the current device to detect whether the serial port function of the current device is normal. In this working mode, the serial port that needs to be tested needs to be connected to LoopBack (that is, the Rx and Tx of the device serial port are connected first). Then select COM Port and Baud Rate, then click the Open button to open the serial port, and finally click the Start Loopback Test button to start the test. The number of data pieces sent, bytes of received data, bytes of lost data, and bytes of corrupted data are displayed. If the counts of Lost Bytes and Corrupted Bytes are not zero, there is a problem with the incoming and outgoing data.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552150-e005b1de-c744-4c95-8261-7f05d82e4952.png">

## 3.7 Device Anomaly Detection Tool
At the application site, one-click detection of CPU load, memory usage, network, peripherals, Apps and other system status information can help guests quickly locate problems, and at the same time, you can export the detection logs and send them to professionals for analysis.

From the following figure, you can quickly understand the system detection results, and the right side shows a red color to indicate that there is a problem with the detection:

<img width="457" alt="image" src="https://user-images.githubusercontent.com/20899121/158552214-bb4ecc09-e593-4261-8b75-f60f73f32f49.png">

For the system option, click to view system details such as current CPU load, memory usage, and some system system information such as system version.

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552245-672d3fed-18ca-49ca-b9dd-a05469f05166.png">

Regarding network information, the basic situation of the network can be displayed, including IP address, MAC address, connection status and so on.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552296-9e352f52-dc7f-4543-b2fb-7811005305c2.png">

Regarding the detection of peripherals peripherals, it is possible to detect the relevant connection of USB peripherals.

<img width="457" alt="image" src="https://user-images.githubusercontent.com/20899121/158552377-51ee71e1-de52-4f03-a230-afed8a9df3b6.png">

On the App page, you can detect the current operation of each APP, CPU and memory occupancy and other information.

<img width="457" alt="image" src="https://user-images.githubusercontent.com/20899121/158552377-51ee71e1-de52-4f03-a230-afed8a9df3b6.png">

The anomaly detection tool also provides the setting of detection rules, and after setting the detection rules, if there is an abnormality, there will be a warning message:

The detection rules for CPU, memory, network, etc. are set as follows:
<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552442-123016e8-eee6-4f2d-a4ff-06731ebc26f0.png">

Peripherals, App application detection rules set as shown below, you can set the USB peripherals and App applications that need to be monitored, when the peripherals are disconnected or the APP is stopped, an alarm message will occur.

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158552510-6b2fd24c-5bce-4a77-b275-09aab1fe3a7f.png">

The follow-up will continue to improve, upload abnormal events and logs to FTP, or send emails to the administrator mailbox, etc.

# 4. Android device management and cloud-side collaboration solution - AppHub
Industrial Android systems and mobile phones and other consumer electronics products are different, in today's Internet of Things, it is usually a lot of devices and cloud solutions, functions composed of overall solutions. All remote device management, OTA, data on the cloud and other solutions, there are more needs, next, we introduce android device cloud-side collaboration related solutions AppHub, but here to explain in particular, the cloud solution is not free, is required to charge, through the Advantech Marketplace /b30>Make a purchase.

## 4.1 Android Remote Device Management System AppHub
Advantech offers WISE-IoTSuite/AppHub (hereinafter referred to as AppHub) remote device and system management solutions, supporting remote management of Windows, Linux and Android systems. id. just android.

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158552659-e6343795-1bcd-409e-b6d9-9c1988ef6646.png">

For Android devices, AppHub can help customers remotely manage Android devices, improve O&M efficiency, improve productivity, and allow you to remotely manage and configure Android devices in one stop. For details, please refer to the WISE-IoTSuite/AppHub documentation, which mainly has the following functions:

* Cloud on zero-touch devices
    -   Scan the code to register
    -   Import profile and connection information

* Support device grouping and batch operation
    -   Device grouping
    -   Batch setup, control, OTA

* Remote application management and OTA
    -   The application is opened and closed remotely
    -   Application blacklist and whitelist settings
    -   Applications are remotely disabled and enabled
    -   Applications are remotely installed, uninstalled, upgraded

* Remote Android system upgrade
    -   Remote upgrade of The Android system
    -   Real-time monitoring of remote device status
    -   Remote monitoring of CPU, memory, hard disk, battery, etc. status
    -   Remote monitoring of the running status of the application
    -   Remote monitoring of USB peripheral status
    -   Remote device parameter setting
    -   Remotely timed shutdown and restart
    -   The Dashboard monitors the overall device status

* Abnormal alarm and positioning
    -   Software and hardware status exception alarm
    -   The mobile phone receives the alarm message
    -   The alarm threshold is self-set
    -   Anomaly auto-locate
    -   Syslog crawling remotely

* Kiosk mode setting
    -   Set the app to run automatically in full screen at boot
    -   The browser runs in Kiosk mode and visits the settings page
    -   Exit mode password protected

* Enterprise-level secure remote setting
    -   Password rule settings, lock screen security settings
    -   Disable USB devices, cameras
    -   Suppress screenshots
    -   Block external data transfer
    -   WIFI whitelisting and password management
    -   Disable uninstallation, install apps

* Web-based remote desktop
    -   The remote desktop directly controls the device
    -   Support intranet penetration access

* Map-based device location
    -   Supports map display device location
    -   Supports location identification of the problem device in the map

AppHub management software, based on browser access, through the browser, you can achieve remote management of Android devices, its main interface is as follows:

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158569541-13150f19-9c59-4d06-9236-7bb2d57f33e7.png">

AppHub solutions can be purchased and activated online:
WISE-PaaS Industrial Cloud Deployment: WISE-PaaS public cloud official website
Customer private deployment: Advantech Industrial Cloud Marketplace
AppHub also provides secondary development support, and there are currently a number of Advantech internal teams, based on AppHub, in the secondary development of remote device management solutions suitable for specific scenarios, or with their own team's SRP solutions for integration.

AppHub is a device management solution developed by the Advantech WISE-Core team, and the Advantech EIOT, SIOT business group, also has developed DeviceOn device management solutions, which also support Android device management AppHub has its own characteristics, there is a need, you can also further understand the relevant PM, I will not go into detail here.

4.2 Android App Store scenario AppHub Repo
Advantech offers THE WISE-IoTSuite/AppHub Repo (appHub Repo) proprietary application repository solution that manages various packages for Windows, Linux and Android platforms.

AppHub Repo can be used as an Android software app store, administrators can upload apps through the background management interface, OS update packages, etc. to the software app store. The Store can store and version the software. The upload operation is simply described as follows:

<img width="454" alt="image" src="https://user-images.githubusercontent.com/20899121/158569754-e2060691-5927-406c-b836-6613c040c0dc.png">

In this management background, you can realize the upload, download, and display of Android applications. For detailed usage, please refer to the AppHub User Manual.

At the same time, AppHub Repo also provides AN API to facilitate third-party integration, through which you can query the software and its version information in the app store, and you can also download and other operations.

At the same time, based on AppHub Repo, we have developed corresponding app store clients, remote OTA solutions and other solutions, so through Advantech's app store solutions, we can:

* On the device side, there is also client software that provides an app store, and through the client software, software updates and installations can be carried out on the device side.

* Combined with AppHub Manager management, remote application push and OTA update updates can be carried out, and batch operations can be supported.

* Combined with security policy settings, AppHub Repo can be used as the only software installation source for the device, making the device more secure.

* AppHub Repo can also be used as a publishing platform for Android software products, new applications can be released to the platform, image can be published to the platform, customers can subscribe to the corresponding products, when uploading new versions, customers can automatically receive update notifications.

AppHub Repo also provides customized support.

## 4.3 Open architecture for data migration and cloud-side collaboration
Based on WISE-IoTSuite/AppHub, Advantech has developed a cloud-side collaborative data path and opened a secondary open interface, which can quickly communicate android system-to-cloud solutions through appHub's open plug-in mechanism and cloud API. According to the business logic, quickly develop plug-ins, realize data to the cloud, AppHub cloud open Restful API, customer cloud program can quickly dock cloud data, to achieve data collection, analysis, and can reverse control of the device.

At present, this part of the function is still in development and testing, and it is expected that the trial version will be released in 2022 Q1 and the official version will be released in 2022 Q2.

# 5. Success Stories
Advantech's industrial Android solutions have been widely used in various industrial scenarios such as smart retail, smart medical, in-vehicle, and industrial HMI. Here are a few of these use cases:

## 5.1 Remote management of bedside tablets in hospital wards

<img width="445" alt="image" src="https://user-images.githubusercontent.com/20899121/158569920-33401083-746f-423a-86b1-691e4a2ec052.png">

<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158569932-d7b57ebf-4645-4c55-bad8-370e9f3d79b4.png">

## 5.2 Digital advertising device management and remote push
<img width="456" alt="image" src="https://user-images.githubusercontent.com/20899121/158570015-5d835adc-e696-443e-bb03-e365170d0f10.png">

<img width="453" alt="image" src="https://user-images.githubusercontent.com/20899121/158570031-b23b2815-c59b-440e-8a2f-f60d04794366.png">

# 6. Create a leading solution for Advantech Industrial Android
Based on the above technical solutions, Advantech has an open and altruistic attitude, and hopes to work with partners to promote the development of Android and the application of various industries through the co-creation model, so that Advantech Industrial Android solutions will become the leading solution for Android in the industrial world. We also provide customized services, but need to be evaluated according to customer needs first.

If you have any related needs, or want to know more about Advantech's Android solutions, please feel free to contact us:

Email：jianfeng.dai@advantech.com.cn
