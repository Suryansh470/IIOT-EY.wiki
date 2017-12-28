Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Running the Repository through Azure Services
To run the repository successfully and in an easy way, we are going to take the advantage of Azure services like InternetOfThings, Enterprise Integration, Web + Mobile etc. We will make instances of these services and then configure them according to our needs and then run them with all the scripts that we have got. 
> To make instances of the services or host the code on Azure services, instructions are already provided in the tutorials section of the wiki. Here, we will just discuss the sequential order of their execution. 

* Make an instance of ```InternetOfThings > IoT hub``` in Azure and make 3 simulated devices(temperature sensor, vibration sensor, current sensor) in it. 
* Note down there connection strings and update them in the shell script file ```establish_connection.sh``` so that when you run it the connections are established and fake data is input.
* Open the corresponding .js files of the sensors and set the range or function of your fake data generation script , save and close. 
* Then, make an instance of ```Web + Mobile > Web Apps``` in Azure and host our web apps code on the server provided from the azure. To edit the hosted code, use ```Kudu Services``` by adding ```.scm``` after the name of your web apps in the domain name. After going to Kudu, go to ```site -> wwwroot``` and you can see your hosted code.
* You can change the UCL(Upper Control limits) and LCL(Lower Control Limits) of the graphs and the data by adjusting in the corresponding ```establish_connection_<xxx>.js``` file and in ```index.js``` file. 
* Then make instances of ```Enterprise Integration > Logic Apps and Service Bus``` in azure and follow instructions in tutorials on how to generate alerts.
* Now you are good to go, so after setting up the environment in VS code follow the below instructions to run the code :  
  - Move to the directory ```Data input methods```using the ```cd``` command and then in the integrated terminal run ```$ ./establish_connection.sh```. This will initiate the fake data scripts in threads so that there is no time lag and send them as input to the IoT hub.
  - Now open the ```<xxx>.azurewebsites.net``` domain to see the real time visualisation of the data on graphs and ```FFT transformation by clicking the button``` after some time. 
  - Automatic alerts will be generated if UCL or LCL is breached and the user will receive email about it. 
  - Now to see if the messages are actually been received by the hub, run ```$ node ReadDeviceToCloudMessages.js '<Azure IoT hub Connection string>'``` in your command prompt and you will see that the messages are actually received by the cloud. 
  - If you have connected raspberry pi with the IoT hub by following the instructions in the tutorial section, then just upload the ```raspberrypi-client``` directory on it and connect the physical sensor(Adafruit BME280 sensor) or if you have any other sensor then upload its library also and modify the code accordingly or if you do not have any sensor then just go into ```config.json``` file by typing in the command ```$ nano config.json``` and turn ```simulatedData: true```. 
  - Copy the connection string of the device from the Azure IoT hub and then update the shell script ```connecttoIoT.sh``` and after moving into that directory run the command ```$ ./connecttoIot.sh``` on the pi terminal.
  - Pi will start sending messages to the IoT hub and you can check the data on the web app hosted in the above steps. 
  - __Note :__ To change the simulated data being set then modify the files ```simulatedSensor.js``` and ```messageProcessor.js``` and then run the commands again.

Your IoT hub is correctly functioning with our code and now you are good to go to establish your own complex IoT network with many more physical devices.

**Note :** This Repository covers all the basic information and services that you need to know or you need to avail to set up your own IoT network.