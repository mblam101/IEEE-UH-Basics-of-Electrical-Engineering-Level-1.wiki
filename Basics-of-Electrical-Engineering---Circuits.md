Welcome to the IEEE-UH-Basics-of-Electrical-Engineering-Level-1 wiki!

# The Basics

Welcome to the Power Supply module! In this section, you may be learning a lot of material for the first time. It will be too much information for one sitting. Take a break when you need to and look up things that interest you. You’ll learn a lot of information that will be useful later.

## Ohm's Law
Let’s start off by talking about Voltage, Current, and Resistance (or Impedance). Think about electricity as a water pipe. The current is the amount of water that moves through the pipe. The higher the current, the faster the water in the pipe, the more water that is moving through the pipe. The voltage represents the water pressure. If the pressure is high, then the water will try to move faster. Finally, the resistance is the size of the pipe. If the pipe is very narrow, then it will be harder to  push water through, and even with a high pressure(voltage) the amount of water coming out will be less.  

![](https://i.imgur.com/2fGOgQH.png)

This relationship is known as Ohm’s Law.

V=IR

where V represents Voltage [Volts], I represents current [Amperes] and R represents Resistance [Ohms]
Well, how do we push electricity through wires? Where does this voltage come from?
A source of voltage in a circuit is referred to as a Voltage Source. They can look like a lot of different things in a circuit diagram, but the below 3 are the most common.

  DC Voltage Source............................AC Voltage Source...................................Battery         
 ![](https://i.imgur.com/9UVxhWl.png)
## Voltage Source
Sweet! Now we have a source. But what does it look like in real life? Well, a lot of things. A wall socket is an AC voltage source, and batteries are DC voltage sources. The most common DC voltage source used in the lab are power supplies, like the one shown below.
 
![](https://i.imgur.com/SeiPvhN.png)

This power supply is similar to the ones used in circuits lab. It’s very easy to use. The red bit is the positive terminal, and the black one is the negative terminal. Using the above 2 dials, the desired Voltage (V) can be set, and the maximum allowed Current (A) can be changed. For the most part, the current is set low to prevent dangerous results in the lab.

If you’re working with AC voltage, then a function generator is used instead. The function generators are more difficult to use, so make sure to get help before trying to work with one for the first time. This type of voltage source is the one we’ll be focusing on later in this module.
 
![](https://i.imgur.com/xtCuZav.png)

The buttons along the bottom row of this function generator determines the shape of the periodic signal. We’ll use sine waves because that’s the most common type. This function generator can also change the amplitude of the signal, as well as the frequency and even add an offset to make the DC component non-0.

## Current Source
Okay, so we have voltage sources, are there current sources?
Well, yes and no. For the most part, independent current sources are used to help model a more complicated circuit in a way we can analyze it. Technically, a current source can be made, but we’ll be focusing on using voltage sources. Below is the circuit diagram representation of a current source.
 
![](https://i.imgur.com/UEAuYX3.png)=

## Resistors
Okay, we understand voltage and current, now let’s look at resistance. Resistors are designed to do exactly what it sounds like, resist the flow of current. Inside of most resistors is a less conductive material wrapped around an insulator. Since the length of semi-conductive wire has a certain resistance per length, wrapping it a certain amount can result in mostly consistent resistances in a tight space. Below are 2 images of resistors: one real resistor, and the circuit diagram representation of one.
 
![](https://i.imgur.com/Y5Bf27r.png)

Once a resistor is packaged up, the resistance is labeled on it. Since it’s so small, instead of writing the values, colored bands are used to tell the resistance. The chart below shows how you can decode the information.

![](https://i.imgur.com/BKmkOKz.png)
 
![](https://i.imgur.com/IEorfmI.png)

## Diodes
### Rectifier Diodes
Now let’s get into some cooler stuff. Shown below is a diode. It’s function in a circuit is to only let current flow in one direction, like a valve. Current can flow from the Anode (positive end) to the Cathode (negative end), but not in reverse. There’s a lot of cool stuff we can do with this, and it will be the focus in this lab’s application.
Below is the circuit diagram representation of a diode:
 
![](https://i.imgur.com/5hMNafX.png)
### LEDs
Okay, all the things we’ve learned so far are interesting, but we can’t see what they do without pulling out probes and measuring stuff. Something that is fun to use are LED’s. They are light-emitting diode, which means exactly what it sounds like. They emit light, but only do if the current is flowing from the positive end to the negative end. Current cannot move in the opposite direction.
Basically, LEDs are diodes, but they emit light.

![](https://i.imgur.com/aSNfDkO.png)

## Breadboards
Now that we know some of the components we’re working with, how do we put them together? We could solder them, but what if we just want to quickly test a circuit?
This is where the breadboard shines. A breadboard lets us build a circuit easily without worrying about soldering or any other more permanent methods. We can just stick the wires in the holes of the breadboard to build whatever circuit we need.
 
![](https://i.imgur.com/WB956U5.png)

Nearly all breadboards have the layout shown above. There are positive and negative terminals that run the entire length of the board. This means that if you connect the positive (red) and negative (blue) terminals of the power supply here, you can un a wire from them at any point in that run.
The middle consists of a bunch of rows of pins, with 5 columns on the left of the center, and 5 on the right. As shown in the picture above, for each row, the 5 columns on each side are connected to themselves, but NOT each other. This lets you put one side of a device on the left and the other side on the right, and then you can connect other items to that item using the remaining 4 holes on either side. If you pay close attention to the layout of the breadboard, you can quickly build very complex circuits.

## Take a break!
Okay, that was a lot of information, and all of that's going to be useful later! Take a break, and when you're ready, come back and build your first circuit in this module!

# Application

Now it's time to put all that "book knowledge" to use. We're going to start off small, but by the end you'll have built a circuit 

## First Circuit

The first circuit is very simple, it's just powering an LED. Since LEDs are diodes, they only let current pass in one direction, so now's a good time for some trial and error. Below is the circuit schematic:

\\LED Circuit

Notice that there is a resistor in series with the LED. In forward bias (when the diode is letting current flow freely), the resistance across the LED is very small. This causes a very high current, which will quickly burn out the LED. The resistor in the circuit is used to decrease the current going through the LED. Make sure you can properly build this circuit and make the LED light up before continuing.

## Second Circuit (same as the first?)

This second circuit is very similar, but the LED is in the wrong direction. The diode is in "reverse bias" which means that it is resisting the flow of current. Look back at the first image in the workshop and remember how voltage is the "force" that drives current flow. But in this case, it's more like the "resistance" has almost completely closed off the tube, making it very difficult for any current flow.

\\LED Circuit in reverse bias

Here, the LED won't light up, and if you could measure the  current through the LED, you'd notice that there's almost no current flowing. This "valve" type of effect is an important quality of diodes, and one we'll be looking into much more soon.
