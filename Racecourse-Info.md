The locations of the pylons are as follows (Lake Lag coordinates are the position_* variables in aux / ADAT_N and ADAT_E log entries):

The overall course tilt is -25degrees (angle of first leg relative to East)

### Start/Finish
- Lake Lag Coordinates: 150N, -96E  
- Lat, Lon: 37.423793377431593, -122.1771788187338
- Gate width: 100m (50m on either side of pylon), +35degrees relative to East  
  
Notes on the gate: you must pass from the appropriate side of the gate (opposite of triangle for start, same side as triangle for finish) to the other within the gate's boundaries (set by the angle and width of the gate)

### Pylon 1
- Lake Lag Coordinates: 47N, 125E
- Lat, Lon: 37.422867072716329, -122.1746761983266
- Turn start angle: +65 degrees (angle of airplane relative to pylon where 840 deg turn will start if traveling CW around pylon)

### Pylon 2
- Lake Lag Coordinates: -93N, -75E
- Lat, Lon: 37.421608027868750, -122.1769409867237
- Turn start angle: -55 degrees (angle of airplane relative to pylon where 840 deg turn will start if traveling CW around pylon)

Where the generating function is:
```
tilt = -25; % deg
tiltrad = tilt*deg2rad % -0.436332, radian equivalent to -25deg from E
leg = 243.84 % meter equivalent to 800ft

start.x = -96; start.y = 150;
gate_width = 50;

pylon(1).x  = round(start.x  + leg*cos(tiltrad));
pylon(1).y  = round(start.y  + leg*sin(tiltrad));
% angle is the angle in radians from which the turn will start if flying CW around pylon
pylon(1).angle = atan2(pylon(1).y - start.y, pylon(1).x - start.x) + pi/2; 

pylon(2).x  = round(pylon(1).x + leg*cos(tiltrad-2*pi/3));
pylon(2).y  = round(pylon(1).y + leg*sin(tiltrad-2*pi/3));
pylon(2).angle = atan2(pylon(2).y - pylon(1).y, pylon(2).x - pylon(1).x) + pi/2;

finish  = start;

sf_gate(1).x = start.x + gate_width/2 * cos(tiltrad - 2*pi/3) - 10*cos(tiltrad - pi/6); % 10 insignificant, just for visibility
sf_gate(1).y = start.y + gate_width/2 * sin(tiltrad - 2*pi/3) - 10*sin(tiltrad - pi/6);
sf_gate(2).x = start.x + gate_width/2 * cos(tiltrad - 2*pi/3);
sf_gate(2).y = start.y + gate_width/2 * sin(tiltrad - 2*pi/3);
sf_gate(3).x = start.x + gate_width/2 * cos(tiltrad + pi/3);
sf_gate(3).y = start.y + gate_width/2 * sin(tiltrad + pi/3);
sf_gate(4).x = start.x + gate_width/2 * cos(tiltrad + pi/3) - 10*cos(tiltrad - pi/6);
sf_gate(4).y = start.y + gate_width/2 * sin(tiltrad + pi/3) - 10*sin(tiltrad - pi/6);
```

Note that `start.x`, `start.y`, `tilt`, `gate_width`, and `leg` will be settable parameters in the unlikely case that we will need to adjust the course due to a flying site change or something similar. I will add them (as well as the pylon locations in Lake Lag coordinates and their start angles) to the aux file so that you won't have to recreate the code block above in your navigation algorithm and they can be read in simply.

# Field Boundaries #

The following code block describes the vertices of the polygon within which you must stay else you will be disqualified:

```
% BOUNDARY VERTICES IN LAT/LON
(37.423727, -122.178053)
(37.424493, -122.177015)
(37.423173, -122.174099)
(37.421206, -122.174046)
(37.421116, -122.175480)
(37.420479, -122.175395)
(37.420504, -122.176503)
(37.421163, -122.177238)
(37.421440, -122.178144)

% BOUNDARY VERTICES IN LAKE LAG COORDS (E, N)
(-173,  143)
(-82,   228)
(176,    81)
(181,  -138)
(54,   -148)
(62,   -219)
(-36,  -216)
(-101, -142)
(-181, -112)
```
These boundaries will be enforced once you are above 40 meters in altitude in either manual or auto mode (so you can turn the Pixhawk on while on the ground, but if you ever overfly the trees you will fail). Additionally, once the mission has begun you must stay between one of two flight level bands.

**Band 1: 40-60m above Lake Lag Bed**  
**Band 2: 70-90m above Lake Lag Bed**  

Be prepared and able to fly within either band. If you leave the band after the mission has started then you will be disqualified. To ensure fairness, if there are differing conditions between the two flight levels then teams will have to fly an even mixture of both.