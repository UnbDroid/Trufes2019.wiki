# Formas de Alimentação

Existem 3 formas possíveis de alimentar seu BeagleBone:

* Cabo Jack
* Bateria Lipo
* Cabo Micro-USB

## Cabo Jack

O BeagleBone pode ser alimentado utilizando um conector Jack com uma fonte de 9 a 18 volts, a recomendada pela placa é de 12 volts.

Observação: O cabo jack não fornece corrente direta para os motores, então os motores não funcionarão de maneira correta se você os alimentar.

## Cabo Micro-USB

O BeagleBone pode ser alimentado pelo seu computador utilizando um cabo Micro-USB.

## Bateria Lipo

O BeagleBone tem suporte para uma bateria lipo de duas células balanceadas.

Essa bateria pode ser carregada utilizando o próprio BeagleBone, basta ligar junto do cabo jack. Ligue o BeagleBone com o cabo Jack e depois insira a bateria, você verá pelos LEDS que ela começou a carregar, e pode acompanhar o status de carregamento pelos próprios LEDS ou pelo comando `rc_battery_monitor ` 

### Cuidados com a Lipo

Observe que a voltagem de uma bateria Lipo de duas células é de 7.4 volts então, quando carregada, cada célula deve ter 3.7 volts.