# How to get sensor data?

	mosquitto_sub -v -h gpssensor.ddns.net -t Sensors/#
		You may need to install the tool from here: http://mosquitto.org/download/

# How to visualize sensor data?
	python DataPresentation/example.py
	
You need to install [MQTT library](https://pypi.python.org/pypi/paho-mqtt), [matlabplotlib](http://matplotlib.org/api/pyplot_summary.html).
<BR>You may like to change configuration, please modify example.py. The setting data is in the "Setting" class. Here is the first example.
	
![Sensor data with time Example](https://github.com/LinkItONEDevGroup/LASS/blob/master/DataPresentation/SensorDataExample1.png)

# How to export to KML and show it on google my map
## Get data and export
	$ python lass.py 
	----- LASS V0.2 -----
	LASS>monitor
	LASS>export
	LASS:export>kml
You may need to have tool installed, please refer the readme section in the lass.py
## Show it on google map
[setup guide](https://support.google.com/mymaps/answer/3024836?hl=en)
<BR>example:
![KML in Google map may example](https://github.com/LinkItONEDevGroup/LASS/blob/master/DataPresentation/KmlWithMymapExample1.png)
