# Purpose:
Oftentimes it is helpful to see the data on an actual head rather than just a stream of numbers or a signal. OpenVibe has a visualization box for this purpose called 2D/3D Topography. This will turn electrode values and locations into a 2D or 3D heat map displayed on a scalp . This is useful to visualize voltage differences on a scalp or see the weights of each electrode for algorithms such as CSP (i.e. seeing which electrodes are most important according to CSP).
# Implementation
Actually creating a topographic map is much more difficult in practice than in theory. In OpenVibe, both the correctly labeled signals and a configuration file with labels and XYZ coordinates is required. 

Getting the correct labels for the data when the origin is an ASCII file is a process in and of itself. The names originally displayed as 1 , 2 , 3 , etc. rather than the electrode names C1 , F1 , etc. Adding names in eeglab when performing the conversion from ASCII to GDF was originally attempted, but it was unsuccessful since the labels were not properly configured to be imported into eeglab. Changing the labels manually inside OpenVibe turned out to be an easy fix that worked perfectly fine. 

The reason having correct labels is OpenVibe will match the **names** from the Signals and config file in order to determine placement of each signal. **If there are any signal labels that do not appear in the config file, it will not work**. OpenVibe does provide an accurate config file of about 50 placements, but it is not comprehensive and is sensitive to subtle differences in labels. For the given data of 59 electrodes, half had to be filtered out in order to correctly display with the given config.

After the signals had been manually labeled and the non-configured electrodes had been removed, a satisfactory 2D map should appear.
