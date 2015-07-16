- Launch [Myo Connect](https://developer.thalmic.com/downloads)
- Install `unlock.myo`  script (`path/to/MyoMusic/script/unlock.myo`) to do so:
`Myo Connect -> Application Manager -> +Add -> Select unlock.myo`
- Connect your Myo armband
- Verify that the connection is stable and Myo Connect is receiving data
- Launch MyoMusic

### How to change the OSC Port ###
Unfortunately there is no GUI command yet, (I promised to myself to insert this feature in) however it is still possible to do it. All you need to do is:

Open the osc.pde file
`open <path>/<to>/MyoMusic/MyoMusic/osc.pde`

Edit the IP and Port address with the one you need.
Save the osc.pde file
Build again MyoMusic. It is advisable to run it first from Processing using the top right corner button in order to check the OSC communication.

### How to Change MIDI  channel and cc value###
In order to change **MIDI channel** to which send MIDI data it is easily doable through the GUI.

To change **cc value** of the single Myo value, you need to open the relative pde file and edit the parameters of the functions which send MIDI data.

Eg.

To change cc values of Myo acceleration values you have to open the `myoAcceleration.pde` file

`open <path>/<to>/MyoMusic/MyoMusic/myoAcceleration.pde`

and then edit the function to send MIDI data at the line 19.

                            |MIDI ch| cc | value  |
                            |       |    |        |
    myBus.sendControllerChange(chMIDI, 4, rollMIDI);
    myBus.sendControllerChange(chMIDI, 5, pitchMIDI);
    myBus.sendControllerChange(chMIDI, 6, yawMIDI);