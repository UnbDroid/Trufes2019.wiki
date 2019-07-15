![](https://camo.githubusercontent.com/61c12978774d8852269b28ed0724f302bd8c9fbf/68747470733a2f2f7777772e72656e61697373616e6365726f626f746963732e636f6d2f6173736574732f696d616765732f426c756550696e732e6a7067)

## Pinos

Todos os pinos podem ser vistos na imagem, com o que cada um significa. Mantenha em mente que todos os pinos podem ser configurados de diferentes formas. A tabela de relação pino-configuração, bem como sua devida nomeclatura na placa pode ser encontrada no [Github do BeagleBone](https://github.com/beagleboard/beaglebone-blue/blob/master/BeagleBone_Blue_Pin_Table.csv)

Pela linha de comando você pode analisar todos os pinos da sua placa utilizando o comando:

`show-pins`

E para realizar algum tipo de filtragem, você pode concatenar com o comando grep e o que você quer encontrar:

`show-pins | grep UT`

O resultado deve ser algo semelhante a este:

```
UT5.4                             48 fast    down 4 uart 5 txd       serial@481aa000 (pinmux_uart5_pins)
UT5.3                             49 fast rx  up  4 uart 5 rxd       serial@481aa000 (pinmux_uart5_pins)
UT0.3                             92 fast rx  up  0 uart 0 rxd       serial@44e09000 (pinmux_uart0_pins)
UT0.4                             93 fast    down 0 uart 0 txd       serial@44e09000 (pinmux_uart0_pins)
UT1.3                             96 fast rx  up  0 uart 1 rxd       ocp/P9_26_pinmux (pinmux_P9_26_uart_pin)
UT1.4                             97 fast rx  up  0 uart 1 txd       ocp/P9_24_pinmux (pinmux_P9_24_uart_pin)
```

Após escolher o pino que você quer trabalhar, caso necessário você pode mudar a configuração usando o comando:

`config-pin`

## Encoder

Na figura acima, os encoders estão identificados como "4 Quadrature encoder inputs", e ao lado de cada encoder tem o número referente àquela entrada. No caso do BeagleBone Blue, são 4 encoders, cada um com 4 entradas. Seguindo a imagem, da esquerda para a direita temos: Sinal B, Sinal A, Alimentação e Ground.

## Motores

O BeagleBone Blue suporta quatro motores, que podem ser conectados nas entradas "DC Motors" que são drivers de motores e estão na parte inferior direito da imagem. Os motores também estão enumerados de 1 a 4.


