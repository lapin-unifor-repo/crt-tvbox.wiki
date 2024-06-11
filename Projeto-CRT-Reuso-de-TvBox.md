# Introdução
Segundo dados da Agência Nacional de Telecomunicações - Anatel, em fevereiro de 2023 foram apreendidos 1,4 milhão de aparelhos TVbox no Brasil.

Além do uso deste equipamento ser crime de acordo com a legislação Lei no 8.977, de 6 de janeiro de 1995, os usuários estão sujeitos a exposição ou clonagem de seus dados pessoais. 

Atualmente o Plano de Combate ao Uso de Decodificadores Clandestinos, da Anatel, visa coibir o uso de TVs Box não homologadas, ou seja, que não possuem certificado de conformidade de uso seguro. Gradualmente os equipamentos em uso serão desativados de forma remota, já os equipamentos que estão no mercado gradualmente, estão sendo apreendidos pela Receita Federal e posteriormente destruídos.

A Fundação de Ciência Tecnologia e Inovação – CITINOVA exercendo suas atribuições de fomento à inovação e pesquisa, através do Laboratório de Inovação de Fortaleza, em Parceria com a Universidade de Fortaleza – Unifor, apresentam um projeto de pesquisa que visa analisar as possibilidades de reconfiguração dos equipamentos TV box, colocando-os a serviço do poder público como ferramentas para projetos específicos que serão descritos neste relatório.

# Metodologia
Foram fornecidos pela Receita Federal 50 unidades de aparelhos TV box, apreendidos, modelo MXQ-PRO 4K, Android 11.1 – 16G + 256G, WIFI 2.4G/5G. Estes equipamentos foram encaminhados à Diretoria de Tecnologia da UNIFOR - DTEC, e ao Laboratório de Pesquisa e Inovação em Cidades - LAPIN, ambos laboratórios de desenvolvimento de tecnologias da UNFOR, para que suas equipes pudessem experimentar possíveis soluções com as TvBox.

A metodologia de avaliação dos artefatos baseia-se em uma versão simplificada do Design Thinking, onde as equipes trabalham em ciclos de ideação, prototipação, e avaliação. No design Thinking a empatia com o problema é fator determinante para o sucesso da metodologia. Porém, para além de pensar nos possíveis futuros usuários das TvBox’es alteradas, nosso usuário principal é o próprio Ministério Público e a Citinova, que conta com os equipamentos para uso, porém que as soluções sejam aplicáveis com poucas novas aquisições. 

A busca por um pragmatismo na solução do MP permite que as possíveis soluções sejam classificadas por critérios que são importantes para a instituição, como impacto e velocidade na aplicação. 

Ao analisar o desejo do MP com os equipamentos apreendidos, num exercício de empatia com o órgão, entende-se que é importante que as soluções sejam: 
* Alinhadas com a legislação vigente: Os equipamentos analisados possuem circuitos de rádio WI-FI não homologados pela ANATEL, que não devem fazer parte das soluções. 
* De baixo custo para modificação: Os equipamentos são unidades processadoras, porém que não têm os dispositivos de entrada comuns (teclados, mouses) ou de saídas (telas, monitores). O grande custo de acessórios para tornar viável o uso das unidades pode ser fator determinante para a inviabilidade de projetos, haja vista a grande quantidade de TvBoxes apreendidas. 
* De grande impacto midiático: É importante que órgãos públicos como o MP tragam em sua imagem um sentimento de justiça e de retorno à sociedade. Entre a população mais carente o TvBox é um produto popular, e sua ilegalidade é justificada por muitos pelo alto custo para acesso a entretenimento via Streaming ou TV a cabo. Assim sendo, ao fazer justiça bloqueando e apreendendo os aparelhos, o MP recebe injustamente por parte de usuários um status de tirania. As soluções devem então, quando possível, frisar e apoiar temas como educação, saúde, informação e entretenimento à sociedade. 
* De real utilidade: As unidades apresentam baixa capacidade de processamento, na grande maioria. A técnica de transformar as unidades em dispositivos dedicados (com uma única função) ao invés de dispositivos multi-uso tende a ser mais viável, pela simplicidade e pelo possível melhor desempenho.

Em busca pelo estado da arte na adaptação de TVBoxes por outras instituições, vê-se um padrão regular de tentar transformar os equipamentos em desktops Linux para ensino. Esta opção é viável, já que existem distribuições Linux Debian para os processadores dos equipamentos, e sua transformação é tecnicamente simples, bastando trocar o sistema operacional Android. Porém nossa análise das diretrizes de sucesso do projeto mostram que esta opção não é a mais viável. 

Os equipamentos desktop Linux, após conversão, estariam fadados a não usar suas redes WI-FI, tendo que contar com estrutura de rede e internet cabeada, aumentando custos.

Os equipamentos desktop Linux são inúteis sem seus dispositivos de entrada e saída. Sendo assim um conjunto básico de entrada, mouse e teclado, e um dispositivo de saída teriam um custo mínimo de US$60,00 por unidade. Detalhe para a saída padrão HDMI dos TvBoxes, o que impede o uso de meta-reciclagem de equipamentos antigos, exigindo monitores modernos.

A baixa capacidade de processamento das unidades, mesmo com um sistema operacional Linux, minimizaria seu uso em ambiente escolar. 
Nossa análise contradiz o senso comum de outras instituições, da solução de criação de desktops de uso educacional.

# Dispositivos dedicados como solução
Seguindo a metodologia de Design Thinking, e após as análise empática do usuário MP, a equipe tratou de listar possibilidades de uso de unidades de processamento Android com necessidades de âmbito escolar, de desenvolvimento e de cidades inteligentes (temáticas já abordadas pelos laboratórios de pesquisa da UNIFOR). 
## Estratégias de adaptação de Sistema Operacional
Na perspectiva de uso das unidades como de uso dedicado, um ponto em comum é a pouca ou nenhuma necessidade de alteração do sistema operacional, visto que o sistema Android nativo pode ser capaz de desempenhar funções com poucas configurações, acelerando o processo. Isso se dá porque em um sistema operacional avançado (como o Linux), muito poder de processamento é usado para o controle de arquivos, desenho de janelas, e multitarefas de aplicações. 

O sistema Android preconiza monotarefas, e as aplicações podem ser desenvolvidas facilmente por alunos de cursos de graduação e mesmo técnicos. 
A estratégia para adaptação escolhida é a mesma dos fabricantes dos TvBox: a criação de aplicativos Launcher específicos. Um aplicativo Launcher é um aplicativo que permite que o usuário possa acessar outros aplicativos e áreas administrativas do aparelho. Este aplicativo é o primeiro a ser carregado pelo aparelho. Dessa forma, ao desenvolver um launcher que define o uso, temos assim um direcionamento de qual função o equipamento irá desempenhar. 