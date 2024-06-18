# Introdução
Um dos requisitos para o uso das TvBoxes apreendidas é a correta adequação dos aparelhos à legislação corrente. Para isso, faz-se necessário que os equipamentos tenham seus sistemas de rádio Wi-Fi removidos, já que os equipamentos não possuem a homologação da ANATEL para uso. Esta página mostrará as estratégias para diferentes modelos de TvBox.
# Equipamentos
## MXQ PRO 4K
Tendo em vista a variedade de modelos de placa mãe presentes nessa familia de TVBox, a documentação do processo de remoção do chip wi-fi estará dividida conforme os diferentes modelos encontrados. A imagem abaixo demonstra como identificar corretamente o modelo da placa mãe:

<p align="center">
  <img src="assets/modelo-placa.png" alt="Identificação do modelo da placa" width="400"/>
</p>

### Características
* Android 11
* ? RAM
* ? Armazenamento
* Saída HDMI e cabo
* 4 portas USB
* Entrada cartão SD
* Conexão ETHERNET
* WiFi 2.4/5G
* Fonte ? Volts

### Desabilitação do wi-fi
#### Placa mãe modelo H313-EMCP E R329Q
Para estes modelos, foram obtidos bons resultados a partir da extração do chip de WI-FI da placa mãe. Para isso, é necessário, inicialmente, localizar o chip correto que é de modelo SV6051P e está localizado próximo ao conector da fonte do TVBox, conforme a imagem abaixo.

<p align="center">
  <img src="assets/wifi-chip-sv6051p.png" alt="Chip Wi-Fi" width="300"/>
</p>

Após a correta localização do chip, será necessário o uso de um soprador térmico para extraí-lo. Nesse passo, é importante que haja atenção com os componentes localizados próximos ao chip, visto que com o calor poderão ser soltos da placa. Além disso, é recomendado o uso de fita isolante térmica para que o calor seja aplicado somente na região desejada.

Ao fim do processo a placa com o chip extraído deverá estar conforme a imagem abaixo.

<p align="center">
  <img src="assets/mqx-pro-no-wifi.png" alt="Placa sem chip wi-fi" width="400"/>
</p>

## LU0GA0 TX9
<p align="center">
  <img src="assets/LU0GA0-TX9-box.jpeg" alt="Caixa LU0GA0 TX9" width="400"/>
</p>

<p align="center">
  <img src="assets/LU0GA0-TX9-model.jpeg" alt="LU0GA0 TX9" width="400"/>
</p>

### Desabilitação do wi-fi

Para este modelo de TVBox os melhores resultados obtidos se deram a partir da remoção completa da placa que abriga o chip de wi-fi conforme a imagem abaixo:

<p align="center">
  <img src="assets/LU0GA0-TX9-board.png" alt="Placa mãe LU0GA0 TX9" width="400"/>
</p>

Após a correta localização da placa contendo o chip, será necessário o uso de um soprador térmico para extraí-lo. Nesse passo, é importante que haja atenção com os componentes localizados próximos ao chip, visto que com o calor poderão ser soltos da placa. Além disso, é recomendado o uso de fita isolante térmica para que o calor seja aplicado somente na região desejada.
