### This page gives a little bit of insight to the stuff we are dealing with and why we are doing so, plus some useful links for post reading

## Table of Contents
- [This Project](#proj)
- [What is a **DSO**](#dso)
- [Osciduino and DSO](#osc)
- [Further Reading](#further)

# <a name="proj"></a>This Project
This project aims to get people, interested in science and engineering, to know the inside workings of a very important and powerful tool, an **Oscilloscope**. An Instrument which comes in various shapes and sizes that is "_basically_" used to look at the shape of ~~'wave-forms'~~ or signals in order to study their behaviour or the behaviour of the system to which these signals are associated. 


## <a name="dso"></a>What is a **DSO**?
DSO stands for _Digital Storage Oscilloscope_. It is an electronic instrument, successor to Cathode Ray Oscilloscope, used to observe wave-forms and signals. It is an advanced version of the CRO cathode ray oscilloscope, which was an analog predecessor to the DSO. The DSO is so called because it utilises a buffer and has the ability to store data within it or in an external storage device like a thumb drive. 

## <a name="osc"></a>Osciduino and DSO
Osciduino uses an arduino at its core, to perform all the processing, buffering tasks, input and output. This reduces the complexity of our goal at an abstract level. The above mentioned operations are controlled from the code. The code defines things like buffer length, Control panel, display options. This also helps in understanding the inner workings of a DSO. However the internal structure of DSO maybe completely different than our simple arduino, as it has dedicated IC’s for buffering and other such components dedicated to performing specific tasks like a very high resolution ADC, a faster clock and all the fancy stuff, the purpose being to gain more accuracy and reduce error while providing advanced data handling capabilities. 

The use of very basic hardware means a very basic device, which has a 10 bit ADC ([Analog to Digital Converter](https://en.wikipedia.org/wiki/Analog-to-digital_converter)) and 16Mhz clock. However this doesn't mean that we have to give up our objective.

I guess this should be good enough for our project, let's move [back](https://github.com/wayri/Osciduino/wiki) to main page then



### <a name="further"></a>Further Reading
- [Wikipedia - Digital Storage Oscilloscope](https://en.wikipedia.org/wiki/Digital_storage_oscilloscope)
- [Wikipedia - Oscilloscope](https://en.wikipedia.org/wiki/Oscilloscope)