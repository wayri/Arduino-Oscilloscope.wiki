This page is full of pictures and block diagrams of what we are going to do (who doesn't like pictures)

## Table of Contents
- [Block Diagram](#Block)
- [Hardware](#hardware)
- [Assembly](#as)
  - [pictures](#pic)
- [in use](#use)

# <a name="Block"></a>Block Diagram

## This is the Hardware block-structure for the Osciduino
![Osciduino-harware-block-diagram](https://user-images.githubusercontent.com/16292067/27518294-011b16cc-59fa-11e7-8edc-99be62bd93e7.png)

## This is the block diagram for Software structure of the Osciduino
![Osciduino-software-block-diagram](https://user-images.githubusercontent.com/16292067/27549722-a28fc816-5aba-11e7-8ee5-275d03ac22cb.png)

# <a name="hardware"></a>Hardware
![TFT_Display](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/tft.jpg)
This is the TFT Display which is used to Display the waveform. SPFD5408 is the name of the Display. It also has a on_board SD-Card Reader which can be later on used to act as storage for the scope (like saving the sampling data as .csv) and later on can be used to port the data to softwares like Excel or analyzed using python and other such techniques.

![Arduino_Mega2560](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/mega2560.jpg) 
This Arduino Board is based on the Atmel 2560 Microcontroller, which provides a plethora of GPIO pins and 15 ADC channels.
This provides us free space to use the ADC pins after installing the Display.

# <a name="as"></a>Assembly
![working_ungrounded](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/working_ungrounded.jpg)
This picture shows the assembled setup up and running. Since the ADC channel being used is not grounded externally, the ADC is picking up stray electric fields. The top right of the Screen shows the settings currently being used.

# <a name="pic"></a>Pictures
![set_rate_to8_time_per_div](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/set%20rate%20to%208.jpg)
This picture shows setting the display 'Time/Division' setting to setting '8'(0.2seconds/division) in the Rate array 

# <a name="use"></a>In use

ADXL335 example - 

![accel2](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/3ax_accel.jpg)
ADXL335 used in the test to display changes in the output while being accelerated in x-direction.

Connect the ADXL335 3-axis accelerometer to the Arduino Mega as follows
ADXL335    Arduino-Mega
VCC        5V
X-OUT      A8
GND        GND
![accel_sensor_connections](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/accel_connec.jpg)
![connect_to_mega](https://github.com/wayri/Arduino-Oscilloscope/blob/master/Working_Pictures/IMG_20190303_192400.jpg)

## See it in action (no audio) [adxl335-Arduino-Oscilloscope](https://www.youtube.com/embed/DczcwX6qwa0)
[![ADXL335 with Mega video](https://i.ytimg.com/vi/DczcwX6qwa0/hqdefault.jpg)](https://www.youtube.com/embed/DczcwX6qwa0)

