## OSC Communication

MyoMapper sends OSC messages at the **port 5432**.

Unfortunately there is no GUI command yet, (I promised to myself to insert this feature in) however it is still possible to do it. All you need to do is:

Open the osc.pde file
`open <path>/<to>/MyoMapper/MyoMapper/osc.pde`

Editi the following code line:

`myRemoteLocation = new NetAddress("127.0.0.1",5432); // IP address and Port`

Save the osc.pde file
Build again MyoMapper. It is advisable to run it first from Processing using the top right corner button in order to check the OSC communication.

### OSC mapping

| Myo parameter            | OSC tag      |n. velues | range velue/s |
| :---:                    | :---:        | :---:    | :---:         |
| EMG 1, EMG 2, ..., EMG 8 | /emg         |8         | -128 - 127    |
| EMG MAV (See note below) | /emgMav      |1         | 0. - 1.       |
| Yaw, Pitch, Roll         | /orientation |3         | 0. - 1.       |
| Acc X, Y, Z              | /acc         |3         | 0 - 1000      |
| Gyro X, Y, Z             | /gyro        |3         | 0. - 2PI      |
| Pose                     | /pose        |2         | "pose", 1 - 6 |

#### EMG MAV
In MyoMapper the EMG's mean absolute value (MAV) is calculated through the following formula from [(Arief et al. 2015)](http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=7380805&tag=1).

![MAV (Arief et al. 2015)](https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MAV.png)


## MIDI Communication

The **MIDI port** can be changed through the user interface once you have built the application.

In order to change **MIDI channel** to which send MIDI data it is easily doable through the GUI.

To change **cc value** of the single Myo value, you need to open the relative pde file and edit the parameters of the functions which send MIDI data.

Eg.

To change cc values of Myo acceleration values you have to open the `myoAcceleration.pde` file

`open <path>/<to>/MyoMapper/MyoMapper/myoAcceleration.pde`

and then edit the function to send MIDI data at the line 19.


                            |MIDI ch| cc | value  |
                            |       |    |        |
    myBus.sendControllerChange(chMIDI, 4, rollMIDI);
    myBus.sendControllerChange(chMIDI, 5, pitchMIDI);
    myBus.sendControllerChange(chMIDI, 6, yawMIDI);



                              |MIDI ch| cc | value  |
                              |       |    |        |
     myBus.sendControllerChange(chMIDI, 4, rollMIDI);
     myBus.sendControllerChange(chMIDI, 5, pitchMIDI);
     myBus.sendControllerChange(chMIDI, 6, yawMIDI);

### MIDI mapping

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

---

**N.B.:**

- EMG pad enumeration has been established by Thalmic Lab, please see image below, or visit the flowing page: [https://developer.thalmic.com/forums/topic/255/](https://developer.thalmic.com/forums/topic/255/).***

![EMG pad enumumeration](http://i59.tinypic.com/1zyez3r.jpg "EMG pad enumumeration")

Source immage: Arief, Z., Sulistijono, I. A., & Ardiansyah, R. A. (2015, September). *Comparison of five time series EMG features extractions using Myo Armband.* In Electronics Symposium (IES), 2015 International (pp. 11-14). IEEE. Chicago.