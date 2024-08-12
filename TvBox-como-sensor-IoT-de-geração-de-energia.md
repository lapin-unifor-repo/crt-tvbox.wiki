Este documento visa descrever a arquitetura do sistema para o uso dos equipamentos TvBox adaptados para o controle da geração de energia renovável, em um cenário de geração coletiva para comunidades. Neste projeto piloto as premissas a serem seguidas são:
* TvBox com dashboard de dados sobre geração e consumo energético individual e coletivo.
* Cálculo e exibição de geração de energia estimado, através de API de dados sobre incidência solar, ou através de sensor IoT de raios ultravioleta. 
* Cálculo e exibição do consumo de energia estimado, através de sensor de corrente ligado ao quadro de energia do ambiente.
* Sensoriamento de pelo menos 2 ambientes de consumo.
Este piloto será realizado nas dependências do Parque Tecnológico da UNIFOR, utilizando dados de geração de energia do parque de painéis solares da UNIFOR, e com mensuração de dois laboratórios através dos sensores nos quadros. 
# Arquitetura do sistema
Dado que o quadro de luz (ou quadro de disjuntores) fica em geral em um ambiente longe do aparelho de TV, faz-se necessário pensar como pode ser a integração entre o sensor de corrente e o aparelho TvBox.
O sensor em questão adotado seria o Sensor de Corrente Não-Invasivo AC 20A SCT-013, uma peça que pode ser facilmente colocada para medir a amperagem consumida em um circuito residencial ou comercial. Ele é encontrado no mercado com amperagens de 20, 30 e 100A. Como trata-se de um sensor analógico, sem controladora, faz-se necessário algum tipo de aparato eletrônico para alimentar, medir, armazenar e transmitir os dados.
 
![Sensor de corrente](https://cdn.awsli.com.br/600x700/468/468162/produto/33048743/0c8fc9814b.jpg)
## Alternativas para ligação entre sensor e TvBox
### Ligação direta via USB
Sensor ligado via USB no TvBox, através de microcontroladora tipo Arduino ou ESP8266. Neste caso o TvBox ficaria próximo ao quadro de luz, alimentado por alguma tomada da rede elétrica residencial, que forneceria energia para a mensuração. O aparelho TvBox poderia então receber os dados, armazenar localmente e conectar-se a um servidor de dados para transmitir e receber as leituras. Porém esses dados não poderiam ser vistos via TV na porta HDMI, dado que estariam distantes. 

Prós:
* TvBox alimenta o circuito de leitura
* TvBox faz toda a coleta e transmissão dos dados

Contras:
* Não dá para conectar a TV no TvBox via HDMI
* Alimentação da TvBox próximo do quadro de luz pode ser complicada por falta de tomada no local
### Sensor transmite dados de leituras via Bluetooth
O sensor de corrente estaria ligado a um microcontrolador dotado de transmissão Bluetooth, que coletaria os dados e os enviaria diretamente ao aparelho TvBox. O TvBox, conectado à TV via HDMI, enviaria os dados locais e exibiria os dados do dashboard de consumo do servidor. 

Prós:
* TvBox ficaria sempre conectada à TV via HDMI, exibindo os dados do servidor.

Contras:
* Alimentação do sensor próximo do quadro de luz pode ser complicada por falta de tomada no local
* O sensor de corrente poderia ficar off-line por instabilidade na conexão bluetooth, o que comprometeria a coleta de dados.
### Sensor transmite dados de leituras direto para a nuvem
O sensor de corrente estaria ligado a um microcontrolador dotado de transmissão Wi-Fi, que coletaria os dados e os enviaria diretamente à nuvem (servidor de dados). O aparelho TvBox, conectado à TV via HDMI, exibiria os dados do dashboard de consumo recebendo os dados do mesmo servidor. 

Prós:
* TvBox ficaria sempre conectada à TV via HDMI, exibindo os dados do servidor.

Contras:
* Alimentação do sensor próximo do quadro de luz pode ser complicada por falta de tomada no local
* O sensor de corrente poderia ficar off-line por instabilidade na rede, o que comprometeria a coleta de dados.
