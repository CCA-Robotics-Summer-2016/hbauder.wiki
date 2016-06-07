## The Light-Seeking Robot

What I wanted to happen:
 For it to find light and go toward it.

What really happened:
It just kinda headed left-ish no matter what.

What might be some reasons for the difference between the desired behavior and the observed behavior:
there wasn't really any difference in the ambient light areas.

How might I test each of those reasons to confirm whether it was, in fact, the cause or not:
Turn some of the lights on/off in the room.

Video of the Robot:

[This Is Only A Test](https://youtu.be/R74FLIjFO1Y)

## Ultrasonic Distance Measuring Sensor

Hey it works!

The Most Helpful Tutorial I Found:

[Michael's Tutorial](http://teachmetomake.com/wordpress/hc-sr04-ultrasonic-rangefinder-arduino-example#codesyntax_1) worked just fine for me.

## Reading Assignment Responses

1.Force Sensitive Resistor (FSR)

Two things you learned that interested you:

* They're basically made of plastic and the connections are fairly delicate.  
Quoth a: It is possible to solder onto the tabs but you must be very fast because if your iron is not good quality or you dally even a few seconds, you will melt the plastic and ruin the FSR!
* Because FSRs are basically resistors, they are non-polarized, quoth a. 

Two things that confused you OR two questions that you had after reading:

* What is a capacitor and what is it used for?
* If these things aren't terribly accurate, what real-world applications do they have? (thumb-wrestling, really?)

2.TMP36 Temperature Sensor

Two things you learned that interested you

* for 5V Arduino to convert numbers from the sensor to mV formula is: Voltage at pin in milliVolts = (reading from ADC) x (5000/1024)  For 3.3V Arduino: Voltage at pin in milliVolts = (reading from ADC) x (3300/1024)  these can then be tuned into temperature readings through the formula: Centigrade temperature = [(analog voltage in mV) - 500] / 10
* I like that you can waterproof the sensor and that it is a solid-state component who's parts won't wear out.  These both make it very versatile

Two things that confused you OR two questions that you had after reading

* Can you please explain why this works as a thing. The literature said that, "as temperature increases, the voltage across a diode increases at a known rate. (Technically, this is actually the voltage drop between the base and emitter - the Vbe - of a transistor.)," but that makes about as much sense to me as trying to read Old Norse in the original Futhark.
* How sensitive are these things?

3.Tilt Sensor

Two things you learned that interested you

* Nice to know that they're not making these out of Mercury anymore.
* Seems like a pretty basic concept.

Two things that confused you OR two questions that you had after reading

* Is there a solution to the vibration issue for sensors that are not made of mercury/is this actually a problem?
* What is this, "Note that the layout above shows a 10K pullup resistor but for the code I use the 'built-in' pullup resistor that you can turn on by setting an input pin to HIGH output (its quite neat!) If you use the internal pull-up you can skip the external one"?

4.PIR Motion Sensor

Two things you learned that interested you

* The sensor in a motion detector is split in two parts b/c it is looking to detect motion through change in IR levels. The two halves are wired up so that they cancel each other out. If one half sees more or less IR radiation than the other, the output will swing high or low.
* The lens can change the breadth, range, sensing pattern, very easily. So, to change it from two really big sensing-area rectangles to multiple small areas that are connected, what they do is split up the lens into multiple sections, each of which is a fresnel lens, which condenses the light to an area that can be read by the sensor.

Two things that confused you OR two questions that you had after reading

* WTF is a pullup resistor?
* Trimpot? What is this and how does it work?

5.Thermocouple

Two things you learned that interested you

* The main benefit of a thermocouple over a semiconductor sensor or thermistor is that the temperature range is much greater. e.g. -50 to 150°C for the chips vs -200°C to 1350°C or higher for thermocouples.
* The differentials measured are so small that it requires an amplifier or interface chip to produce meaningful data.

Two things that confused you OR two questions that you had after reading

* "non-linearities occur at the extremes of the measurement range" Why?
* What is the difference/benefits/drawbacks to using this kind, vs using a grounded thermocouple? 

6.IR Sensor

Two things you learned that interested you

* Just shining an IR LED wont be detected by the sensor. It has to be PWM blinking at 38KHz because the IR detectors have a demodulator inside that looks for modulated IR at 38 KHz. 
* It must be powered with 5V to function, unlike photocells and FSRs which act like resistors, and thus can be simply tested with a multimeter.

Two things that confused you OR two questions that you had after reading

* What kind of range does this have for RC applications?
* Where can one find information about the frequencies used by different remotes?

7.Choose Your Own: #1 GA1A12S202 Log-scale Analog Light Sensor

Two things you learned that interested you

* This sensor is logarithmic over a large dynamic range, so it has a lot of sensitivity at low light levels but is also nearly impossible to "max out" so you can use it indoors or outdoors without changing code or calibration.
* It doesn't require a microprocessor for interfacing, so it can be used to make simple light-activated circuits or an analog light meter.

Two things that confused you OR two questions that you had after reading

* none, really.  I just thought it was cool.
* ditto above

8.Choose Your Own: #2 Adafruit TSL2561 Digital Luminosity/Lux/Light Sensor Breakout

Two things you learned that interested you

* This sensor is one that contains both infrared and full spectrum diodes.
* 

Two things that confused you OR two questions that you had after reading

* digital (i2c) interface? more specifics on what this means?
* Which light sensor seems more practical/versatile?

9.Function Tutorial for Arduino

Two things you learned that interested you

* clarified what exactly "void" is used for
* can't think of anything else

Two things that confused you OR two questions that you had after reading

* This still doesn't tell me how to find out what the conventions are for using an extant function with #n arguments, e.g. 
  "for (i = 0; i < 5; i++){}" This takes 3 arguments, but how do I know that it *does* take 3 arguments? How do I know what order to put them in to get it to do what I need it to?  
* Where do I find this information?

10.Arduino Stepper Motors

Two things you learned that interested you

* Useful for some precise rotations/angles
* turns at a specific speed

Two things that confused you OR two questions that you had after reading

* Seems fairly straightforward.
* ditto above

11.Arduino Servo Motors

Two things you learned that interested you

* Capacitors are like bonus mini-batteries, so the lights don't dim when you start the vacuum cleaner.
* Making the servo follow the knob position is fairly simple and seems endlessly useful.

Two things that confused you OR two questions that you had after reading

* None, seems fairly straightforward.
* ditto above