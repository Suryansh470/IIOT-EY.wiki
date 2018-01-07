Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Raspberry Pi Client 
The folder ```raspberrypi-client``` contain 8 files : 
* __bme280Sensor.js :__ This is the Node.js library for using Adafruit BME280 sensor which if connected to the Pi can get data and export to the IoT cloud through the use of this library.
* __config.json :__ This is the json file containing the details about the device id, I2C port, Serial number and much more.
* __connecttoIoT.sh :__ This is a shell script .sh file which contains the command to initiate the rapberry pi client. It contains the connection string of the device registered on the IoT hub.
* __index.js :__ This is the js file actually responsible for sending out messages to the IoT cloud which are further used for analysis. This file contains instances of the ```messageProcessor.js``` file and uses it to get the message from different files.
* __messageProcessor.js :__ This contains the instances of the ```simulatedSensor.js``` and ```bme280Sensor.js``` and uses either of them according to the boolean value stored in ```config.json``` and after obtaining message data from the corresponding file, stringifies it and then export to index.js.
* __package.json :__ This is the json file which is needed to initiate the npm environment and set the environment variables.
* __simulatedSensor.js :__ This is the js file which is used if we want to use simulated data in our client. This creates its data and export to ```messageProcessor.js``` which further sends it to appropriate files and nodes. 