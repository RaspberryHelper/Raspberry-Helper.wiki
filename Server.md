# Installation
- [Node.js](https://nodejs.org/ko/download/package-manager/)

# Overview

## Tutorial
- [Node.js](https://www.tutorialspoint.com/nodejs/)
- [GCM](http://www.icelancer.com/2015/02/google-cloud-messaging-gcm-1.html)
- [MongoDB](https://www.npmjs.com/package/mongoose)
- [TCP/IP](https://socket.io/get-started/chat/)

## Module
```js
var net = require('net');
var mongoose = require('mongoose');
var gcm = require('node-gcm');
var fs = require('fs');
var spawn = require('child_process').spawn;
var iconv = require('iconv-lite');
```

## Package
```js
{
  "name": "noder",
  "version": "1.0.0",
  "description": "",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "engines": {
    "node": "0.10.x"
  },
  "author": "hong",
  "license": "ISC",
  "dependencies": {
    "net": "*",
    "mongoose": "*",
    "node-gcm": "*",
    "os": "*"
  }
}
```

## Server initialize
```js
var server = net.createServer(function(socket) {
    console.log("#red[Client connected to the server with ip: " + socket.remoteAddress + "]");

    socket.on("error", function(error) {
        console.log("error" + error);
    });
    socket.on("close", function() {
        console.log("#red[Client has disconnected" + socket.remoteAddress + "]");
    });
}
```

## Start
To execute server : 'node app.js'
To exit server : 'ctrl + c'
