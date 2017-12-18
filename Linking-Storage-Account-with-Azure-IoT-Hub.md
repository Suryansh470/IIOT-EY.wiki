Maintained By : [Suryansh Agarwal](https://github.com/Suryansh470)
# Linking Storage Account with Azure IoT Hub
Azure IoT Hub services can be linked with many other services in Microsoft Azure. Among those are Storage accounts. It is basically that we create an instance of a storage account and link it with IoT hub through the concept of end-points.

Storage Accounts are really helpful since it can store massive amount of sensor data that is coming to the cloud which can be stored for further visualisation or future use for optimisation and comparisons. 

The data is actually stored in Blob containers(these are containers which store large amount of unstructured data with the time stamps and in an efficient way such that it is readable by various other Azure services used to do real time processing), where a separate file for each initiated transfer is made depicting all the data that has been received by the cloud.

These blob containers are further accessible to us by going to the Azure portal or by [Microsoft Azure Storage Explorer](https://docs.microsoft.com/en-us/azure/vs-azure-tools-storage-manage-with-storage-explorer).

The tutorial for the same can be found here : 
- [Linking Storage Account](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-store-data-in-azure-table-storage)