## Atualizando Software

Embora existam muitas maneiras de inicializar seu BeagleBone, a melhor forema é com uma versão do sistema no seu on-board flash eMMC, desta forma evita-se a necessidade de carregar um cartão Micro-SD a todo o tempo no seu Beagle. 

Para gravar uma distro em seu BeagleBone você vai precisar dos seguintes requisitos:

* Cartão SD de pelo menos 4Gb
* [Etcher](https://etcher.io)
* [BeagleBone Image](https://beagleboard.org/latest-images)

Observe que nem todas as imagens fornecidas consomem a mesma quantidade de espaço, é importante escolher direito a imagem utilizada. Para o propósito da TRUFES foi utilizada a [imagem "IoT"](https://debian.beagleboard.org/images/bone-debian-9.5-iot-armhf-2018-10-07-4gb.img.xz), pois fornece mais espaço livre em disco e não possui inteface gráfica.

Você deve estar pensando: "Porque baixar o Etcher, o Ubuntu já tem gravador de SD". Realmente, mas você não sabe usar, e não vale a pena perder seu tempo aprendendo, o Etcher é intuitivo e funcionou em todas as vezes que eu utilizei.

### Passo 1

Baixe a imagem escolhida.

A distribuição Debian vem com as placas. O arquivo que você baixou terá uma extensão .img.xz. Esta é uma imagem comprimida de setor a setor do cartão SD.

### Passo 2

Baixe e instale o Etcher. Após a instalação insira seu Micro-SD em seu computador. Use o Etcher para gravar a imagem no seu cartão SD. O Etcher irá descomprimir a imagem de forma transparente antes de gravá-la no cartão.

### Passo 3

Ejete o seu cartão SD após a conclusão da gravação do Etcher. 

**Atenção**

Insira o cartão SD na sua placa (**DESLIGADA**), mantenha pressionado o botão SD e aplique a energia. Este botão irá alterar o modo de inicialização da ROM do processador em sua placa para evitar ele de carregar o código do flash on-board. 

Mantenha pressionado até os LEDs GR0123 começarem a piscar azul em formato de onda, após isso a distro estará sendo gravada no flash eMMC e poderá demorar um tempo de até 20 minutos. Não deslige seu BeagleBone. A gravação terminará quando o formato de onda das LEDS acabar e o seu BeagleBone iniciar de forma normal. A partir desse momento, desligue seu dispositivo e retire o cartão SD. 

## Testando a Distro e o BBBlue

Após instalação, o BeagleBone terá uma série de scripts de teste. Você pode visualizar esses comandos escrevendo `rc_` e clicando _tab_ para aparecer as opções. Execute o `rc_test_drivers`, todos devem passar.

## Referências 

* [BeagleBone Org](http://192.168.7.2/bone101/Support/BoneScript/updates/)