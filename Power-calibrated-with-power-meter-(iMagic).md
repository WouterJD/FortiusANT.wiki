# The test and the results
@yegorvin has performed a performance calibration test using his iMagic and a powermeter.

The test is performed as follows:
- FortiusANT is operated in manual mode (-m flag), modifying the power from 10...250 in 10 Watt steps.
- The power as selected is transferred directly to the iMagic (Resistance = TargetPower) without intermediate formula. (The code is changed for this)

Results of the test are:
 ```
Res     10km/H  20km/H  30km/H  40km/H
10      32      85      140     190
20      32      85      140     190
30      32      85      140     190
40      32      89      140     190
50      32      89      140     210
60      34      93      150     
70      35      100     160     
80      38      105     170     
90      40      112     193     
100     42      128     210     310
110     48      139     230     
120     50      142     235     
130     50      145     245     
140     52      152     250     
150     58      162     265     ~410
160     60      180     285     
170     65      190     310     
180     68      198     332     
190     70      207     340     
200     72      207     365     ~550
210     72      210     370     
220     75      210     390     
230     75      210     390     
240     75      210     390     
250     75      210     390     
 ```
The power curve of the iMagic is as show below, where the range R=50...200 seems quite lineair.
![image](https://user-images.githubusercontent.com/47486941/76101245-6aec6380-5fce-11ea-89c3-81fe627a4a7a.png)

# Convert Resistance to Power formula's
The assumption is that `Power = a * Resistance + b`, (Three formula's, one for each speed).
So we have the following formula's
 ```
Speed = 10:  32 =  50 a + b
             72 = 200 a + b ==> P10 = R * 0.27 + 19
        20:  89 =  50 a + b
            207 = 200 a + b ==> P10 = R * 0.78 + 50
        30: 140 =  50 a + b
            365 = 200 a + b ==> P10 = R * 1.50 + 65
 ```            
So we could create the function as follows:
 ```
    Function Resistance2PowerLegacy(Resistance, Speed) As Double
        If Speed = 30 Then
            Resistance2PowerLegacy = Resistance * 1.50 + 65
        ElseIf Speed = 20 Then
            Resistance2PowerLegacy = Resistance * 0.78 + 50
        ElseIf Speed = 10 Then
            Resistance2PowerLegacy = Resistance * 0.27 + 19
        End If
    End Function
 ```
A good formula for the constants 65, 50 and 19 is `2.2 * Speed` and validation shows that it's good enough.

But there is no lineair solution for 1.50, 0.78 and .27, so let's go for F = ax2 + bx + c (where x=Speed)
 ```
    0.27 = 100 a + 10 b + c
    0.78 = 400 a + 20 b + c
    1.50 = 900 a + 30 b + c  ==> F = 0.001543 Speed2 + 0.0001848 * Speed + 0.1058
                             <==>     Speed2 / 648    + Speed / 5411 + 0.1058
 ```
and the final formula then becomes:
 ```
    Function Resistance2PowerLegacy(Resistance, Speed) As Double
        Resistance2PowerLegacy = Resistance * (Speed * Speed / 648 + Speed / 5411 + 0.1058) + 2.2 * Speed
    End Function
 ```    
To check:
 ```
    S = 10, R =  50; P =  50 * (10 * 10 / 648 + 10 / 5411 + 0.1058) + 2.2 * 10 =  35
            R = 200; P = 200 * (10 * 10 / 648 + 10 / 5411 + 0.1058) + 2.2 * 10 =  74

    S = 20, R =  50; P =  50 * (20 * 20 / 648 + 20 / 5411 + 0.1058) + 2.2 * 20 =  80
            R = 200; P = 200 * (20 * 20 / 648 + 20 / 5411 + 0.1058) + 2.2 * 20 = 190

    S = 30, R =  50; P =  50 * (30 * 30 / 648 + 30 / 5411 + 0.1058) + 2.2 * 30 = 141
            R = 200; P = 200 * (30 * 30 / 648 + 30 / 5411 + 0.1058) + 2.2 * 30 = 366
 ```

With the Powermeter-measured and Formula-calculated values into one graph, the result is as shown and close enough to be used (or at least tested):
![image](https://user-images.githubusercontent.com/47486941/76105488-5364a900-5fd5-11ea-9465-052deca914da.png)

# Code for Resistance2Power
 ```
def Resistance2Power(Resistance, SpeedKmh):
    global LegacyProtocol

    if LegacyProtocol:
        return round(Resistance * (SpeedKmh* SpeedKmh / 648 + SpeedKmh / 5411 + 0.1058) + 2.2 * SpeedKmh, 1)
    else:
        WheelSpeed = Speed2Wheel(SpeedKmh)
        return round(Resistance / PowerResistanceFactor * WheelSpeed, 1)
 ```
# code for Power2Resistance(PowerInWatt, SpeedKmh, Cadence)
It's the inverse function and the algorithm then is:
 ```
Resistance2PowerLegacy        = Resistance * (SpeedKmh * SpeedKmh / 648 + SpeedKmh / 5411 + 0.1058) + 2.2 * SpeedKmh

<==> PowerInWatt              = Resistance * (SpeedKmh * SpeedKmh / 648 + SpeedKmh / 5411 + 0.1058) + 2.2 * SpeedKmh
<==> PowerInWatt- 2.2 * Speed = Resistance * (SpeedKmh * SpeedKmh / 648 + SpeedKmh / 5411 + 0.1058)
==>  Resistance               = (PowerInWatt - 2.2 * SpeedKmh) / (SpeedKmh* SpeedKmh / 648 + SpeedKmh/ 5411 + 0.1058)
 ```



# Feedback
Looking forward to feedback from real-life!





