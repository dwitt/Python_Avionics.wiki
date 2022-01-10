Generally the data for the CAN bus is packed little-endian meaning least significant bytes are sent first

| Message Description | ID (hex) | byte 0 | byte 1 | byte 2 | byte 3 | byte 4 | byte 5 | byte 6 | byte 7 |
|---------------------|----------|--------|--------|--------|--------|--------|--------|--------|--------|
|Airspeed, Altitude, VSI|0x28|Airspeed <br/>byte 0|Airspeed <br/>byte 1|Altitude <br/>byte 0|Altitude byte 1|Altitude byte 2|Vertical Speed <br/>byte 0|Vertical Speed<br/> byte 1|unused|
|Angle of Attack (AoA)|0x29|AoA <br/>byte0|AoA <br/>byte1|||||||
|Outside Temperature and Humidity (OAT)|0x2A|OAT<br/> (C x 10)<br/> byte 0|OAT<br/> (C x 10)<br/> byte1|Humidity %|||||
|Raw Altimeter Data STATICP|0x2B|Static Pressure<br/>(hPa x 10)<br/> byte 0|Static Pressure<br/>(hPa x 10)<br/>byte 1|Sensor Temp||||||
|||||||||||
|AHRS Orientation|0x48|Heading <br/>byte 0| Heading <br/> byte 1|Pitch <br/> byte 0|Pitch <br/> byte 1|Roll <br /> byte 0|Roll <br/> byte 1|Turn Rate<br/>byte 0|Turn Rate<br/>byte 1|
|AHRS Acceleration|0x49|Acc X<br/>byte 0|Acc X<br/>byte 1|Acc Y<br/>byte 0|Acc Y<br/>byte 1|Acc Z<br/>byte 0|Acc Z<br/>byte 1|Calib.<br/>byte 0|Calib.<br/>byte 1|

