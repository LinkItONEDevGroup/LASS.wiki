# How to get sensor data?

	mosquitto_sub -v -h gpssensor.ddns.net -t Sensors/#
		You may need to install the tool from here: http://mosquitto.org/download/

# How to visualize sensor data?
	python DataPresentation/example.py
	
You need to install [MQTT library](https://pypi.python.org/pypi/paho-mqtt), [matlabplotlib](http://matplotlib.org/api/pyplot_summary.html).
<BR>You may like to change configuration, please modify example.py. The setting data is in the "Setting" class. Here is the first example.
	
![Sensor data with time Example](https://github.com/LinkItONEDevGroup/LASS/blob/master/DataPresentation/SensorDataExample1.png)
