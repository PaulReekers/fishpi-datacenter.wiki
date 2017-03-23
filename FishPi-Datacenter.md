The FishPi Datacenter is a project about monitoring a fishtank. To create this FishPi Datacenter we use a Raspberry PI, Air and wanter temperature sensor's and a website to show this information.

**Hardware you need:**
- RaspberryPI
- Water temperature sensor (DS18B20)
- Air temperature sensor (DS18B20)
- (optional) leds or lights to trigger from monitoring-website or facebook-messenger bot.
- Some cables to hook it all together

**Software you need:**
- Webserver with PHP installed.
- Laravel application for facebook webhook, temperature API and monitoring-website (included in the codebase)
- RMQP server for pushing messages to the RaspberryPI for executing commands like turning on leds or lamps (included in the codebase)
- Python scripts for the RaspberryPI for sending data to the webserver (included in the codebase)
- Python scripts for connecting to the RMQP-server for running commands on the Raspberry PI

**Accounts you need or could use:**
- Facebook page / application to setup the Facebook messenger bot
- API.AI account for self learning natural language support for the messenger bot