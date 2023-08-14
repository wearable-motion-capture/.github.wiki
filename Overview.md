# Modules

Our wearable motion capture system is composed of modules. Each of these modules is one repository in this GitHub Organization.

* [Sensor-stream-apps](https://github.com/wearable-motion-capture/sensor-stream-apps) provides the apps to stream sensor readings from wearable devices to a remote machine.
* [Arm-pose-estimation](https://github.com/wearable-motion-capture/arm-pose-estimation) opens sockets to receive streamed data from wearable devices and processes them into arm posture estimations.
* [Arm-pose-visualization](https://github.com/wearable-motion-capture/arm-pose-visualization) visualizes arm posture estimations in real time using a 3D avatar.

# Pipeline

The figure below summarizes the data stream from smart devices to visualization. The individual components are connected through UDP streams, but Arm Pose Estimation and Arm Pose Visualization can run on the same machine. The UDP streaming from smart devices to the Arm Pose Estimation requires a local WiFi connection.

![wearable mocap system overview](https://github.com/wearable-motion-capture/.github/blob/main/profile/httpdocs/modules.png)
