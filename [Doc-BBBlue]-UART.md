UART são pinos de comunicação serial, isso implica que precisam se comunicar de alguma forma com o sistema operacional. Essa comunicação é feita pelas portas tty.

O BeagleBone Blue tem três UARTS, 0, 1 e 5


![](https://i.imgur.com/ZPbqzI7.png)



```js
var b = require('bonescript');

var port = '/dev/ttyO4';
var options = {
    baudrate: 9600,
    parser: b.serialParsers.readline("\n")
};

b.serialOpen(port, options, onSerial);

function onSerial(x) {
    if (x.err) {
        console.log('***ERROR*** ' + JSON.stringify(x));
    }
    if (x.event == 'open') {
       console.log('***OPENED***');
    }
    if (x.event == 'data') {
        console.log(String(x.data));
    }
}
```