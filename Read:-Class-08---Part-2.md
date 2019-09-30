# ExpressJS:

* Using express to launch a server/router is fairly easy.

const express = require('express');
const app = express();

// basic 'hello world' message sent 

app.get('/', function (req, res) {
  res.send('hello world')
});


