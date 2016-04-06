On the left side of the widow a visual representation of all Myo's data and on the right side the controls to manage them.

The Myo data visualisation can be enabled or disabled by the toggle on the top right of the window. By disabling the Myo data visual representation you can save CPU, which in some cases may be useful for other process.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Waveform.png" width="80" alt="MyoMapper-EMG"/>


The first portion of graph desctibes the 8 EMG signals.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-EMG.png" width="300" alt="MyoMapper-EMG"/>

Following, the representation of the 8 EMG data' mean absolute value.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-MAV.png" width="300" alt="MyoMapper-MAV"/>

Just below the merged values of yaw (red line), pitch (green line) and roll value (blue line).

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-YPR.png" width="300" alt="MyoMapper-YPR"/>

Similarly, have been represented the acceleration and gyro data.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Acc.png" width="300" alt="MyoMapper-Gyro"/>

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Gyro.png" width="300" alt="MyoMapper-Gyro"/>

On the right side of the MyoMapper, all controls to manage the Myo's data.

The first line of controls is composed by a OSC and MIDI toggle to respectively allow or not MyoMapper to send OSC and MIDI messages to third applications. The number boxes next to the MIDI toggle are to set up the MIDI port and channel.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-OSC-MIDI.png" width="300" alt="MyoMapper-OSC-MIDI"/>

You have also the possibility to choose which data to send to the third application by enabling or disabling respective the toggles on the right side.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-DataMapping.png" height="300" alt="MyoMapper-DataMapping"/>

Below it, four toggles to reverse the yaw, pitch, roll and MAV value.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Rev.png" width="300" alt="MyoMapper-Gyro"/>

The three bangs, above the sliders, set the yaw, pitch, roll values at 0.5.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Centr.png" width="300" alt="MyoMapper-Centr"/>

The blue sliders are an additional representation of the yaw, pitch and roll value in order to enhance help to rescale the yaw pitch and roll
through grey sliders, just underneath each blue slider. The grey sliders' edges are to establish the minimum and maximum value, into which the value has to be rescale. Moreover, the established range of value, through the slider's edges, can be transposed into a different range by moving the slider'd centre point.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Rescale.png" width="300" alt="MyoMapper-Rescale"/>

The labels just below the sliders indicate the pose of the hand and the status of the Myo connection.

<img src="https://raw.githubusercontent.com/balandinodidonato/MyoMapper/documentatation/docs/MyoMapper-Pose-Status.png" width="300" alt="MyoMapper-Pose-Status"/>