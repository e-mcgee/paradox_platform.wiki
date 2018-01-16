# Paradox alarm homebridge platform

I have tested on my Paradox MG5050 v4 and IP100.  It also seems to work with IP150.

The code is based on Tertiush Python scripts, as well as several sample homebridge accessories/platforms I could find.

The Garage Door Opener code controlling the Paradox PGM's is based on code I adopted from a Raspberry Pi Garage Door Opener I found.

The plugin requires homebridge version 0.4.36 or higher.

I also fixed the initial state of the alarm and all zones.  They are read and updated directly after homebridge is started the first time.

The plugin works on the principle that the platform logs into the alarm every 10 seconds and reads the status of the alarm and zones. If the states are received correctly, homebridge is updated with the new statuses.

The plugin supports the following paradox accessories:
1) The alarm (only 1 partition at this stage).
2) Contact sensor.
3) Motion sensor.
4) PGM's (modelled as a gate opener).

It currently supports only the first partition, and 32 zones.  Contact and Motion sensors are directly mapped to similar zones and can be named. They will appear in HomeKit with these names.

Gate openers require a contact sensor zone to indicate whether the door is open or closed.

The platform config items are:
"platform": "<Platform name e.g. Paradox>",
"ip": "<x.x.x.x>",
"port": <Port number>, (this is normally 10000)
"password": "<your alarm password>",

These should be obvious and will need to match your setup.

The config for the various accessories on the platform are configured in the your config file.

## Alarm
It models the HomeKit Security system. At this stage it only takes the config item "type" and value "Alarm" and nothing else. It only supports one partition.  There should only be one Alarm configured at this stage. In future the config will include a partition number as well.

## Contact sensor
It models a contact sensor in HomeKit. There can be multiple contact sensors configured.  The config items are:
"name": "<contact sensor name>",
"type": "Contact Sensor",
"zone": <alarm zone number> (please remember zone numbering starts at 0)

## Motion sensor
It models a motion sensor in HomeKit. There can be multiple motion sensors configured.  The config items are:
"name": "<motion sensor name>",
"type": "Motion Sensor",
"zone": <alarm zone number> (please remember zone numbering starts at 0)

## Garage Door Opener
It models a garage door opener in HomeKit. There can be multiple garage door openers configured.  The door matches a PGM number that will open/close the door, and a contact sensor alarm zone that indicates whether the door is open or closed.   It also includes a time period that it takes to open or close the door. It can also be used for gate openers. The config items are:
"name": "<garage door or gate name",
"type": "Garage Door",
"zone": <alarm zone number> (please remember zone numbering starts at 0),
"pgm": <alarm PGM number> (please remember PGM numbering starts at 0),
"doorOpensInSeconds": <number of seconds to open or close>

Please note:
The maximum password length is 16 characters.
I have not yet implemented 2 partition code as I cannot test on my setup.  This is still in the backlog to do.