Maintained by :[Suryansh Agarwal](https://github.com/Suryansh470)
# Shell Scripting and Multithreading
In order to create a real time scenario in the simulation and see what are the potential problems that can occur in the IoT network, we need to implement the concept of Multithreading. 

## Multithreading
Multithreading is the ability of a central processing unit (CPU) or a single core in a multi-core processor to execute multiple processes or threads concurrently, appropriately supported by the operating system. 

In our case, we use the concept of multithreading to send the data to the IoT cloud form various simulated devices simultaneously and without any time lag. 

We implement multithreading in our machine by using the ```&``` operator which creates individual threads of the processes and execute all the listed process simultaneously through the use of a single core or in some cases of heavy processing multi-cores.

## Shell Scripting
A shell script is basically a computer program designed to be run by the terminal. Now, instead of memorising long commands or long connection strings for the device and executing them each time for beginning the simulation, we use shell scripting. 

We write the whole command with the & operator partitioning different commands and allowing multithreading. Then we generate its executable through the terminal and as soon as we execute it, it gives us the desired output as received when that command was directly run on the terminal.

__Note :__ We shouldn't make connection strings public, so we keep our .sh file protected and secured.