# Bem vindo a wiki do TrocarFirmwareArduino

## Sobre:
Uma maneira simples e prática de alterar o firmware de um Arduino Uno utilizando o Windows com um arquivo .bat

## Passos:
O Projeto pode ser executado seguindo os passos:
1. Instalar o FLIP
2. Iniciar o Arduino em modo DFU
3. Executar o arquivo .bat

## Componentes:
- 1 x Arduino Uno R3
- 1 x Cabo USB para Arduino Uno
- 1 x Jumper ou fio

## Passo a passo:
É recomendado que se faça o download do projeto para facilitar seu andamento!

### 1. Instalar o FLIP
Para realizar a troca de firware pelo windows é necessário antes fazer download do programa FLIP desenvolvido pela ATMEL. O software pode ser baixado pelo link:
[https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP](https://www.microchip.com/developmenttools/ProductDetails.aspx?PartNO=FLIP)

### 2. Iniciar o Arduino em modo DFU
- Antes de prosseguir é necessário colocar o Arduino em modo "DFU".
Para fazer isso, basta fazer contato entre os dois pinos indicados na imagem com o Arduino conectado ao computador:

![Arduino DFU](https://raw.githubusercontent.com/BrinoOficial/TrocarFirmwareArduino/master/Imagens/ArduinoDFU.JPG)

### 3. Executar o arquivo .bat
Após a instalação do programa execute o arquivo "TransformarEmArduino.bat" para reinstalar o firmware do Arduino.

- Caso o processo ocorra de forma correta esta mensagem deve aparece pra você:
![CMD](https://raw.githubusercontent.com/BrinoOficial/TrocarFirmwareArduino/master/Imagens/CMDFirmware.png)

- Caso apareça a seguinte mensagem de erro acesse [correção de erros](https://github.com/BrinoOficial/TrocarFirmwareArduino/wiki/Corre%C3%A7%C3%A3o-de-erros)
![Erro](https://raw.githubusercontent.com/BrinoOficial/TrocarFirmwareArduino/master/Imagens/CorrecaoDeErro/1.jpeg)