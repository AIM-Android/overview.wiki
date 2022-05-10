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
	    <td rowspan="5">Device Setup Features</td>
	    <td>Download management app from Google Play</td>
	    <td>√</td>
  	    <td>Download the EMM's management app from Google Play. Open the app and follow the enrollment instructions.</td> 
	</tr>
	<tr>
	    <td>Enter a token in the setup wizard</td>
	    <td>√</td>
	    <td>Enter a token provided by your EMM in a device's setup wizard.</td>
	</tr>
	<tr>
	    <td>Transfer setup details via QR code</td>
	    <td>√</td>
	    <td>Scan a QR code provided by the EMM to enroll a device from a device's setup wizard.</td>
	</tr>
	<tr>
	    <td>Preconfigure devices with advanced zero-touch enrollment</td>
	    <td>+</td>
	    <td>Preconfigure devices using the Zero-touch enrollment portal. Advanced options allow you to pre-populate all registration details and ensure that enrollment is limited to specific accounts or domains.</td>
	</tr>
	<tr>
	    <td>Configure a company-owned device with a work profile</td>
	    <td>√</td>
	    <td>Enroll a company-owned device with a work profile allowing for enhanced control of the device while guaranteeing privacy and enabling personal usage.</td>
	</tr>
	<tr >
	    <td rowspan="6">Device Security Features</td>
	    <td>Set lock screen restrictions</td>
	    <td>√</td>
  	    <td>Set the type of passcode (e.g. PIN/pattern/password) required to unlock a device and/or work profile (if applicable).</td> 
	</tr>
	<tr >
	    <td>Set lock screen restrictions for work profiles</td>
	    <td>√</td>
  	    <td>Set the type of passcode (e.g. PIN/pattern/password) required to unlock a work profile.</td> 
	</tr>
	<tr >
	    <td>Configure Smart Lock settings</td>
	    <td>√</td>
  	    <td>Enable or disable specific Smart Lock methods, such as trusted bluetooth devices, face recognition, or voice recognition.</td> 
	</tr>
	<tr >
	    <td> Wipe and lock work data</td>
	    <td>√</td>
  	    <td>Remotely lock and wipe work data and apps.</td> 
	</tr>
	<tr >
	    <td> Disable debugging</td>
	    <td>√</td>
  	    <td>Access to debugging mode and other features in Developer Options > Debugging is disabled by default.</td> 
	</tr>
	<tr >
	    <td>Disable app installs from locations other than Google Play</td>
	    <td>+</td>
  	    <td>App installations from locations other than Google Play and OEM-approved sources are disabled by default.</td> 
	</tr>
	<tr >
	    <td>Advantech private Appstore app management Features (benchmarking Google Play)</td>
	    <td>Download management app from Google Play</td>
	    <td>√</td>
  	    <td>Download the EMM's management app from Google Play. Open the app and follow the enrollment instructions.</td> 
	</tr>
	<tr >
	    <td rowspan="12">Device Management Features</td>
	    <td>Set policies for permission requests</td>
	    <td>√</td>
  	    <td>Set the default response (prompt, allow, or deny) to runtime permissions requested by work apps.</td> 
	</tr>
	<tr >
	    <td>Manage specific permission requests</td>
	    <td>√</td>
  	    <td>Set the default responses to specific runtime permission requests from any work apps.</td> 
	</tr>
	<tr >
	    <td>Remotely configure WiFi settings</td>
	    <td>√</td>
  	    <td>Remotely deploy WiFi login details, including SSID and password, to a device.</td> 
	</tr>
	<tr >
	    <td>Remotely configure certificate authenticated WiFi</td>
	    <td>√</td>
  	    <td>Remotely deploy WiFi settings to a device that include identity, certificates for client authorization, and CA certificates.</td> 
	</tr>
	<tr >
	    <td>Block users from modifying WiFi settings</td>
	    <td>√</td>
  	    <td>Prevent users from creating new WiFi configurations or modifying existing corporate configurations.</td> 
	</tr>
	<tr >
	    <td>Block users from uninstalling work apps</td>
	    <td>√</td>
  	    <td>Prevent users from uninstalling work apps or modifying work apps through Settings.</td> 
	</tr>
	<tr >
	    <td>Block screen captures</td>
	    <td>√</td>
  	    <td>Prevent users from taking screenshots when using work apps.</td> 
	</tr>
	<tr >
	    <td>Disable cameras for work apps</td>
	    <td>√</td>
  	    <td>Prevent work apps from using device cameras.</td> 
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
	    <td>√</td>
  	    <td>Control granular dedicated device features, including disabling the device status bar, lock screen, and phone activity alerts (e.g. incoming calls, ongoing calls).</td> 
	</tr>
	<tr >
	    <td rowspan="7">Device Usability Features</td>
	    <td>Customize device setup UX</td>
	    <td>√</td>
  	    <td>Set the color, logo, and terms and conditions displayed during device or work profile setup</td> 
	</tr>
	<tr >
	    <td>Add corporate branding to devices</td>
	    <td>√</td>
  	    <td>Customize a device (e.g. wallpaper, primary user icon) with corporate branding.</td> 
	</tr>
	<tr >
	    <td> Lock apps to dedicated device screens</td>
	    <td>√</td>
  	    <td>Lock an app (or apps) to the screen of a dedicated device, and ensure that users can't exit the app.</td> 
	</tr>
	<tr >
	    <td>Set default apps for specific activities</td>
	    <td>√</td>
  	    <td>Set the default app for specific activities. For example, choose the default browser for opening web links.</td> 
	</tr>
	<tr >
	    <td>Retrieve device MAC addresses</td>
	    <td>√</td>
  	    <td>Remotely retrieve device MAC addresses.</td> 
	</tr>
	<tr >
	    <td>Customize dedicated devices screens</td>
	    <td>√</td>
  	    <td>Prevent system updates from installing on a device during specified freeze periods.</td> 
	</tr>
	<tr >
	    <td>Freeze system updates</td>
	    <td>√</td>
  	    <td>Control whether system features such as the home button, status bar, and notifications are shown when a dedicated device is locked to a single app or set of apps.</td> 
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
