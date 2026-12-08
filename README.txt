***************************************************************
* Arduino PID Library - Version 1.2.1
* by Brett Beauregard <br3ttb@gmail.com> brettbeauregard.com
*
* This Library is licensed under the MIT License
***************************************************************

 - For an ultra-detailed explanation of why the code is the way it is, please visit: 
   http://brettbeauregard.com/blog/2011/04/improving-the-beginners-pid-introduction/

 - For function documentation see:  http://playground.arduino.cc/Code/PIDLibrary (Click "Libraries" on the left panel. The link to the documentation is listed as "PIDLibrary - Provides basic feedback control".)


***************************************************************

A copy of the excellent arduino PID library with minor changes.

Change all double -> float  
On Arduino (Uno or similar), double and float are equivalemt (both 4 byte FP) but on Teensy double is 8 byte and software emulated vs float which is 4 byte and has dedicated hardware.  

Option to skip the time check  
In cases where the calling code is managing the timing  

Rename files  

