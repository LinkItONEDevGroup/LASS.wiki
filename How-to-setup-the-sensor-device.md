# Hardware you need
	
[LinkItONE](http://shop.robotkingdom.com.tw/iot/linkit-one.html)
<BR>[LinkItONE Starter kit](http://shop.robotkingdom.com.tw/iot/grove-starter-kit-for-linkit-one.html) - (Optional) 
<BR>Sensors - ( Sound sensor as example included in the starter kit, used your own sensor )
	
# Software you need
[LinkItONE SDK]( https://labs.mediatek.com/site/global/developer_tools/mediatek_linkit/sdk_intro/index.gsp )
	
# Bring up by steps

	Setup the hardware
		Connect wifi/gps antenna
		Connect sensors to A1 ( you can change the PIN to whatever you like )
		Connect the battery (Optional)
	
	Using LinkItONE SDK to modify Device_LinkItONE/LASS/LASS.ino
		
		Modify WIFI_SSID, WIFI_PASS, DEVICE_ID, MQTT_TOPIC
			For detail, please refer the comments in the code
		Customize SENSOR_PIN and related sensor code if you use different sensors.
		
	Compile/Upload the code into your device
