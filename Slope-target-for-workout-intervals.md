This feature can be tested with the Chili Pepper workout which starts with a regular warmup in ERG mode and switches to Slope targets in the main interval section.

You can add Slope targets by editing the xml file of the workout. There are two options:

1. Adding `Slope` attribute to `<SteadyState/>` and `<FreeRide/>` or `OnSlope` and `OffSlope` attributes to `<IntervalsT/>`.
2. Adding `Sim` attribute to `<FreeRide/>`.

Examples:

1. ```<SteadyState Power="0.98" Slope="5.0"/>```

Will result in slope target of 5.0% grade, and power target to be reached of 98% of FTP.

2. ```<IntervalsT Repeat="10" OnDuration="40" OffDuration="20" OnPower="1.21" OffPower="0.44" OnSlope="8" OffSlope="0"/>```

Will result in 'on' slope target of 8.0% grade, and power target to be reached of 121% of FTP and 'off'slope target of 0.0% grade and power target for 44% of FTP all for 10 repeats.