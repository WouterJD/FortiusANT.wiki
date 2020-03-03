I have tested the algorithm as described below.
Summary: the algorithm does what it should do.

Method: bike on the Fortius, power meter on bicycle.
1. Select gear so you can run 10km/hr at a reasonable cadence.
   Manually select power 50Watt (up/down button on headunit).
   Ride untill reading from FortiusAnt and PowerMeter is stable.
   Write down power from PowerMeter (46 in table).
   -- Increase power on headunit 100, 150, 200, 250, 300 Watt.
   Repeat test.
2. Select gears for 20, 30, 40, 50 km/hr.
   Repeat test at reasonable cadence.

Test Results (Target Power in column header, result power in the table)
 ```
             50W     100W    150W    200W    250W    300W
10 km/hr    46      97      145     194     245     285
20 km/hr    50      100     145     197     245     290
30 km/hr    63      102     154     196     245     295
40 km/hr    105     120     160     210     260     305
50 km/hr    123     130     165     210     250     310
```

Conclusions:

a- 50Watt at 50km/hr gives odd readings but that's not too strange.

b- Overall measured power correponds with TargetPower.

c- Multiple measurements give different results within 5%

Tests are done intermittently and hence have different brake and tyre temperatures.


Assumption
Attempts to improve the algorithm may be useless, since it should not be more exact than the Tacx Fortius (was designed for).
After all, changing the algorythm remains empirical