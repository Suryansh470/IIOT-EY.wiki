Maintained by : [Suryansh Agarwal](https://github.com/Suryansh470)
# Generating Dynamic Graphs (Auto Updating/Scrolling Graphs)
The corresponding files are contained in ```web-apps``` folder. The server establishes connection to IoT Hub through ```iothub.js``` while the files like ```package.json``` and ```server.js``` are used to create npm environment and set environment variables and to create the server. Other files included in the ```public``` folder are the HTML, javascript and CSS files.

The HTML and CSS files are used to create an attractive presentation of the web page and also manage the positioning of each element and its properties. The ```javascripts``` folder contains the __minifed versions of the libraries__ like ```charts.min.js```, ```dsp.min.js``` etc for faster processing and no lags. The ```index.js``` file actually contains the whole code which creates the scrolling graphs. It makes objects of the Charts library and uses its auto updating feature along with axes setting and extraction of data from WebSockets.

```index.js``` also contains instances of FFT (present in dsp.min.js), which perform Fast Fourier Transform (FFT) on the vibration data and display it on another graph.  
