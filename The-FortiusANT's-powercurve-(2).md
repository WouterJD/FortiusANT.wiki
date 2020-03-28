# Introduction
For most users of FortiusANT the first step is to get the software working. As soon as task-accomplished, the second challenges poses: how to get a realistic feeling when Zwifting. In my opinion, this is the real challenge for trainer-manufacturers: how to translate "Slope or Grade" into such a resistance that it gives a realistic feeling, is doable for the cyclist and achieveable for the trainer itself.

This time I will go through the steps in a simple way and hope that it is clear for the users of FortiusANT.

# The bicycle and the rider
My bicycle has wheels with a circumference of 2.096m with it's Tacx trainer tyre mounted and has 50/34 chainring and a 15/25 cassette. The rider has an ftp of 200Watt. When riding uphill +20% the rider performs 300Watt (150%) at a cadence of 50rpm and downhill -20% the normal ftp (100%) at a cadence of 100 rpm.

These parameters are the default settings for FortiusANT (guess why) and could be set explicitly as follows:
> FortiusANT -b 2.096,50/34,15/25 -f 200 -r 150/100

# Resistance for a flat ride
If I would ride on a flat surface, I could do 30km/hr. Let's do that with a gear-ratio 50x20 which would be in the middle of the cassette. Let's assume I ride with a cadence of 100rpm.

The resistance for the FortiusBrake is calculated as `PowerInWatt * PowerResistanceFactor / Speed`.

## This setup results in the following resistance:
    Tyre = 2.096
    Grade |  Power |  Cadence |  Ratio   |  Speed |  Resistance
       0  |   200  |    100   |  50 x 20 |    31  |    2724

This resistance is realistic (for the given rider with ftp 200W and described bicycle) and allows to speed-up (higher power) or ease-down (less power). Got it?

# Simple extension to riding up/downhill

Let's extend the table to riding up=/downhill:
When riding downhill we spend less power (200...120) with an increasing cadence and uphill a bit more (200...220) with decreasing cadence and hence the speed changes as well.
But -something that is unlikely in the field- we do NOT change gears, like a fixy. We stay in 50x20. The main reason is to keep the wheelspeed as high as possible, because the brake-style trainers (like Fortius) do not work well with low wheelspeeds; the wheel starts slipping on the braking roll. Another argument could be that changing gears on a stationary bike does not make much sense; for training the cadence is more important.

## The resulting resistance table is now:
    Tyre = 2.096
    Grade |  Power |  Cadence |  Ratio   |  Speed |  Resistance
     -20  |   120  |    110   |  50 x 20 |    35  |    1485
     -15  |   140  |    108   |  50 x 20 |    34  |    1765
     -10  |   160  |    106   |  50 x 20 |    33  |    2055
     - 5  |   180  |    104   |  50 x 20 |    32  |    2357
       0  |   200  |    100   |  50 x 20 |    31  |    2724
       5  |   205  |     88   |  50 x 20 |    28  |    3190
      10  |   210  |     75   |  50 x 20 |    23  |    3813
      15  |   215  |     63   |  50 x 20 |    19  |    4684
      20  |   220  |     50   |  50 x 20 |    15  |    5991

Notes:
- Grade is the primary entry for the table
- Power and Cadence is (perhaps arbitrarily) chosen as described above
- Ratio is kept fixed
- Speed results from Tyre, Cadence and Ratio
- Resistance results from the formula `PowerInWatt * PowerResistanceFactor / Speed`

## Powercurve

The previous table is intended to get a feeling on what a powercurve is. 
If we use the outer values of the table as a reference (1485 and 5991) the curve could be translated into the following formula

     Resistance = 1485 + (5991 - 1485) / (20 - -20) * (Grade - -20)
                = 1485 + 112,65 * (Grade + 20) 
                = 3738 + 112,65 * Grade

being a lineair division based upon the two chosen reference-points at -20% and +20%.

The command-line for this formula would be
> FortiusANT -b 2.096,50/50,20/20 -f 200 -r 110/60

# Alternative 1 - use cassette
Of course we could add another element: shift through the cassette, providing the following results:

    Tyre = 2.096
    Grade |  Power |  Cadence |  Ratio   |  Speed |  Resistance
     -20  |   120  |    110   |  50 x 15 |    46  |    1114
     -15  |   140  |    108   |  50 x 16 |    42  |    1412
     -10  |   160  |    106   |  50 x 17 |    39  |    1747
     - 5  |   180  |    104   |  50 x 19 |    34  |    2239
       0  |   200  |    100   |  50 x 20 |    31  |    2724
       5  |   205  |     88   |  50 x 21 |    26  |    3350
      10  |   210  |     75   |  50 x 22 |    21  |    4194
      15  |   215  |     63   |  50 x 23 |    17  |    5387
      20  |   220  |     50   |  50 x 25 |    12  |    7490

## Powercurve
The power curve is getting steeper (R=1114 ... 7490) which will cause you will have to shift gears to maintain the required effort.


The command-line for this formula would be
> FortiusANT -b 2.096,50/50,15/25 -f 200 -r 110/60


# Alternative 2 - use cassette AND chainring
If in addition to using the cassette, the chainring is also used the effect is:

    Tyre = 2.096
    Grade |  Power |  Cadence |  Ratio   |  Speed |  Resistance
     -20  |   120  |    110   |  50 x 15 |    46  |    1114
     -15  |   140  |    108   |  50 x 16 |    42  |    1412
     -10  |   160  |    106   |  50 x 17 |    39  |    1747
     - 5  |   180  |    104   |  50 x 19 |    34  |    2239
       0  |   200  |    100   |  50 x 20 |    31  |    2724
       5  |   205  |     88   |  34 x 15 |    25  |    3519
      10  |   210  |     75   |  34 x 19 |    16  |    5327
      15  |   215  |     63   |  34 x 23 |    11  |    7923
      20  |   220  |     50   |  34 x 25 |     8  |    11014

## Powercurve
Again, the power curve gets steeper (R=1114 ... 11014) and gear-shifting will be even more necessary.
Note however that your Cadence and delivered power does NOT change; the difference is the wheel-speed and the shifting-experience.

The command-line for this formula would be
> FortiusANT -b 2.096,50/34,15/25 -f 200 -r 110/60


# The final powercurve

    Tyre = 2.096
    Grade |  Power        | Cadence |  Ratio   |  Speed |  Resistance
     -20  |  R-down * ftp |   100   |  fL x rS |        |    R-min
     -20  |  100% * 200   |   100   |  50 x 15 |    42  |    2043
     ...
      20  |  R-up * ftp   |    50   |  fS x rL |        |    R-max
      20  |  150% * 200   |    50   |  34 x 25 |     9  |    15019

And -yes, agreed- 100%ftp at grade=-20% and +150%ftp at grade=+20 is completely arbitrarily chosen!

## Powercurve
The powercurve is a lineair division from -20% to +20% with the formula:

     Resistance = R-min + ( (R-max - R-min) / (up - down) * (TargetGrade - down) ) 

## Customizations
You can influence the powercurve with the -b, -f and -r command-line parameters. The default values as used above are:
> FortiusANT -b 2.096,50/34,15/25 -f 200 -r 150/100

# Conclusion
FortiusANT's resistance is lineairly interpolated with the requested Grade between two extremes R-Min and R-Max as calculated based upon parameters as supplied on the command-line interface.

The requested power is lineair with the rider's ftp.

I hope this post assists in understanding the idea behind the powercurve and that the curve is highly customizable with the parameters -b -f and -r.

Comments and suggestions very welcome, please post an issue!
