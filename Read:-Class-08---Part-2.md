# ExpressJS:

* Express is a routing and middleware web framework that has minimal functionality of its own: An Express application is essentially a series of middleware function calls. 

* Using express to launch a server/router is fairly easy.

const express = require('express');
const app = express();

// basic 'hello world' message sent 

app.get('/', function (req, res) {
  res.send('hello world')
});


