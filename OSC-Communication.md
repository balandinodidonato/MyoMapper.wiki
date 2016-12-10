Myo Mapper initially sends OSC messages to the port 5432 and receive messages at the port 5431, but it can be changed through the setting panel.

## Outgoing OSC messages

| OSC tag                          | Myo parameter                                           | Value Type                     | Range                     |
| :---:                            | :---:                                                   | :---:                          |:---:                      |
| `/myo+id/orientation/scaled`     | Yaw Scaled, Pitch Scaled, Roll Scaled                   | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/orientation/raw`        | Yaw, Pitch, Roll                                        | `float`, `float`, `float`      | `-PI, PI`, `-PI, PI`, `-PI, PI` |
| `/myo+id/orientation/wl`         | Yaw Scaled WfL, Pitch Scaled WfL, Roll Scaled WfL       | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`      |
| `/myo+id/acceleration/raw`       | Acc. x, Acc. y, Acc. z                                  | `float`, `float`, `float`      | `-16, 16`, `-16, 16`, `-16, 16` |
| `/myo+id/acceleration/rawWfL`    | Acc. x WfL, Acc. y WfL, Acc. z WfL                      | `float`, `float`, `float`      | `-16, 16`, `-16, 16`, `-16, 16` |
| `/myo+id/acceleration/scaled`    | Acc. x Scaled, Acc. y Scaled, Acc. z Scaled             | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/acceleration/scaledWfL` | Acc. x Scaled WfL, Acc. y Scaled WfL, Acc. z Scaled WfL | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/gyro/raw`               | Gyro X, Gyro Y, Gyro Z                                  | `float`, `float`, `float`      | `-2000, 2000`, `-2000, 2000`, `-2000, 2000` |
| `/myo+id/gyro/rawWfL`            | Gyro x WfL, Gyro y WfL, Gyro z WfL                      | `float`, `float`, `float`      | `-2000, 2000`, `-2000, 2000`, `-2000, 2000` |
| `/myo+id/gyro/scaled`            | Gyro x Scaled, Gyro y Scaled, Gyro z Scaled             | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/gyro/scaledWfL`         | Gyro x Scaled WfL, Gyro y Scaled WfL, Gyro z Scaled WfL | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/EMG/mav`                | EMGs Mean Absolute Value                                | `float`                        | `0, 1`                          |
| `/myo+id/EMG/mavWfL`             | EMGs Mean Absolute Value WfL                            | `float`                        | `0, 1` |
| `/myo+id/EMG/scaled`             | EMG 1 Scaled, EMG 2 Scaled ... EMG 8 Scaled             | `float`, `float`, ... `float`  | `0, 1`, `0, 1` ... `0, 1`        |
| `/myo+id/EMG/scaledAbs`          | EMG 1 Scaled Abs, EMG 2 Scaled Abs ... EMG 8 Scaled Abs | `float`, `float`, ... `float`  | `0, 1`, `0, 1` ... `0, 1`        |
| `/myo+id/EMG/raw`                | EMG 1, EMG 2 ... EMG 8                                  | `int`, `int`, ... `int`        | `-127, 128`, `-127, 128` ... `-127, 128`   |
| `/myo+id/pose`                   | Hand pose                                               | `int`, `string`                | `-1, 5` ; `"unknown", "rest",  "fist", "fingerSpread", "waveIn", "waveOut", "doubleTap"`        |
| `/myo+id/all`                | Yaw Scaled, Pitch Scaled, Roll Scaled, Yaw Scaled WL, Pitch Scaled WL, Roll Scaled WL, Acc. x, Acc. y, Acc. z, Acc. x WL, Acc. y WL, Acc. z WL, Gyro X, Gyro Y, Gyro Z, Gyro X WL, Gyro Y WL, Gyro Z WL, EMGs Mean Absolute Value, EMGs Mean Absolute Value WL | `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float` | `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-PI, PI`, `-PI, PI`, `-PI, PI`, `0, PI`,`0, PI`,`0, PI`, `-1000, 1000`, `-1000, 1000`, `-1000, 1000`, `0, 1000`, `0, 1000`, `0, 1000`, `0, 1`, `0, 1` |
| `/myo+id/EMG`               | Yaw Scaled, Pitch Scaled, Roll Scaled, Yaw Scaled WL, Pitch Scaled WL, Roll Scaled WL, Acc. x, Acc. y, Acc. z, Acc. x WL, Acc. y WL, Acc. z WL, Gyro X, Gyro Y, Gyro Z, Gyro X WL, Gyro Y WL, Gyro Z WL, EMGs Mean Absolute Value, EMGs Mean Absolute Value WL, EMG 1 Scaled, EMG 2 Scaled, EMG 3 Scaled, EMG 4 Scaled, EMG 5 Scaled, EMG 6 Scaled, EMG 7 Scaled, EMG 8 Scaled | `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float` | `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-PI, PI`, `-PI, PI`, `-PI, PI`, `0, PI`,`0, PI`,`0, PI`, `-1000, 1000`, `-1000, 1000`, `-1000, 1000`, `0, 1000`, `0, 1000`, `0, 1000`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1` |
| `/wek/inputs`  |Yaw Scaled, Pitch Scaled, Roll Scaled, Acc. x Scaled, Acc. y Scaled, Acc. z Scaled, Gyro x Scaled, Gyro y Scaled, Gyro z Scaled, EMGs Mean Absolute Value, EMGs Mean Absolute Value WfL |  `float`, `float`, ... , `float` | `0, 1`, `0, 1` ... `0, 1` |

## Accepted OSC messages

**NB:**
id = the value which indicates the selected Myo. It has to be an `int`, which value can be `1`, `2`, `3`, `4`.
myoValue = the value which has to be processed. It has to be a `String` which value can be `yaw`, `pitch`, `roll`, `mav`.

| OSC tag                      | Value Type | Range                     | Functions                                              |
| :---:                        | :---:      | :---:                     |  :---:                                                 |
| `/myo+id/vibrate`            | `String`   | `short`, `medium`, `long` | Makes the Myo vibrate for a short, medium or long time |
| `/myo+id/myoValue/centre`    | `String`   | `centre`                  | Centre the current value within the set range          |
| `/myo+id/myoValue/setMin`    | `float`    |  `0`, `1`                 | Set the lowest outgoing value                          |
| `/myo+id/myoValue/setMax`    | `float`    |  `0`, `1`                 | Set the highest outgoing value                         |
| `/myo+id/myoValue/reverse`   | `int`      |  `0`, `1`                 | Reverse the current value                              |

---

**N.B.:**

- EMG pad enumeration has been established by Thalmic Lab, please see image below, or visit the flowing page: [https://developer.thalmic.com/forums/topic/255/](https://developer.thalmic.com/forums/topic/255/).***

![EMG pad enumumeration](http://i59.tinypic.com/1zyez3r.jpg "EMG pad enumumeration")

Source image: Arief, Z., Sulistijono, I. A., & Ardiansyah, R. A. (2015, September). *Comparison of five time series EMG features extractions using Myo Armband.* In Electronics Symposium (IES), 2015 International (pp. 11-14). IEEE. Chicago.
