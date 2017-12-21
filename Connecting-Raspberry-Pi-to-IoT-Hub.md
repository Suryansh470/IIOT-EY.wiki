Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Raspberry Pi
The Raspberry Pi is a low cost, credit-card sized computer that plugs into a computer monitor or TV, and uses a standard keyboard and mouse. It is capable of connecting to other computers by Secure Shell Protocol (SSH) or to the cloud (IoT) through Inter-Integrated Circuit Protocol (I2C).

## Connecting Raspberry Pi to our Azure IoT Hub
As to connect it to our IoT hub, we are going to use the I2C protocol and send data or messages to the hub.
Apart from the raspberry pi, we are also going to use the an assembled Adafruit BME280 sensor to get the temperature, pressure and humidity data in the Pi. Its connection with the Pi can be found in the link.

In this tutorial, we have also showed how to install the Raspbian Operating System in the Pi.

So, instructions can be found here : [Connecting Raspberry Pi to Azure IoT Hub](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-raspberry-pi-kit-node-get-started)

To go through the code to be put in Raspberry pi (client app), refer here : [IoT hub node raspberry pi client app](https://github.com/Azure-Samples/iot-hub-node-raspberrypi-client-app)