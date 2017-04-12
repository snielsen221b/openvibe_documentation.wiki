**Previously on: Left Right Classification**
We were able to get a working left-right classifier (accuracy 95%) with pre-recorded data from an official lab. But, this was with 59 electrodes in a lab setting. The next challenge is to go through the same process with personally recorded data. Unfortunately, we only have access to Muse Headbands which are extremely cheap ($200) eegs with 4 electrodes.
# Step 1: Acquisition
There are several required steps to connect the MUSE Headband to Openvibe running on student laptops.

Pre-requisites:

[LSL](https://github.com/sccn/labstreaminglayer):Used to communicate over the WIFI network

[Openvibe](http://openvibe.inria.fr/downloads/):Used to filter the data

Muse [Research Tools](http://developer.choosemuse.com/research-tools):Used to grab and the Muse data

**Step 1.1:**
Connect the hold down the on button on the Muse headset to set it into pairing mode. Turn on Bluetooth on the desired device and find the muse. Make sure to jot down the name of the Muse on Bluetooth.

**1.2:**
Open up a terminal and type in `muse-io --device MUSE_DEVICE_NAME` where MUSE_DEVICE_NAME is the name you jotted down. Depending on the System the name might or might not be in quotes. If it worked, you should see the specs of the muse and connection information. If you have trouble go [here](http://developer.choosemuse.com/research-tools/getting-started).

**1.3:**If that worked, you should be ready to try and export data over lsl. Exit out of the last command (Ctrl C) and type in `muse-io --lsl-eeg MUSE_DEVICE_NAME`. If it worked, you should see a pop-up like before and confirmation that you are streaming over lsl. If you have trouble refer [here](http://developer.choosemuse.com/research-tools/examples).

**1.4:**