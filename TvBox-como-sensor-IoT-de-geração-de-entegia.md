Este documento visa descrever a arquitetura do sistema para o uso dos equipamentos TvBox adaptados para o controle da geração de energia renovável, em um cenário de geração coletiva para comunidades. Neste projeto piloto as premissas a serem seguidas são:
* TvBox com dashboard de dados sobre geração e consumo energético individual e coletivo.
* Cálculo e exibição de geração de energia estimado, através de API de dados sobre incidência solar, ou através de sensor IoT de raios ultravioleta. 
* Cálculo e exibição do consumo de energia estimado, através de sensor de corrente ligado ao quadro de energia do ambiente.
* Sensoriamento de pelo menos 2 ambientes de consumo.
Este piloto será realizado nas dependências do Parque Tecnológico da UNIFOR, utilizando dados de geração de energia do parque de painéis solares da UNIFOR, e com mensuração de dois laboratórios através dos sensores nos quadros. 
# Arquitetura do sistema
Dado que o quadro de luz (ou quadro de disjuntores) fica em geral em um ambiente longe do aparelho de TV, faz-se necessário pensar como pode ser a integração entre o sensor de corrente e o aparelho TvBox.
![Sensor de corrente](https://cdn.awsli.com.br/600x700/468/468162/produto/33048743/0c8fc9814b.jpg)
O sensor em questão adotado seria o Sensor de Corrente Não-Invasivo AC 20A SCT-013, uma peça que pode ser facilmente colocada para medir a amperagem consumida em um circuito residencial ou comercial. Ele é encontrado no mercado com amperagens de 20, 30 e 100A. Como trata-se de um sensor analógico, sem controladora, faz-se necessário algum tipo de aparato eletrônico para alimentar, medir, armazenar e transmitir os dados. 
