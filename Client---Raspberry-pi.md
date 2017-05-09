# Installation
- [Raspbian](http://blog.xcoda.net/82)


# Overview

## Tutorial
- [Socket](http://blog.naver.com/PostView.nhn?blogId=cosmosjs&logNo=220714273636&categoryNo=0&parentCategoryNo=56&viewDate=&currentPage=1&postListTopCurrentPage=1&from=search)
- [Bluetooth](http://blog.naver.com/PostView.nhn?blogId=gauya&logNo=110165940453)

## Module
```js
#! /usr/bin/env node
var net = require('net');

var GPIO = require('onoff').Gpio, led1 = new GPIO(17, 'out'), led2 = new GPIO(22, 'out'), led3 = new GPIO(27, 'out');
var button1 = new GPIO(18, 'in', 'both'), button2 = new GPIO(23, 'in', 'both'), button3 = new GPIO(24, 'in', 'both');

var Bleacon = require('bleacon');
```

## GPIO Setting
```js
var GPIO = require('onoff').Gpio, led = new GPIO(23, 'out'), button = new GPIO(18, 'in', 'both');
```

## Beacon Setting
```js
Bleacon.startAdvertising('e2c56db5dffb48d2b060d0f5a71096e0', 0, 0, -59);
Bleacon.startAdvertising('abcd', 0, 0, -59);
Bleacon.startScanning();
```

## Json Object example
```js
var jsonObj = {
    type: 'raspResponse',
    username: getUser(),
    latitude: getLat(),
    longitude: getLong(),
    light: getLight()
};
```

## Structure
![q](https://github.com/RaspberryHelper/Raspberry-Helper/blob/master/img/4.JPG)