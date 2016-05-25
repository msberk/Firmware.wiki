There are several new parameters which you now have access to for mission setup. Most you will not need to modify, but some you will need to change depending on the specifics of your mission.

##### Parameters you will need to choose:
- *AA_ALT_MIN* [m] - Minimum allowable altitude for your flight window. Depending on what is required, may be 40 or 70. This is compared against your GPS altitude, not barometric.
- *AA_ALT_MAX* [m] - Maximum allowable altitude for your flight window. Depending on what is required, may be 60 or 90. This is compared against your GPS altitude, not barometric.
- *AA_TEAM* [int] - Set to your team number

##### Parameters which you should not change
- *parameter* [unit] [default value]
- *AAMIS_SPOS_N* [m] [150] - North Lake Lag coordinate for the start pylon
- *AAMIS_SPOS_E* [m] [-96] - East Lake Lag coordinate for the start pylon
- *AAMIS_RAD_KPT* [m] [5] - Radius of keepout zone from pylon
- *AAMIS_TILT* [deg] [-25] - Angle (relative to east, positive CCW) of first leg of course
- *AAMIS_LEG_LEN* [m] [243.84] - Length of each leg of course
- *AAMIS_GTE_WID* [m] [50] - Width of start/finish gate
- *AAMIS_CTR_LAT* [m] [37.4224444] - Latitude of center of Lake Lag coordinate system
- *AAMIS_CTR_LON* [m] [-122.1760917] - Longitude of center of Lake Lag coordinate system
- *AAMIS_CTR_ALT* [m] [40] - Altitude above MSL of Lake Lag ground level
- *AAMIS_FSTART* [bool] [0] - Forces one to always be "In Mission," used for debugging the mission
- *AAMIS_DEBUG* [bool] [0] - Activates a bunch of telemetry downlink used for debugging the mission
- *AAMIS_MIS_FAIL* [bool] [1] - Activates whether or not a mission failure ends the current mission

