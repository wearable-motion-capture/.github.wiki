# Introduction

You can find the sensor stream apps in the [sensor-stream-apps repository](https://github.com/wearable-motion-capture/sensor-stream-apps).

The repository contains two apps for smart devices. One Android app for smartphones and one Wear OS app for smartwatches.
Together with [arm-pose-estimation](https://github.com/wearable-motion-capture/arm-pose-estimation),
these apps enable data transfer from smart devices to a remote system through UDP streams via a local network.

The apps are at least compatible with Android 11.0 (Watch App) and Android 10.0 (Phone App).
They have been tested on:

| Watch App                                    | Phone App                  |
|----------------------------------------------|----------------------------|
| Samsung Galaxy Watch 5 (SM-R900 and SM-R910) | Samsung Galaxy A23 5G      |  
| Fossil Gen 6 Smartwatch (DW13F2)             | OnePlus Nord N100 (BE2011) |
|                                              | TCL 40xl (T608M)           |


# Setup

We have not deployed our apps to the Google Play Store yet. Therefore, for now, you will have to install the apps manually by switching your device to developer mode. This includes [installing Android Studio](https://developer.android.com/studio), connecting the smartwatch or smartphone to it, and building our app to transfer it to the respective devices. 

Begin by installing android studio following [these](https://developer.android.com/studio/install#linux) instructions. Once downloaded, the on-screen instructions and prompts will guide you to completely install the app. 

Then, clone [this](https://github.com/wearable-motion-capture/sensor-stream-apps.git) repository to download our app and open it in android studio. You can achieve this task by following the prompts displayed in android studio as:

> Click Open → Navigate to folder containing the repo → Select Open

_Note: This is a one time process required to get the apps up and running. This process is only required to be repeated if there is any change in the source code of the applications. Changes in source code of other repositories do not require you to repeat this process. In future, once the app is hosted on the PlayStore, the following steps may not be necessary._

## Smartwatch App

Connect the smartwatch to the same local wifi which your computer with android studio is connected to. 

To activate the developer mode on the smartwatch, follow these steps: 

> Settings → About watch → Software info → Tap software version / build number 9 times

A popup will show that developer mode has been activated.

Then, go back to the settings overview, and check out the new **Developer options**. Enable **wireless debugging** and select **pair new device** (on smartwatch) by following the instruction shared on Android Studio for **Pair Devices Using Wi-Fi** inside the **Device Manager**. Follow the instructions to pair with a code. If successful, the smartwatch will show up in the **physical devices** tab. 

If your smartwatch allows for this, you can alternatively plug in the smartwatch to your computer via the charging cable. Select **Physical** inside the **Device Manager** and choose your device. 
_Note: Ensure debugging options are enabled. _

Now, in android studio, make sure the following 2 selections have been made. First, make sure **watch** is selected, next to the hammer (make project) icon. 

![watch app select](https://raw.githubusercontent.com/wearable-motion-capture/.github/main/profile/httpdocs/watch_setup/select.png)

Second, select the smartwatch model/name from the top dropdown menu. This menu is on the right of the previous menu selected and next to the run icon (represented as a green arrow/triangle). Now, click the run icon to build and install the app. After a minute or so, the app should start itself on the watch. 

![watch device select](https://raw.githubusercontent.com/wearable-motion-capture/.github/main/profile/httpdocs/watch_setup/install.png)

Once completed, the app is installed on the watch and you will be able to start it from the **app overview** without building it anew. It is the icon at the very bottom with the green android head.

Ensure all prompted permissions are granted once you open the app for the first time. This is especially important in smooth functioning of the app.

## Smartphone App

Connect the smartphone using a wired connection to the computer with android studio. 

To activate the developer mode on the smartphone, follow these steps: 
> Settings → About device → Software information → Tap “Build number” field 7 times

A popup will show that developer mode has been activated. For reference, you may visit this [website](https://www.samsung.com/uk/support/mobile-devices/how-do-i-turn-on-the-developer-options-menu-on-my-samsung-galaxy-device/) for a pictorial tutorial or more information.

Go back to the settings overview, and check out the new **Developer Options** entry. Enable **USB debugging**. 

In android studio, open the **Device Manager**, click on **Physical**, and select your smartphone. If successful, the smartphone will show up in the **Physical Devices** tab. 

![phone device manager](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/phone_setup/device.png)

Now, in android studio, make sure the following 2 selections have been made. First, make sure **phone** is selected, next to the hammer (make project) icon. 

![select phone app](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/phone_setup/phone_app_select.png)

Second, select the smartphone model/name from the top dropdown menu. This menu is on the left of the green arrow/triangle). Now, click the run icon. Once done, the app should show on the homescreen or the app drawer (based on your settings). 

![phone model select](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/phone_setup/phone_device_select.png)

Ensure all prompted permissions are granted once you open the app for the first time. This is especially important in smooth functioning of the app.


***


# Use The Apps

This section informs you about how to use the installed apps and how to troubleshoot. 

## Smartwatch App

### Mode Selection

After launching the watch app, it will prompt you to select one of the two modes (**WatchOnly** or **+PhoneUpperArm**). 

* **WatchOnly Mode** uses only smartwatch data to estimate arm poses. Only select the WatchOnly mode, if no phone is connected. In WatchOnly mode, also make sure it is connected to the local WiFi. If the watch is still connected to a phone via Bluetooth, the watch might show that it is streaming data, but the data does not arrive on the remote machine.The WatchOnly mode is designed to work with only the left arm for now. 

* **+PhoneUarm Mode** the smartwatch needs to be connected to a smartphone. The watch will then stream its data to the phone, and the phone adds its own IMU data and broadcasts it to the connected computer via WiFi. For more instructions see the details in the Phone App section.

### Calibration

Once the mode is selected, please calibrate the app by pressing **Recalibrate**. It’s a two-step process demonstrated below: 

1. When you press start, hold the watch in front of your chest at a 90 degree angle (ref to figure labeled 1). Wait until the watch vibrates

2. Now stretch the arm forward, perpendicular to the hip. Make sure you hold the watch level. The watch stops vibrating once you found the right position (ref to figure labeled 2). In **+PhoneUarm Mode**, please remain in this position for just a bit longer until the phone finished calibrating and the watch vibrated a final time.

![calibration steps](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/calibration.png)

_Note: If the watch keeps vibrating, it is to indicate that your watch face/wrist is not perpendicular and/or not level (directly facing upwards)._

For now, we assume a fixed body orientation. So, if you want to use the watch while facing into another direction, just press **Recalibrate** after turning changing your body orientation.

_Note: During visualization, one can easily get excited and not concentrate on keeping body pose consistent (precisely shoulder position and orientation). This may affect the performance of estimations._

## Phone App

The smartphone app becomes relevant when you selected the +PhoneUarm mode on your watch. Make sure the watch is connected to the smartphone via Bluetooth. The watch will then stream its data to the phone, and the phone adds its own IMU data and broadcasts the combined data to the connected computer via WiFi. 

In the +PhoneUarm the smartphone needs to be strapped just below the shoulder, on the same arm’s triceps as your watch. With your arms straight down. 

After launching the app, you need to update the broadcast IP and hand mode (left or right) by pressing the Set **IP and Hand Mode button**. 

![phone app screenshot](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/phone_setup/phone_screenshot.jpg)

### Troubleshooting

In case things do not seem to be function well, here a few details you can check: 
* The connection tab at the top of the screen displays active connection with the smartwatch. If you see “Awaiting Watch App” even when the smartwatch app is active (and +PhoneUarm mode is selected), there may be a few possible issues:
* The watch may not be properly connected/paired with the phone
* The apps needs a restart
* The smartphone app and smartwatch app were downloaded to the system by different users (signatures). Therefore, ensure both the smartphone and smartwatch apps are installed by the same system and user in Android Studio.






