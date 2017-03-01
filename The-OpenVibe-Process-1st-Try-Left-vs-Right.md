**Importing Data**

Openvibe cannot read Matlab or ASCII files, which is the medium in which we got the data, so we actually use eeglab, which is inside BCILAB to convert the data types. This was a lot more difficult than anticipated. The matlab version will not successfully import so we resorted to reading the ASCII files. When importing the ASCII data, make sure to match the read rate thing with that of the file. Also make sure to match the number of channels to the data aswell. However, when importing ASCII, you must import the events separately aswell. When importing events, make sure you match the list names (ours was latency then type written as "latency type"). Also make sure you match sample rate(so sample rate 100 turns to 1E-2). After that your data should be loaded and you should be able to export it as a GDF so that openvibe can read it.

**Importing data pt 2**

To get data into openvibe you need to make a GDF file reader to read your data. You can test this with some of the signal Visualization stuff in the Visualization folder.

# **Apply CSP**

So next we wanna apply a Common Spatial Pattern Trainer to the data. Essentially what this will do is take the Left Trail and Right Trails and weight the inputs to maximize the difference between them.

**Temporal Filter:** So what you will need to do is first Temporal Filter the data to make it a bit cleaner. We arbitrarily decided to do a bandpass filter between 8 and 30 Hz. Now you have a bit cleaner looking data without as many bumps and noise. 

**Epoching:** So now we are going to cut up the data based on whether the person was thinking left or the person was thinking right. So split your signal into two streams and do Event related epoching so that every time the left or right stimulus occurs the corresponding filter catches the desired time frame, in this case .5 seconds after the event to 4.5 seconds after the event.

**CSP:** Now that we only grab the time intervals that we care about, we can train a CSP to find a weighted matrix to maximize the difference between the two. We can write this matrix to a config folder to save for later and apply to all our data to reduce dimensionality.

 **Post CSP:** Having CSP to reduce some dimensionality is help, but more is required to draw out the desired features. Essentially what we have at this point is a series of epochs, i.e. all time series from .5 seconds after a specific event market to 4.5 seconds after an event marker. Then we run CSP on these epochs, which will take two similar looking signals and do fancy math stuff to make them look different. So, now we have two somewhat different looking signals. So during testing, when we have an unknown signal coming in, we can apply CSP to it, and if it is a significant signal, it should look like one of the two different looking signals. But, we still have to find out how to tell which signal it looks like. After some trial and error, we found that if we differentiate by finding the average amplitude across the time, which was done by squaring the signal and finding the average over 2 seconds. After this, we have a very nice average that can reasonably distinguish between two values. 

**On Dimensionality: **  CSP can reduce channel data into any number of dimensions, your choice. For this dataset, the data had 59 channels(i.e. 59 Dimensions) so, the question is what is the ideal number of dimensions to which to reduce the signal. Starting off, reducing it to 2 dimensions led to an accuracy of only slightly higher than 50%. Increasing the number to 3 led to a subsequent accuracy of 70%. Subsequent increasing led to an increasing accuracy that approaches 95%. So, simply setting the CSP to 59 did produce the highest accuracy for this test set; however, I would not start with the highest going into the future. It is not likely that all 59 channels are significantly impacted by the left/right state of the brain, so the increased accuracy is likely due to over-fitting of the data, especially since it is a small dataset. So, more testing on larger data is needed to determine ideal dimensionality.


# **Classifier**

**Training: ** Now that we have CSP'd signal average of N dimensions  at each timepoint, we can run our classifier. Like CSP, this must be trained on data. So, the data was broken up into epoch based on event markers, same as before, band was run through CSP and the signal averaging to maximize difference. Now, our classifier, Linear Discriminate Analysis, will essentially determine the weights of each dimension on the result (i.e. how much each dimension impacts whether it is left or right).

**Testing: ** With the computed weights, any post-CSP data in the future can be fed into the classifier and be reduced to a probability that the user is thinking left vs right. Now, when the script is live, the 59 channels of eeg data can be fed into CSP to maximize class difference, averaged over 4 seconds, and fed into the classifier to spit out one probability at a given point in time.