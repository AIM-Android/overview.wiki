## [AppHub is Advantech EMM soltion](https://github.com/EdgeSolution/AppHub/blob/main/README.md) benchmarking [Google AER](https://androidenterprisepartners.withgoogle.com/glossary/emm/#)

![image](https://user-images.githubusercontent.com/20899121/167535128-768041a1-a376-43c4-8b6d-4ca95586ba9d.png)


Advantech AppHub solution allow organizations to manage their Android devices through a wide range of features. We providing comprehensive mobility management for a specific enterprise deployment, including BYOD, company-owned devices, and dedicated-use scenarios.

Apphub managed devices do not need to pass GMS and AER certification, so can be easily and quickly ported into diversified industrial devices. But at the same time, it cause that AppHub is impossible to use Google play, so we provide an Advantech private App Store (AppHub Repo) to replace Google play for App management, App deployment and OTA,etc.

## Advantech AER features for Android Management and secuirty setting
(We continue to add more features) 
<table>
	<tr>
	    <th>classification</th>
	    <th>Features</th>
	    <th>Supported Status<br>√:Supported<br>+:Developing<br>x:Unsupported</th>
  	    <th>Description</th>   
	</tr >
    <tr >
        <td rowspan="1">Device Setup Features</td>
        <td>Preset EMM application</td>
        <td>+</td>
        <td>The Advantech's EMM app will preset into system image, we don't need to download EMM app in setup wizard.</td> 
	</tr>	
	<tr >
	    <td rowspan="10">Device Security Features</td>
	    <td>Set lock screen restrictions</td>
	    <td>√</td>
  	    <td>Set the type of passcode (e.g. PIN/pattern/password) required to unlock a device and/or work profile (if applicable).</td> 
	</tr>
	<tr >
	    <td>Set advanced passcode restrictions</td>
	    <td>√</td>
  	    <td>Set passcode quality, length, complexity, and timeout requirements for each lock screen on a device.</td> 
	</tr>
	<tr >
	    <td>Configure Smart Lock settings</td>
	    <td>√</td>
  	    <td>Enable or disable specific Smart Lock methods, such as trusted bluetooth devices, face recognition, or voice recognition.</td> 
	</tr>
	<tr >
	    <td> Wipe and lock work data</td>
	    <td>+</td>
  	    <td>Remotely lock and wipe work data and apps.</td> 
	</tr>
	<tr >
	    <td> Disable debugging</td>
	    <td>√</td>
  	    <td>Access to debugging mode and other features in Developer Options > Debugging is disabled by default.</td> 
	</tr>
	<tr >
	    <td>Disable app installs from locations other than AppHub Repo</td>
	    <td>+</td>
  	    <td>App installations from locations other than AppHub Repo and OEM-approved sources are disabled by default.</td> 
	</tr>
    <tr >
        <td>Block users from escaping locked down devices</td>
        <td>+</td>
        <td>Block users from escaping locked down dedicated devices to enable other actions.</td> 
    </tr>
    <tr >
        <td>Check device integrity</td>
        <td>+</td>
        <td>Validate device integrity to help determine whether a device has been tampered with or otherwise modified. Set up automated rules (e.g. wipe corporate data) if validation fails.</td> 
    </tr>
    <tr >
        <td>Block external data transfers</td>
        <td>+</td>
        <td>Lock down hardware elements (e.g. NFC beam, external media, USB storage) to prevent users from sharing or transferring work data.</td> 
    </tr>
    <tr >
        <td>Access security logs</td>
        <td>+</td>
        <td>View and export security logs for a given device and time window.</td> 
    </tr>
	<tr >
	    <td rowspan="11">Device Management Features</td>
	    <td>Remotely configure WiFi settings</td>
	    <td>√</td>
  	    <td>Remotely deploy WiFi login details, including SSID and password, to a device.</td> 
	</tr>
	<tr >
	    <td>Remotely configure certificate authenticated WiFi</td>
	    <td>+</td>
  	    <td>Remotely deploy WiFi settings to a device that include identity, certificates for client authorization, and CA certificates.</td> 
	</tr>
	<tr >
	    <td>Block users from modifying WiFi settings</td>
	    <td>√</td>
  	    <td>Prevent users from creating new WiFi configurations or modifying existing corporate configurations.</td> 
	</tr>
	<tr >
	    <td>Block location sharing</td>
	    <td>√</td>
  	    <td>Prevent users from sharing location.</td> 
	</tr>
	<tr >
	    <td>Block users from uninstalling work apps</td>
	    <td>+</td>
  	    <td>Prevent users from uninstalling work apps or modifying work apps through Settings.</td> 
	</tr>
	<tr >
	    <td>Block screen captures</td>
	    <td>√</td>
  	    <td>Prevent users from taking screenshots when using work apps.</td> 
	</tr>
	<tr >
	    <td>Disable cameras</td>
	    <td>√</td>
  	    <td>Prevent the use of device cameras.</td> 
	</tr>
	<tr >
	    <td>Remotely reboot devices</td>
	    <td>√</td>
  	    <td>Remotely reboot a device.</td> 
	</tr>
	<tr >
	    <td>Manage system audio settings</td>
	    <td>√</td>
  	    <td>Control device audio features, including muting the device, preventing users from adjusting volume settings, and preventing users from unmuting the device microphone.</td> 
	</tr>
	<tr >
	    <td>Manage system clock settings</td>
	    <td>√</td>
  	    <td>Control device clock and timezone settings. Prevent users from modifying automatic device settings.</td> 
	</tr>
	<tr >
	    <td>Manage advanced dedicated device features</td>
	    <td>+</td>
  	    <td>Control granular dedicated device features, including disabling the device status bar, lock screen, and phone activity alerts (e.g. incoming calls, ongoing calls).</td> 
	</tr>
	<tr >
	    <td rowspan="5">Device Usability Features</td>
	    <td>Set custom lock screen messages</td>
	    <td>+</td>
  	    <td>Set a custom message to display on a device's lock screens.</td> 
	</tr>
	<tr >
	    <td> Lock apps to dedicated device screens</td>
	    <td>+</td>
  	    <td>Lock an app (or apps) to the screen of a dedicated device, and ensure that users can't exit the app.</td> 
	</tr>
	<tr >
	    <td>Set default apps for specific activities</td>
	    <td>×</td>
  	    <td>Set the default app for specific activities. For example, choose the default browser for opening web links.</td> 
	</tr>
	<tr >
	    <td>Retrieve device MAC addresses</td>
	    <td>√</td>
  	    <td>Remotely retrieve device MAC addresses.</td> 
	</tr>
	<tr >
	    <td>Customize dedicated devices screens</td>
	    <td>+</td>
  	    <td>Control whether system features such as the home button, status bar, and notifications are shown when a dedicated device is locked to a single app or set of apps.</td> 
	</tr>
    <tr >
	    <td rowspan="5">Advantech's private Appstore app management Features (benchmarking Google Play)</td>
	    <td>Managed AppHub Repo web console</td>
	    <td>√</td>
  	    <td>Use the AppHub Repo web console to view, delete, upload, download apps and system images.</td> 
	</tr>
    <tr >
	    <td>Managed AppHub Repo Store on devices </td>
	    <td>√</td>
  	    <td>Use the AppHub Repo Store app to install and update apps from AppHub Repo.</td> 
	</tr>
    <tr >
	    <td>Silently distribute apps by AppHub web console</td>
	    <td>√</td>
  	    <td>Install, update, and uninstall apps silently by AppHub web console which get apps from AppHub Repo.</td> 
	</tr>
    <tr >
	    <td>Silently update system images by AppHub web console</td>
	    <td>√</td>
  	    <td>Update system images silently by AppHub web console which get images from AppHub Repo.</td> 
	</tr>
    <tr >
        <td>Distribute any files by AppHub web console</td>
        <td>√</td>
        <td>Distribute any files by AppHub web console which get files from AppHub Repo.</td> 
    </tr>
</table>


## Configure AER Features remotely by AppHub

![image](https://user-images.githubusercontent.com/20899121/167576895-79c85a2b-e270-48b6-aa1c-b6bdf79f390a.png)

![image](https://user-images.githubusercontent.com/20899121/167576981-8abb3857-0412-48c0-871c-fc89cc5680f7.png)

## Configure AER  Features by mobile App
Scan QR code to config AER Feature
* Network-related settings

![image](https://user-images.githubusercontent.com/20899121/158547763-f15586d7-7e00-4329-8dce-2acf501e7bb2.png)

* System-related settings

![image](https://user-images.githubusercontent.com/20899121/158547813-fc713f1c-3144-4002-aeb5-ea0b6ce5fe31.png)

* Security-related settings

![image](https://user-images.githubusercontent.com/20899121/158547874-2cf13d0c-e448-4340-b2c3-3a672ac2e46c.png)
