**N.B.:** 

- EMG pad enumeration has been established by Thalmic Lab, please see image below, or visit the flowing page: [https://developer.thalmic.com/forums/topic/255/](https://developer.thalmic.com/forums/topic/255/).***

![EMG pad enumumeration](http://i59.tinypic.com/1zyez3r.jpg "EMG pad enumumeration")

- Some of the Velocity and OSC values might change after the range adjustment made through the UI.

##Midi Routing##

Midi port can be changed through the user interface once you have built the application.

In the table below you can find the correspondence between cc value and Myo parameters.

| cc value | Velocity | Myo parameter        |
| :---:    | :---:    | :---:                |
| 1        | 0-127    | Yaw                  |
| 2        | 0-127    | Pitch                |
| 3        | 0-127    | Roll                 |
| 4        | 0-127    | Acc X                |
| 5        | 0-127    | Acc Y                |
| 6        | 0-127    | Acc Z                |
| 7        | 0-127    | Gyro X               |
| 8        | 0-127    | Gyro Y               |
| 9        | 0-127    | Gyro Z               |
| 10       | 0-127    | EMG average          |
| 11       | 0-127    | EMG pad 1            |
| 12       | 0-127    | EMG pad 2            |
| 13       | 0-127    | EMG pad 3            |
| 14       | 0-127    | EMG pad 4            |
| 15       | 0-127    | EMG pad 5            |
| 16       | 0-127    | EMG pad 6            |
| 17       | 0-127    | EMG pad 7            |
| 18       | 0-127    | EMG pad 8            |
| 20       | 0        | Pose: Unknown        |
| 20       | 21       | Pose: Fist           |
| 20       | 42       | Pose: Fingers Spread |
| 20       | 64       | Pose: Wave In        |
| 20       | 85       | Pose: Wave Out       |
| 20       | 106      | Pose: Double Tap     |
| 20       | 127      | Pose: REST           |

##OSC routing ##

OSC port can be changed through the sketch *osc.pde* and editing the following code line:
                                  
`myRemoteLocation = new NetAddress("127.0.0.1",5432); // IP address and Port`

Help:
`myRemoteLocation = new NetAddress("Address**",Port); // IP address and Port`

| OSC tag      | Value                  | Myo parameter                |
| :---:        | :---:                  | :---:                        |
| /orientation | 0-1, 0-1, 0-1          | Yaw, Pitch, Roll             |
| /acc         | 0-1000, 0-1000, 0-1000 | Acc X, Acc Y, Acc Z          |
| /gyro        | 0-2PI, 0-2PI, 0-2PI    | Gyro X, Gyro Y, Gyro Z       |
| /emgAvg      | 0-1                    | EMG average                  |
| /emg         | 0-1, 0-1, 0-1, ... 0-1 | EMG 1, EMG 2, EMG 3 ... EMG 8|
| /pose        | `UNCKNOWN`, 0          | Pose: Unknown                |
| /pose        | `FIST`, 1              |  Pose: Fist                  |
| /pose        | `FINGERS_SPREAD`, 2    | Pose: Fingers Spread         |
| /pose        | `WAVE_IN`, 3           | Pose: Wave In                |
| /pose        | `WAVE_OUT`, 4          | Pose: Wave Out               |
| /pose        | `DOUBLE_TAP`, 5        | Pose: Double Tap             |
| /pose        | `REST`, 6              | Pose: Rest                   |