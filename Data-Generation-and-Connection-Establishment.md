Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Data Generation And Connection Establishment
In order to do simulation, we need to have fake data generation scripts which create a connection between our IoT Hub and the simulated device and send data simultaneously. In our code, we have created data generation and connection establishment scripts in Node.js programming language which when run connect our simulated device with the Hub through device connection string, input through the terminal for security purposes. 

__NOTE :__ Connection strings are not made public because anybody then manipulate the data going to our hub and send erroneous or bogus data onto the IoT cloud. 

Explaining our code, we move into ```Data input methods``` folder and and see 6 files (3 folders, 2 js files and 1 .sh file)
* __Electricity Current Sensor :__ This folder contains the script file ```establish_connection_current.js``` to connect a simulated current sensor to our hub and send fake data which is of the form ```Mean +- Deviation``` and thus lies in the range ```(Mean -
 Deviation, Mean + Deviation)```
* __Temperature Sensor :__ This folder contains the script file ```establish_connection_temperature.js``` to connect a simulated temperature sensor to our hub and send fake input data which is of the form same as above.
* __Vibration Sensor :__ This folder contains the script file ```establish_connection_vibration.js``` to connect a simulated vibration sensor to our hub and send fake input data which is of the same form as above. 
* __Establish_connection_SAS_certificate.js :__ This is the script file which implements the SAS security enhancement in our connection. This file is a mere template and can be customised to generate other scripts connecting devices.
* __Establish_connection_x509.js :__ This is the script file which implements X.509 certification in our connection which is very advanced security in our device connection to the IoT Hub. This is also a template and can be customised easily to give scripts for connecting other physical devices.
* __Establish_connection.sh :__ This is the shell script file. Further Explaination about this file and the concept used in generating it can be found [here](https://github.com/Suryansh470/IIOT-EY/wiki/Shell-Scripting-and-Multithreading).