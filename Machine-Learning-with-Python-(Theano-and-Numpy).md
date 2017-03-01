# Goals 
- Parse data into useable format
- create a simple neural network that reads through data
- test network on the same data (without regularization) to ascertain if network is working

# Process
### 1. Read data from files and store in variables
This was done using pandas, which can read csvs and other structured data into "pandas dataframes" which can then be easily converted to a "numpy array" (essentially a matrix).

### 2. Preprocess Data

The Neutral Class

Since there was only data on when the person classified as one state or another but not all the intermediate states.  There was no way to train on all the data in the markers current form.  Thus I made a third class, the neutral class.  This allowed for actually training on the data, but is by far a less than ideal solution to the problem.


Data Over Time

Even though there were now markers on every point in time (every 10 milliseconds) in the data.  The input data for each marker was only the data from the exact time point where the marker was placed.  In reality we wanted to look at about half a second, to 3 seconds after the marker was set.  This is because in the experiment, the marker is the queue given by researchers for people to change their mental state, but they need time to react and settle into the mental state, thus we need to look after the data, and over a period of time.

In order to do this for each sample in the data I removed the current sample and added the samples between .5 and 3 seconds after.  However, this led to another problem:


Memory Errors

Since there was around 200,000 samples of data from the 59 electrodes, there was already a lot of numbers in the data.  However, once I started looking over time, the amount of features changed from 59 electrodes to 59 electrodes * number of samples in the checked range.  If I used all samples in this range from .5 seconds to 3 seconds after the marker, it would have been 250 samples.  That would make for a 250*59*200000 large dataset.  My computer couldn't handle this much data, so instead of taking all samples, I took samples at intervals.


Intervals

To lower the amount of data in my network, I took intervals of the data compiled at a single timepoints (usually about 100ms intervals), and took intervals over the total number of samples used in general (usually about 500ms).  This lessened the amount of data and also helped to lower the number of neutral samples.  Before adding this process, the network would just guess neutral always, since neutral was so common.  When taking intervals, I saved all non neutral trials regardless of their timepoint.

### 3. Making the Network

Theano

Using theano, the network setup was pretty trivial.  All that is necessary is typing out the equations and functions for the cost function, and using that to find the gradients of the weights and bias variable

Here is the code for the network:

    #Declare Theano Symbolics
    x = T.dmatrix('x')
    y = T.ivector('y')

    #Initialize weight vector randomly (use shared so they stay the same after the generation)
    w = theano.shared(rng.randn(feats,num_classes), name="w")

    #Initialize bias vector b
    b = theano.shared(.01, name="b")

    #construct formulas with Symbolics
    #p_1 = 1/(1+T.exp(-T.dot(x,w)-b)) #Calculate accuracy prediction
    #prediction = p_1 > .5
    sigma = T.nnet.softmax(T.dot(x,w)+b) #SoftMax of the classes
    prediction = T.argmax(sigma, axis=1) #The most probable class.
    #xent = -y * T.log(p_1) - (1-y) * T.log(1-p_1)
    xent = -T.mean(T.log(sigma)[T.arange(y.shape[0]),y])
    cost = xent.mean() + reg * (w**2).sum() #cost function with regularization
    gw, gb = T.grad(cost, [w,b]) #Gradient computation

    #Instantiate formulas with theano.function
    train = theano.function(inputs = [x,y],
                            outputs = [prediction, cost],
                            updates = ((w, w- learnrate*gw), (b, b- learnrate*gb)))
    predict = theano.function(inputs = [x], outputs = prediction)

    #Train
    for i in range(training_steps):
        print('trainstep' + str(i))
        pred, err = train(finaldata,finalmarks)
        print(err)

### 4. Understanding The Network

Getting Results

In order to get more detailed results, instead of looking at solely accuracy, I looked at accuracy given that the answer was each class respectively.  This gave me a measure of how accurate the algorithm was with each class.

### 5. Results
I managed to obtain successful results with this network.  Understandable, the network did a much better job when the number of samples used was low and the number of features was high. (less neutral examples, higher resolution data over time).