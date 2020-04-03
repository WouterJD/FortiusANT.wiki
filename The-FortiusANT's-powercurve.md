Zwift (or similar Cycling Training Programs, CTP's) send commands to the Fitness Equipment (FE) as percentual slope. The FE must convert this to a resistance and FortiusANt does that, using a powercurve.
To understand the following, read [the basic formula's](https://github.com/WouterJD/FortiusANT/wiki#resistance) first.

## Starting points
While studing the subject, the following starting points are detected:
- The wheelspeed is not relevant, which is confirmed by the newer direct-drive trainers (there is no wheel) as well as the behaviour of CTP's that use the applied power from the FE and calculate the speed using their own internal algorithm
- A zero or negative resistance for slopes of 0% or less (downhill) is impractical. In real life you will enjoy the ride, keeping your legs still and riding downhill. But on a virtual downhill, you would not sit still and enjoy... In real life you will even try to apply force, trying to speed-up even more untill you reach your maximum cadence.
- Using a standard formula to calculate the required power to ride uphill (power = f(Slope, Speed, Weigth) leads to impractical required resistances since the Fortius wheel tends to slip at low speed with high Resistance.

## The FortiusANT powercurve
FortiusANT uses a power curve that works with two reference points:
- When riding +20% (uphill=heavy), we assume a cadence of 50/minute and an applied power of 1.5 fte.
- When riding -20% (downhill = light), we assume a cadence of 100/minute and an applied power of 1 fte.

During a resistance mode exercise (e.g. using Zwift); the resistance is calculated lineairly between the two reference points which are expressed as Resistance (not power). So for a slope the Resistance is calculated and the Power can be varied by increasing/decreasing the cadence and/or changing gears.

To be able to calculate the Resistance, the Speed is required (Power = Resistance * Speed). The Speed is different per bicycle; with a cadence of 100/min a bicycle with 50x10 ratio has a higher speed than a bicycle with 50x15 ratio.

The reference points are calculated as follows:
>     ResistanceUp = PowerUp / SpeedUp
>                  = 1.5 ftp / ( CadenceUp * Tyre * FrontS / CassetteL ) * constant.
>     ResistanceDown = PowerDown / SpeedDown
>                    = 1.0 ftp / ( CadenceDown * Tyre * FrontL / CassetteS ) * constant.

Where Tyre is the circumference of the bicycle-wheel, FrontS is the small chainring and CassetteL is the large cassette sprocket, FrontL is the large chainring and CassetteS is the small cassette sprocket.

The Resistance for a defined grade is calculated as follows:
>     ResistanceDown + ( (ResistanceUp - ResistanceDown) / (GradeUp - GradeDown) * (TargetGrade - GradeDown)

and this results in a powercurve as shown below:
![20200115_195140276_iOS](https://user-images.githubusercontent.com/47486941/72687194-d7350580-3afb-11ea-8527-a4537c05ef43.jpg)
If you look at this powercurve you find the two reference points:
- Left top: -20% 100/min 200Watt
- Right bottom: +20% 50/min 300Watt

If the requested grade=0% and you ride with a cadence of 75 the required power would be 300Watt.

## The FortiusANT command line parameters
To be able to calculate the powercurve the following inputs are required:

- ftp; the functional threshold power of the rider
- the tyre circumference
- the largest and smalles chainring sizes
- the largest and smallest cassette sprockets
- the power when riding uphill and downhill

FortiusANT accepts these inputs on the command line:
-b 2.096,50/34,15/25 -f 200 -r 150/100

### A simple example with a fixed gear bike
Let's start with a simple example: -b 2.096,50/50,15/15 -f 200 -r 150/100
Which means we are riding a single-speed bicycle

When riding uphill (+20%) at 50rpm we have to produce 200Watt and
when riding downhill (-20%) at 100rpm we have to produce 100Watt.

As explained, the Resistance is set as interpolation between those points.
The Resistance is fixed and hence the power varies with the cadence.

Note that, if your bicycle is not a fixy really but has a 11-35 cassette, you can also vary the required power by changing gears.

### An example with a compact and real cassette
You could also define: -b 2.096,50/34,15/25 -f 200 -r 150/100, having a compact with a real cassette.

Required powers and resistance are equal to the example above, but now gear-changing is **required** to be able to achieve the required targets.

### Try it yourself
Download [FortiusANT - Powercurve.xlsm](https://github.com/WouterJD/FortiusANT/blob/master/FortiusANT%20-%20Powercurve.xlsm) and experiment with the powercurve interactively!

### Other sources:
Read [here](https://zwiftinsider.com/trainer-difficulty-on-descents/?utm_medium=push&utm_course=onesignal) what Zwift says about decents.

### Step plan
My suggestion: experiment with this powercurve (-b -f and -r parameters).

Step 1: define -b and -f according to reality

Step 2: start with a "fixy" to see what happens to Zwift without changing gears

Step 3: experiment with -r to see what happens when the powercurve is tilted

Step 4: when Zwifting (grade mode) use the up/down buttons for +10%/-10% resistance change.

## "Digital gearbox"
After having set all options for an optimal powercurve it may still be that the resistance feels too soft/hard for a specific grade in Zwift. That's where the digital gearbox comes in.
Use the up/down arrows on the headunit (in grade mode) to increment/decrement the resistance with 10%.

So if Zwift tells FortiusANT to ride up with 10%, resulting in a resistance of 2000 representing a power of 150Watt (purely hypothetical figures), the up-button causes resistance to go to 2200 (165Watt) and the down-button causes resistance to go to 1800 (135Watt).

## Conclusion
Even though the implemented power-curve can be argued and the question "Why does FortiusANT needs these parameters where other trainers do not" the powercurve appears functional in practice.

Post your experiences as issues; I'm curious what happens in the Zwift/Rouvy world and suggestions for improvement are welcome.