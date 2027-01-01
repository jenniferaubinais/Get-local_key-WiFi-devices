
# Get local_key for your WiFi thermometer devices
------------------------------------------------------
Some good links :
- https://github.com/adrianjagielak/homebridge-tuya-plus/blob/main/wiki/Get-Local-Keys-for-Your-Devices.md
- https://github.com/F1chter/LynkTuyaLocal
- https://github.com/sjhorn/tinytuya-python
------------------------------------------------------
### Communication between a ESP32 and your devices
![Schéma Complet](https://raw.githubusercontent.com/jenniferaubinais/Get-local_key-WiFi-devices/refs/heads/main/Images/Devices/Complet.png)

------------------------------------------------------
## 1 - Install Tuya Smart App ![41](https://raw.githubusercontent.com/jenniferaubinais/Get-local_key-WiFi-devices/refs/heads/main/Images/Tuya_logo.png)
[link to iOS App](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://apps.apple.com/fr/app/tuya-smart-life-smart-living/id1034649547&ved=2ahUKEwiar_rRveaYAxWaSKQEHcyON0cQFnoECBAQAQ&usg=AOvVaw3796loeV6ogU3WJqpNKscX)

------------------------------------------------------
## 2 - Create your account  ![41](https://raw.githubusercontent.com/jenniferaubinais/Get-local_key-WiFi-devices/refs/heads/main/Images/Tuya_logo.png)
<img src="Images/Tuya_iOS/Create_Account.png" alt="Description" width="190">
------------------------------------------------------
## 3 - Add devices to the Tuya Smart App
* Add Device
<img src="Images/Tuya_iOS/Tuya_add_device.png" alt="Description" width="190">
* Waiting device found
* Yep, the device is present
<img src="Images/Tuya_iOS/Tuya_Recherche.png" alt="Description" width="190">   <img src="images/Tuya_app.png" alt="Description" width="200">

------------------------------------------------------
## 4 - Sign up for an IoT Tuya web account
Go to https://iot.tuya.com and click Sign Up
<img src="Images/Tuya_IoT/IoT_Tuya.png" alt="Description" width="200">
------------------------------------------------------
## 5 - Upgrade to Free Edition
* Click this link
<img src="Images/Tuya_IoT/Tuya_Cloud_Upgrade.png" alt="Description" width="200">
* On the sidebar click cloud, then projects
* Click Free Trial under TRIAL EDITION



* Click Buy now in the new tab



* Close the Tuya Value Added Service tab/popup
* In the Tuya IoT Platform tab, click Subscribed to be taken back to Cloud -> Projects
* Click create



* Make sure you pick smart home PAAS and the correct region, this affects whether you will be able to access your devices in the following steps. Click create



* Click Authorize for the recommended APIs


------------------------------------------------------
## 5 - Create Cloud Project
* Select Cloud / Cloud Project / Project Management
<img src="Images/Tuya_IoT/Tuya_Cloud_Project.png" alt="Description" width="200">

* Fill in your informations. Choose the good "Data Center"
<img src="Images/Tuya_IoT/Tuya_Create_Cloud_Project-1.png" alt="Description" width="400">

* The result
<img src="Images/Tuya_IoT/Tuya_Create_Cloud_Project-2.png" alt="Description" width="600">
------------------------------------------------------
## 6 - Link devices registered in Tuya app to the IoT site
* From your project, click the link devices tab, then Link devices by App Account, then Add App Account



* In the Tuya Smart app, click me at the bottom, then the scan button, then scan your QR code



* Confirm the sign in

## 7 - Get the keys for your devices
* Go to the device list tab
* Copy the device ID for your device



* In the sidebar, hover over "Cloud" and click on "API Explorer"



* In the sidebar, search for "get device information" endpoint and click on the highlighted option. (It should be under "General Devices management" section. Note: there is also another endpoint called "Get _the_ device information" which will not work.)

* In the "device_id" text field, paste in the device ID you copied and click "Submit Request"

* In the "Response" section, there should be a property called `local_key` which is your local key.


<img src="Images/feu_artifice.png" alt="Description" width="600">
