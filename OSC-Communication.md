MyoMapper initially sends OSC messages at the port 5432 and receive messages at the port 5431, but it can changed through the setting pannel.

### Outgoing OSC messages

| OSC tag                          | Myo parameter                                           | Value Type                     | Range                     |
| :---:                            | :---:                                                   | :---:                          |:---:                      |
| `/myo+id/orientation/scaled`     | Scaled Yaw, Scaled Pitch, Scaled Roll                   | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`    |
| `/myo+id/orientation/raw`        | Yaw, Pitch, Roll                                        | `float`, `float`, `float`      | `-PI, PI`, `-PI, PI`, `-PI, PI` |
| `/myo+id/orientation/wl`         | Scaled Yaw WfL, Scaled Pitch WfL, Scaled Roll WfL       | `float`, `float`, `float`      | `0, 1`, `0, 1`, `0, 1`      |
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
| `/myo+id/EMG/scaled`             | EMG 1, EMG 2 ... EMG 8                                  | `float`, `float`, ... `float`  | `0, 1`, `0, 1` ... `0, 1`        |
| `/myo+id/EMG/raw`                | EMG 1, EMG 2 ... EMG 8                                  | `int`, `int`, ... `int`        | `-127, 128`, `-127, 128` ... `-127, 128`   |
| `/myo+id/pose`                   | Hand pose                                               | `int`, `string`                | `-1, 5` ; `"unknown", "rest",  "fist", "fingerSpread", "waveIn", "waveOut", "doubleTap"`        |
| `/myo+id/all`                | Scaled Yaw, Scaled Pitch, Scaled Roll, Scaled Yaw WL, Scaled Pitch WL, Scaled Roll WL, Acc. x, Acc. y, Acc. z, Acc. x WfL, Acc. y WfL, Acc. z WfL, Acc. x Scaled, Acc. y Scaled, Acc. z, Scaled Acc. x Scaled WfL, Acc. y Scaled WfL, Acc. z Scaled WfL, Gyro X, Gyro Y, Gyro Z, Gyro X WfL, Gyro Y WfL, Gyro Z WfL, Gyro X Scaled, Gyro Y Scaled, Gyro Z Scaled, Gyro X Scaled WfL, Gyro Y Scaled WfL, Gyro Z Scaled WfL, EMGs Mean Absolute Value, EMGs Mean Absolute Value WL | `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float` | `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-16, 16`, `-16, 16`, `-16 16`, `0, PI`,`0, 16`,`0, 16`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-2000, 2000`, `-2000, 2000`, `-2000, 2000`, `0, 2000`, `0, 2000`, `0, 2000`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1` |
| `/myo+id/EMG`| Scaled Yaw, Scaled Pitch, Scaled Roll, Scaled Yaw WL, Scaled Pitch WL, Scaled Roll WL, Acc. x, Acc. y, Acc. z, Acc. x WfL, Acc. y WfL, Acc. z WfL, Acc. x Scaled, Acc. y Scaled, Acc. z, Scaled Acc. x Scaled WfL, Acc. y Scaled WfL, Acc. z Scaled WfL, Gyro X, Gyro Y, Gyro Z, Gyro X WfL, Gyro Y WfL, Gyro Z WfL, Gyro X Scaled, Gyro Y Scaled, Gyro Z Scaled, Gyro X Scaled WfL, Gyro Y Scaled WfL, Gyro Z Scaled WfL, EMGs Mean Absolute Value, EMGs Mean Absolute Value WL, EMG 1 Scaled, EMG 2 Scaled, EMG 3 Scaled, EMG 4 Scaled, EMG 5 Scaled, EMG 6 Scaled, EMG 7 Scaled, EMG 8 Scaled | `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float`, `float` | `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-16, 16`, `-16, 16`, `-16 16`, `0, PI`,`0, 16`,`0, 16`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `-2000, 2000`, `-2000, 2000`, `-2000, 2000`, `0, 2000`, `0, 2000`, `0, 2000`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1`, `0, 1` |



---

**N.B.:**

- EMG pad enumeration has been established by Thalmic Lab, please see image below, or visit the flowing page: [https://developer.thalmic.com/forums/topic/255/](https://developer.thalmic.com/forums/topic/255/).***

![EMG pad enumumeration](http://i59.tinypic.com/1zyez3r.jpg "EMG pad enumumeration")

Source immage: Arief, Z., Sulistijono, I. A., & Ardiansyah, R. A. (2015, September). *Comparison of five time series EMG features extractions using Myo Armband.* In Electronics Symposium (IES), 2015 International (pp. 11-14). IEEE. Chicago.