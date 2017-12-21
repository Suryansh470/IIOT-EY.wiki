Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Setting up Alerts and Alert Emails through Azure Logic Apps and Service Bus
Azure Logic Apps and Service Bus are the Enterprise Integration Services offered by Microsoft Azure. 

We will be using Logic Apps and Service Bus to check if the message properties have their UCL or LCL alert ```true``` or ```false```. And if ```true```, we will be sending Emails to the user stating that UCL or LCL is breached. 

To set up Alerts and Mailing service through SMTP, follow below instructions : [Setting up Alerts and SMTP service](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-monitoring-notifications-with-azure-logic-apps)

__Note : The UCL or LCL alert is added in the message properties from the device client app running on the connected device or in the establish_connection script in case of simulated device.__