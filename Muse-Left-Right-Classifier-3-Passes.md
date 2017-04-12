**Previously on: Left Right Classification**
We were able to get a working left-right classifier (accuracy 95%) with pre-recorded data from an official lab. But, this was with 59 electrodes in a lab setting. The next challenge is to go through the same process with personally recorded data. Unfortunately, we only have access to Muse Headbands which are extremely cheap ($200) eegs with 4 electrodes.
# Step 1: Acquisition
There are several required steps to connect the MUSE Headband to Openvibe running on student laptops.

Pre-requisites:

[LSL](https://github.com/sccn/labstreaminglayer):Used to communicate over the WIFI network

[Openvibe](http://openvibe.inria.fr/downloads/):Used to filter the data

[Muse Research Tools](http://developer.choosemuse.com/research-tools):Used to grab and the Muse data

**Step 1.1:**
Connect the hold down the on button on the Muse headset to set it into pairing mode. Turn on Bluetooth on the desired device and find the muse. Make sure to jot down the name of the Muse on Bluetooth.

**1.2:**
Open up a terminal and type in `muse-io --device MUSE_DEVICE_NAME` where MUSE_DEVICE_NAME is the name you jotted down. Depending on the System the name might or might not be in quotes. If it worked, you should see the specs of the muse and connection information. If you have trouble go [here](http://developer.choosemuse.com/research-tools/getting-started).

**1.3:**
If that worked, you should be ready to try and export data over lsl. Exit out of the last command (Ctrl C) and type in `muse-io --lsl-eeg MUSE_DEVICE_NAME`. If it worked, you should see a pop-up like before and confirmation that you are streaming over lsl. If you have trouble refer [here](http://developer.choosemuse.com/research-tools/examples).

**1.4:**
Now that you've struggled through making all that work,you are now successfully send your brain signals over the wifi for everyone to see! Now it's time to grab that signal and import it into Openvibe. In your Openvibe folder, there should be a file named "openvibe-acquisition-server". If you run that, a window should pop up that has boxes named "Driver", "Driver Properties", "Connect", and "Play" (among other things). To correctly grab the data, "Driver" should be set to "Lab Streaming Layer". Once that is set open "Driver Properties" under "Signal Stream" should a appear the name of your Muse Device. If it doesn't, you probably are not properly streaming to lsl and should try the previous steps again. After selecting your Muse device, press "Connect" and then "Play". If it worked, you should see a moving blue bar on the bottom. Your computer is now streaming the signal to your computer port given under the box "Port".

**1.5:**
Now that the signal is streaming to a computer port, you can grab it in openvibe. In an openvibe scenario, create an Acquisition Client and set the client's port to the port from which the server is streaming (probably 1024). Now if you connect a signal display to the server and run the scenario, you should see your brain data in OpenVibe.

**1.6:**
Finally, you may want to write the data to a file on your computer. To do that, select any of the Openvibe file writers(e.g. generic stream writer) and connect the corresponding arrows. Now when the scenario is run, any data or markers will be saved to a file. Additionally, when recording data, there should be markers in the data that denote the brain states of the individual for training purposes. Openvibe Lua scripting is a good resource to help add markers to data. In the motor imagery CSP example scenario that is included with openvibe, there is a Lua script that is well suited for this experiment's purposes. Copy over the script and graz visualization an it will automatically add markers when ran in conjunction with a file writer.

# Step 2:Training CSP and Classifier

**2.1:**
In the same style of filtering and training as the pre-recorded data, you will filter and classify the data from the muse. Refer [here](https://github.com/snielsen221b/openvibe_documentation/wiki/The-OpenVibe-Process-1st-Try-Left-vs-Right) for how to do that. For all experiements, standard CSP was applied to the data for training with a 4 dimensional output matrix. Additionally, all classifier data was epoched into 1 second intervals every 1/16 seconds, squared, averages across the interval, and logarithmically scaled (following the  motorimageryCSP examples).

**2.2:**
For the first run using the muse, the data was obtained using the given Lua simulator with subjects both looking left or right and thinking of moving the corresponding hand for the duration that the arrow is on the scree(about 1.5 seconds) for a total of 20 trials each hand. The results were band-passed for 30 - 100 Hz and sent through the aforementioned CSP and Classification. These results turned out very poor as the Cross validation predicted a 100% rate but further testing showed the classifier nearly always predicted right.

**2.3:**
For the second run, the recording was redone, this time with the arrow on the screen for 4 seconds and band-passed for 8-30 HZ. This was slightly less unsuccessful with a Cross validation result of 50% meaning it at least trained correctly. The same data was then run again with a frequency band of 30 - 80 Hz and the accuracy jumped to 64%, still below acceptable but better than nothing.

**2.4:**
Next, the data was rerecorded again but with only mental imagery instead of both eye movement and imagery. This data was then passed through a 30-80 Hz band-pass and trained with a much better rate of 84%.
