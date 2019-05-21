![][BBB_pinos]

# Hardware

### Encoder

Na figura acima, os encoders estão identificados como "4 Quadrature encoder inputs", e ao lado de cada encoder tem o número referente àquela entrada. No caso do BeagleBone Blue, são 4 encoders, cada um com 4 entradas. Seguindo a imagem, da esquerda para a direita temos: Sinal B, Sinal A, Alimentação e Ground.

### Motores

(Especificação do hardware dos motores)

### Pinos

Todos os pinos podem ser vistos na imagem, com o que cada um significa. Vale ressaltar que para a utilização de um desses pinos, é necessário alimentar o "trilho" que ele pertence.

# Integração BeagleBone Blue com Javascript

Para a TRUFES, a biblioteca utilizada foi a roboticscape. Existe a biblioteca bonescript, que contém funções que utiliza a biblioteca roboticscape, porém não conseguimos utilizar as funções de encoder presentes nela, então optamos por usar essa biblioteca "mais simples".

Para baixar essa biblioteca é necessário instalar o npm primeiro, e isso pode ser feito digitando:

```
sudo apt install npm
```
Com isso instalado, podemos baixar a biblioteca:

```
sudo npm install --global roboticscape
```

# Funções da biblioteca roboticscape

```
rc.initialize()
```
Essa função inicializa as funções de hardware e retorna um inteiro. Esse número pode ser:
* -2 : O conteúdo presente em PID_FILE não é válido.
* -1 : Existia um programa rodando e não foi possível fecha-lo normalmente, então foi necessário dar um "kill".
* 0 : Nenhum programa estava rodando.
* 1 : Existia um programa rodando e foi possível fecha-lo normalmente.

Essa função é necessária no início do código para utilizar as outras funções aqui presentes.


[BBB_pinos]:https://www.renaissancerobotics.com/assets/images/BluePins.jpg


