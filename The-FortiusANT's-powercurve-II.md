# Introduction
For most users of FortiusANT the first step is to get the software working. As soon as task-accomplished, the second challenges poses: how to get a realistic feeling when Zwifting. In my opinion, this is the real challenge for trainer-manufacturers: how to translate "Slope or Grade" into such a resistance that it gives a realistic feeling, is doable for the cyclist and achieveable for the trainer itself.

This time I will go through the steps in a simple way and hope that it is clear for the users of FortiusANT.

# The bicycle and the rider
My bicycle has wheels with a circumference of 2.096m with it's Tacx trainer tyre mounted and has 50/34 chainring and a 15/25 cassette. The rider has an ftp of 200Watt.

These parameters are the default settings for FortiusANT (guess why) and could be set explicitly as follows:
> FortiusANT -b 2.096,50/34,15/25 -f 200

# Resistance for a flat ride
If I would ride on a flat surface, I could do 30km/hr. Let's do that with a gear-ratio 50x20 which would be in the middle of the cassette. This allows to gear-up to 50x15 or gear-down to 50x25. Let's assume I ride with a cadence of 100rpm.
The resistance for the FortiusBrake is calculated as `PowerInWatt * PowerResistanceFactor / Speed`.

## This setup results in the following resistance:
    Tyre = 2.096  |  Grade =   0%  |  Power = 200W  |  Cadence = 100 rpm  |  Ratio = 50x20  |  Speed = 31km/hr  |  R=2724

This resistance is realistic (for the given rider with ftp 200W and described bicycle) and allows to speed-up (higher power) or ease-down (less power). Got it?

# Simple extension to riding up/downhill

Let's extend the table to riding up=/downhill:
When riding downhill we spend less power (200...120) with an increasing cadence and uphill a bit more (200...220) with decresing cadence and hence the speed changes as well.
But -something that is unlikely in the field- we do NOT change gears, like a fixy. We stay in 50x20. The main reason is to keep the wheelspeed as high as possible, because the brake-style trainers (like Fortius) do not work well with low wheelspeeds; the wheel starts slipping on the braking roll. Another argument could be that changing gears on a stationary bike does not make much sense; for training the cadence is more important.

## The resulting resistance table is now:
    Tyre = 2.096  |  Grade = -20%  |  Power = 120W  |  Cadence = 110 rpm  |  Ratio = 50x20  |  Speed = 35km/hr  |  R=1485
    Tyre = 2.096  |  Grade = -15%  |  Power = 140W  |  Cadence = 108 rpm  |  Ratio = 50x20  |  Speed = 34km/hr  |  R=1765
    Tyre = 2.096  |  Grade = -10%  |  Power = 160W  |  Cadence = 106 rpm  |  Ratio = 50x20  |  Speed = 33km/hr  |  R=2055
    Tyre = 2.096  |  Grade = - 5%  |  Power = 180W  |  Cadence = 104 rpm  |  Ratio = 50x20  |  Speed = 32km/hr  |  R=2357
    Tyre = 2.096  |  Grade =   0%  |  Power = 200W  |  Cadence = 100 rpm  |  Ratio = 50x20  |  Speed = 31km/hr  |  R=2724
    Tyre = 2.096  |  Grade =   5%  |  Power = 205W  |  Cadence =  88 rpm  |  Ratio = 50x20  |  Speed = 28km/hr  |  R=3190
    Tyre = 2.096  |  Grade =  10%  |  Power = 210W  |  Cadence =  75 rpm  |  Ratio = 50x20  |  Speed = 24km/hr  |  R=3813
    Tyre = 2.096  |  Grade =  15%  |  Power = 215W  |  Cadence =  63 rpm  |  Ratio = 50x20  |  Speed = 20km/hr  |  R=4684
    Tyre = 2.096  |  Grade =  20%  |  Power = 220W  |  Cadence =  50 rpm  |  Ratio = 50x20  |  Speed = 16km/hr  |  R=5991



















