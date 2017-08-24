# Server:
***
In order to start the server on IP: 91.219.68.208, the following things need to be performed. This also has to be done if the server is reseted or if an updated is uploaded to the server. First connect to the server and in the command line navigate to the **server** folder, which contains the **express-server.js** file. 
To run it once as long as the connection to the server is open, type:
<br/>
`sudo nodemon express-server.js`
<br/>
To run the server forever, the package "forever" is used (server is running even if connection to server is closed form commandline):
<br/>
`sudo forever start express-server.js`
<br/>
The last command stop the forever package in order to shut the server down.
<br/>
`sudo forever stop express-server.js`
<br/>


