![][BBB_pinos]

# Hardware

### Encoder

Na figura acima, os encoders estão identificados como "4 Quadrature encoder inputs", e ao lado de cada encoder tem o número referente àquela entrada. No caso do BeagleBone Blue, são 4 encoders, cada um com 4 entradas. Seguindo a imagem, da esquerda para a direita temos: Sinal B, Sinal A, Alimentação e Ground.

### Motores

O BeagleBone Blue suporta quatro motores, que podem ser conectados nas entradas "DC Motors" que são drivers de motores e estão na parte inferior direito da imagem. Os motores também estão enumerados de 1 a 4.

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

```
rc.motor(motor, valor)
```

É responsável pelo funcionamento dos motores. Recebe como argumento 'motor' e 'valor', porém pode só receber 'valor'.
Motor pode receber 1, 2, 3 ou 4, referente ao motor que você está utilizando na função.

Valor pode receber tanto strings quanto números, e eles podem ser:

* "ENABLE", habilita TODOS os motores. Caso você não especifique qual motor quer rodar, após um enable, todos motores vão girar.
* "DISABLE", Desabilita TODOS os motores.
* "FREE_SPIN", Coloca um motor em um estado de aceleração zero permitindo que ele gire livremente.
* "BREAK", Conecta os pares de terminais do motor juntos, o que faz com que o motor lute contra ele mesmo. Isso o torna resistente à rotação.
* Um número de 0 a 1 correspondente à potência do motor, sendo 1 = 100% e 0 = 0%.

```
rc.encoder(ação, valor)
```
Essa função é a responsável pelos encoders, porém só três deles, aqueles que são categorizados como EQEP que são os encoder 1 a 3. O quarto encoder é categorizado como PRU, e tem sua função específica. 

Ação pode receber 2 valores
* 0, Um é pra leitura e outro pra escrita
* 1, Um é pra leitura e outro pra escrita

Valor varia sua funcionalidade de acordo com a ação escolhida. Caso a ação seja de escrita, valor será escrito naquela posição do encoder. Esse método é geralmente usado pra zerar o encoder.

Caso a ação seja leitura, valor é o encoder no qual será lido o valor do encoder. No caso da leitura, valor so vai de 1 a 3.

Vale ressaltar que quando só é passado 1 argumento pra função, por padrão esse argumento será o numero do encoder e a ação escolhida é a leitura.


[BBB_pinos]:https://www.renaissancerobotics.com/assets/images/BluePins.jpg


