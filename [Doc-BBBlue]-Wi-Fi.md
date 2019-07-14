## Conectando seu BBBlue na Rede

Programar no seu BeagleBone sem que ele esteja conecatado à internet pode ser uma tarefa árdua. Então larga de preguiça e conecte no Wi-Fi disponível.

Para isso primeiro conecte no seu BBBlue da sua forma preferida (SSH ou Cloud9). Na linha de comandos digite:

`sudo connmanctl`

Isso abrirá um modo para você poder configurar o Wi-Fi. Após isso os seguintes comandos precisam ser escritos

* `enable wifi`
* `scan wifi`
* `services`
* `agent on`
* `connect wifi_WIFI_QUE_IRA_CONECTAR`
* Passphrase? `senha_do_wifi`
* `quit`

### Referência

[Maker.io](https://www.digikey.com/en/maker/blogs/2017/how-to-setup-wifi-on-the-beaglebone-black-wireless)