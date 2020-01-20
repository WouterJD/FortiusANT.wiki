

To understand the following, read [the basic formula's](https://github.com/WouterJD/FortiusANT/wiki#resistance) first.

The FortiusANT powercurve
----
FortiusANT uses a power curve that works with two reference points:
- When riding +20% (uphill=heavy), we assume a cadence of 50/minute and an applied power of 1.5 fte.
- When riding -20% (downhill = light), we assume a cadence of 100/minute and an applied power of 1 fte.

During a resistance mode exercise (e.g. using Zwift); the resistance is calculated lineairly between the two reference points which are expressed as Resistance (not power).

The reference points are calculated as follows:
- ResistanceUp = PowerUp / SpeedUp = 1.5 ftp / ( CadenceUp * Tyre * FrontS / CassetteL ) * constant
- ResistanceDown = PowerDown / SpeedDown = 1.5 ftp / ( CadenceDown * Tyre * FrontL / CassetteS ) * constant

Where Tyre is the circumference of the bicycle-wheel, FrontS is the small chainring and CassetteL is the large cassette sprocket, FrontL is the large chainring and CassetteS is the small cassette sprocket.

The Resistance for a defined grade =
ResistanceDown + ( (ResistanceUp - ResistanceDown) / (GradeUp - GradeDown) * (TargetGrade - GradeDown)
which results in a powercurve as shown below:
![20200115_195140276_iOS](https://user-images.githubusercontent.com/47486941/72687194-d7350580-3afb-11ea-8527-a4537c05ef43.jpg)
If you look at this powercurve you find the two reference points:
- Left top: -20% 100/min 200Watt
- Right bottom: +20% 50/min 300Watt

If the requested rade=0% and you ride with a cadence of 75 the required power would be 300Watt