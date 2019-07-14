## Formas de conexão

### USB
Se conectado via USB, um adaptador de rede deve aparecer no seu computador. Seu Beagle deve estar executando um servidor DHCP que fornecerá ao seu computador um endereço IP 192.168.7.1 ou 192.168.6.1, dependendo do tipo de adaptador de rede USB suportado pelo sistema operacional do seu computador. Seu Beagle reservará 192.168.7.2 ou 192.168.6.2 para si mesmo.

### WiFi

Se o seu Beagle inclui WiFi, existirá um ponto de acesso chamado "BeagleBone-XXXX", onde "XXXX" varia entre as placas. A senha do ponto de acesso é padronizada como "BeagleBone". Seu Beagle deve estar executando um servidor DHCP que fornecerá ao seu computador um endereço IP no intervalo 192.168.8.x e reservará 192.168.8.1 para ele mesmo.

Se o seu Beagle estiver conectado à sua rede local (LAN) via Ethernet ou WiFi, ele utilizará o mDNS para se transmitir para o seu computador. Se o seu computador suporta mDNS, você deve ver seu Beagle como beaglebone.local. Várias placas BeagleBone na mesma rede adicionarão um sufixo, como beaglebone-2.local.

## Onde Conectar?

Usando o Chrome ou o Firefox, navegue até o servidor da web em execução na sua placa, com o IP referente ao tipo de conexão e sistema operacional. Ele carregará uma pagina web, mostrando documentação base e exemplos.

No topo da sua pagina a seguinte mensagem deve aparecer.

![](https://i.imgur.com/206v5MO.png)

### Cloud9 IDE

A Cloud9 IDE é a ferramenta que utilizaremos para programar o BeagleBone, é a forma mais intuitiva e simples de programar. Para acessa-la, identifique o IP de acesso corretamente na tabela abaixo e adicione a porta 3000 no fim.

Sua URL deve ficar da seguinte forma:

`http://ip:3000/`


### SSH

Para conectar com o 'ssh' com a imagem fornecida, o nome de usuário é 'debian' e a senha é 'temppwd'.

Logo o seguinte comando precisa ser executado:

`ssh debian@ip`

## Resumo Endereço de IP por Sistema

| IP Address         | Connection Type | Operating System |
|--------------------|-----------------|------------------|
| 192.168.7.2        | USB             | Windows          |
| 192.168.6.2        | USB             | MacOS X, Linux   |
| 192.168.8.1        | WiFi            | all              |
| beaglebone.local   | all             | mDNS enabled     |
| beaglebone-2.local | all             | mDNS enabled     |

## Drivers

Com as imagens mais recentes, não deve ser mais necessário instalar drivers para o sistema operacional para fornecer acesso de rede via USB ao seu Beagle. Caso você esteja executando uma imagem antiga, um sistema operacional antigo ou precise de drivers adicionais para acesso serial a placas mais antigas, os links para os drivers antigos estão abaixo.

| Operating System | USB Drivers    |
|------------------|----------------|
| Windows (64-bit) | [64-bits](https://beagleboard.org/static/Drivers/Windows/BONE_D64.exe)      |
| Windows (32-bit) | [32-bits](https://beagleboard.org/static/Drivers/Windows/BONE_DRV.exe)      |
| Mac OS X         | [Network](https://beagleboard.org/static/Drivers/MacOSX/RNDIS/HoRNDIS.pkg) & [Serial](https://beagleboard.org/static/Drivers/MacOSX/FTDI/EnergiaFTDIDrivers2.2.18.pkg) |
| Linux            | [mkudevrule.sh](https://beagleboard.org/static/Drivers/Linux/FTDI/mkudevrule.sh)  |