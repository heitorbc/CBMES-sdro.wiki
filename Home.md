Bem vindo ao wiki do projeto CBMES! Aqui você conseguirá encontra todas as informações sobre o projeto e sua documentação. Abaixo existe um sumário da documentação.

http://www.bibliotecadigital.ufmg.br/dspace/bitstream/handle/1843/BUOS-94MMY9/andreyrochaduarte.pdf?sequence=1

'''sql
CREATE VIEW dados_essenciais_das_viaturas AS SELECT isalocado, iscbmes, marca, modelo, capagua, cappessoas FROM viatura;
CREATE VIEW dados_essenciais_das_unidades AS SELECT nome, idcomandante, idsubcomandante FROM unidade;
CREATE VIEW dados_essenciais_das_equipamentos AS SELECT nome, marca, isalocado, idunidade, idviatura FROM equipamento;
'''

#Sumário

1. [Gestão de Requisitos](https://github.com/heitorbc/CBMES-sdro/wiki/1---Gest%C3%A3o-de-Requisitos)  
 1.1. [Apresentação da Necessidade do Projeto](https://github.com/heitorbc/CBMES-sdro/wiki/1---Gest%C3%A3o-de-Requisitos#apresenta%C3%87%C3%83o-da-necessidade-do-projeto)  
 1.2. [Especificação dos Requisitos](https://github.com/heitorbc/CBMES-sdro/wiki/1---Gest%C3%A3o-de-Requisitos#especifica%C3%87%C3%83o-dos-requisitos)  
 1.3. [Diagramas para Exemplificar o Domínio](https://github.com/heitorbc/CBMES-sdro/wiki/1---Gest%C3%A3o-de-Requisitos#diagramas-para-exemplificar-o-dom%C3%8Dnio)  

2. [Projeto Detalhado](https://github.com/heitorbc/CBMES-sdro/wiki/2---Projeto-Detalhado)  
 2.1. [Diagramas para Exemplificar a Solução](https://github.com/heitorbc/CBMES-sdro/wiki/2---Projeto-Detalhado#diagramas-para-exemplificar-a-solu%C3%87%C3%83o)  
 2.2. [Definição da Arquitetura de Software](https://github.com/heitorbc/CBMES-sdro/wiki/2---Projeto-Detalhado#defini%C3%87%C3%83o-da-arquitetura-de-software)  
 2.3. [Descrição da Tecnologia Utilizada](https://github.com/heitorbc/CBMES-sdro/wiki/2---Projeto-Detalhado#descri%C3%87%C3%83o-da-tecnologia-utilizada)  
 2.4. [Telas do Sistema](https://github.com/heitorbc/CBMES-sdro/wiki/2---Projeto-Detalhado#telas-do-sistema)  
 
3. [Gestão de Configuração](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o)  
 3.1. [Metodologia](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#metodologia)  
  3.1.1. [Introdução](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#introdu%C3%87%C3%83o)  
  3.1.2. [Diferenças Entre - CVS, SVN e Git](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#diferen%C3%87as-entre-git-svn-e-cvs)  
  3.1.3. [Dinâmicas de Trabalho](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#din%C3%82micas-de-trabalho)  
  3.1.4. [Política de Trabalho](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#pol%C3%8Dtica-de-trabalho)  
 3.2. [Arquitetura](https://github.com/heitorbc/CBMES-sdro/wiki/3---Gest%C3%A3o-de-Configura%C3%A7%C3%A3o#arquitetura)  