**Importing Data**

Openvibe cannot read Matlab or ASCII files, which is the medium in which we got the data, so we actually use eeglab, which is inside BCILAB to convert the data types. This was a lot more difficult than anticipated. The matlab version will not successfully import so we resorted to reading the ASCII files. When importing the ASCII data, make sure to match the read rate thing with that of the file. Also make sure to match the number of channels to the data aswell. However, when importing ASCII, you must import the events separately aswell. When importing events, make sure you match the list names (ours was latency then type written as "latency type"). Also make sure you match sample rate(so sample rate 100 turns to 1E-2). After that your data should be loaded and you should be able to export it as a GDF so that openvibe can read it.

**Importing data pt 2**

To get data into openvibe you need to make a GDF file reader to read your data. You can test this with some of the signal Visualization stuff in the Visualization folder.

**Apply CSP**

So next we wanna apply a Common Spatial Pattern Trainer to the data. Essentially what this will do is take the Left Trail and Right Trails and weight the inputs to maximize the difference between them.

**Temporal Filter:** So what you will need to do is first Temporal Filter the data to make it a bit cleaner. We arbitrarily decided to do a bandpass filter between 8 and 30 Hz. Now you have a bit cleaner looking data without as many bumps and noise. 

**Epoching:** So now we are going to cut up the data based on whether the person was thinking left or the person was thinking right. So split your signal into two streams and do Event related epoching so that every time the left or right stimulus occurs the corresponding filter catches the desired time frame.

**CSP:** Now that we only grab the time intervals that we care about, we can train a CSP to find a weighted matrix to maximize the difference between the two. We can write this matrix to a config folder to save for later and apply to all our data to reduce dimensionality.