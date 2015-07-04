To get help in the CLI, just type "help". so easy!

	$ python lass.py 
	----- LASS V0.2 -----
	LASS>help
	
	Documented commands (type help <topic>):
	========================================
	about  export  help  monitor  quit  setting
	
	LASS>about
	----- LASS V0.2 -----
	
	LASS>setting
	LASS:setting>help
	
	Documented commands (type help <topic>):
	========================================
	deviceid  help  quit  show  topic
	
	LASS:setting>help deviceid
	 Setting for MQTT device_id
	        deviceid [deviceid]
	        ex: deviceid LASS-Example
	
	LASS:setting>help show
	 Show current setting
	        ex: show 
	
	LASS:setting>help topic
	 Setting for MQTT topic
	        topic [topic_name]
	        ex: topic Sensors/#
	
	LASS:setting>quit
	LASS>help
	
	Documented commands (type help <topic>):
	========================================
	about  export  help  monitor  quit  setting
	
	LASS>help monitor
	 monitor sensor data
	         
	LASS>export
	LASS:export>help
	
	Documented commands (type help <topic>):
	========================================
	help  kml  quit
	
	LASS:export>help kml
	 export to KML.
	        kml [filename]
	        ex: kml lass.kml
