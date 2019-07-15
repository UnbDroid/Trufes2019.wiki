# UART

UART são pinos de comunicação serial, isso implica que precisam se comunicar de alguma forma com o sistema operacional. Essa comunicação é feita pelas portas tty.

O BeagleBone Blue tem três UARTS: 0, 1 e 5; e um UART DSM.

A relação Porta UART, Pinagem, Porta TTY pode ser vista na tabela abaixo, observe que a tabela tem portas de todos os BeagleBones, não somente do Blue.

![](https://i.imgur.com/ZPbqzI7.png)

Observe que a tabela tem dois campos Rx, Tx. Esses são os pinos para realizar a comunicação, o Rx lê o conteúdo do seu dispositivo, enquanto o Tx escreve algum conteúdo para ele. Nem todos os dispositivos seriais utilizam ambas as portas. Vale a pena lembrar também que usualmente a conexão dos cabos é realizada de forma complementar, o Rx da placa liga no Tx do dispositivo e vice-versa.

## Exemplo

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