The main Pd patch for performance is the _Control Panel_. 

The current Control Panel (as of 7/2016) consists of:

_5 x file samplers_.
Samples are loaded when the control panel is opened. Samples should be stored in the folder containing the Pd patches and are called by a Pd object.
Start the sample, then record the required length, then play and adjust the volume using the in patch slider. Buttons control pitch (x1, x0.1, x10) and cut the sample into random selections at random pitches (up, down).

_2x live samplers_
Similar to above, but will record a live input into the sound card.

_Granulator_
A granulator patch for live inputs.

There is also _Control Panel Ceramics_ patch which only uses live samplers which I used for a performance with Paul Khimasia Morgan at the Ceramic House, Brighton in May 2016.

_Pduino-0.5_ is a library for Arduino and Pd developed by Hans Christoph Steiner.

_Volume Pots_ are the Python scripts which take input from the pots/mcp3008 and pass it to Pd.
