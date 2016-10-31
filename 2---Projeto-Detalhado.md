# DIAGRAMAS PARA EXEMPLIFICAR A SOLUÇÃO

#### Diagrama de Classes UML
![](https://s15.postimg.org/gw8o82p6j/Sem_t_tulo.png)

#### Diagrama de Implantação
![](https://s9.postimg.org/jj82z0a1b/Sem_t_tulo2.png)

#### Diagrama de Visão
![](https://s12.postimg.org/uzfqe44st/image.jpg)

# DEFINIÇÃO DA ARQUITETURA DE SOFTWARE
A arquitetura de software do sistema baseia-se em uma combinação dos estilos de Modelo de domínio e Padrão Camada de Serviço com a intenção de tornar a aplicação mais organizada e fácil manutenção. Inicialmente, três partições principais foram definidas para o sistema, procurando-se preservar a divisão em camadas do padrão MVC. Cada uma dessas camadas, por sua vez, está disposta da seguinte forma: Camada de Interface com Usuário (View), Camada de Lógica de Negócio (Control) e Camada de Persistência (Model). A Figura 3 mostra a arquitetura proposta.

O projeto deve ser fortemente orientado a baixo acoplamento e alta coesão, primando pela melhor separação de responsabilidades. Todo o projeto deverá ser feito utilizando uma arquitetura separada em camadas conforme apresentado como requisito não funcional, onde cada camada conterá apenas os algoritmos relacionados à sua responsabilidade.

A camada de View (Interface) deve conter apenas as lógicas de telas, validações de campos, acionamentos de comandos, códigos para design de interface etc. A camada de Controle deve conter as lógicas de autenticação, auditoria, manutenção de usuários, lógicas não relacionadas a interfaces gráficas, regras de negócio, dados (comandos SQL ou para utilização de mecanismos de persistência ORM) e segurança. A camada de modelo conterá os objetos mapeados para a implementação contendo seus atributos e métodos para interação dos objetos.

#### Arquitetura de Software
![](https://s12.postimg.org/57sw49hkd/Sem_t_tulo3.png)


# DESCRIÇÃO DA TECNOLOGIA UTILIZADA

Nesta seção descrevemos objetivamente as tecnologias utilizadas na primeira parte do desenvolvimento do projeto.

O sistema em questão trata-se de um Sistema de Informação e levando em consideração suas características, optamos por escolher as seguintes tecnologias:

#### Tecnologias
| Ferramenta | Tipo                                       |
|------------|--------------------------------------------|
| Java       | Linguagem,de Programação                   |
| PostgreSQL | Banco,de Dados Relacional                  |
| JPA        | API,de Persistência                        |
| JDBC       | API,de Persistência                        |
| Hibernate  | Frameworks de Mapeamento objeto/relacional |
| Driver     | Driver API-Nativo                          |
| Java,Swing | API,de Interface Gráfica                   |

#### JAVA
Como o sistema não será nosso, mas sim do Corpo de Bombeiros Militar do Espírito Santo - CBMES, optamos por utilizar uma linguagem já utilizada dentro da corporação, para assim facilitar manutenção que será aplicada pelos mesmos.

#### PostgreSQL
Optamos pelo PostgreSQL pelo mesmo motivo que optamos pelo JAVA, facilitar a manutenção por parte da CBMES. Além de ser um banco bem robusto e ser open source.

#### JPA
JPA é uma especificação de Persistência da plataforma Java, para persistir as classes java em bancos de dados relacionais. Java Persistence API. Usaremos ela para facilitar a utilização do banco em Java.

#### JDBC
JDBC é um conjunto de classes e interfaces (API) escritas em Java que fazem o envio de instruções SQL para qualquer banco de dados relacional. O JDBC será usado por nós por ser uma API de baixo nível e servir de base para a API JPA de mais alto nível.

#### Hibernate
Hibernate é um framework de mapeamento objeto/relacional que implementa as funcionalidades da JPA. Usaremos esse framework para simplificar o desenvolvimento.

#### Driver
O driver API-Nativo traduz as chamadas JDBC para as chamadas da API cliente do banco de dados usado. Como a Ponte JDBC-ODBC. Será usado por nós para para conectar e interagir com a base de dados (sdro) desenvolvida por nós.

#### Java Swing
O Swing é um framework que disponibiliza um conjunto de elementos gráficos para ser utilizado na plataforma Java.


# TELAS DO SISTEMA

#### Tela Login
O acesso ao sistema será liberado somente para pessoas autorizadas, nesta tela o usuário poderá entrar com seu login e senha para ter acesso ao sistema.
![](https://s9.postimg.org/elu3bt9hb/1_Tela_Login.png)

#### Tela Principal
Tela que é mostrada logo após fazer um login, a partir dela é possível acessar todas a outras funções acessado a barra de menus na parte superior da tela.
![](https://s9.postimg.org/r1qt5k2tb/2_Tela_Inicial.png)

#### Tela Lista de Unidades
Tela onde é listada todas as Unidade, ao clicar em uma das unidades você é redirecionado para a tela de Cadastrar/Alterar/Excluir Unidades.
![](https://s9.postimg.org/6vnb6o75r/3_Tela_Lista_de_Unidades.png)

#### Tela Cadastrar/Alterar/Excluir Unidade
Nessa tela será realizado o cadastro de uma unidade, o usuário entrará com os dados da unidade e em seguida terá que adicionar um Comandante e Subcomandante, que serão os responsáveis pela Unidade. Nesta tela também é feita a alteração dos dados da Unidades.
![](https://s9.postimg.org/nkor2l3r3/4_Tela_Cadastrar_Unidades.png)

#### Tela Cadastro Viatura
Nessa tela será realizado o cadastro das viaturas de uma Unidade, o usuário entrará com os dados do veículo e ao clicar em salvar o veículo será cadastrado.
![](https://s9.postimg.org/e1f294g8v/5_Tela_Cadastro_Viatura.png)

#### Tela Editar Viaturas
Nesta tela será possível visualizar uma listagem de Viaturas, e ao clicar em uma das Viaturas os dados aparecerão abaixo, e assim sendo possível editar esses dados e salvá-los.
![](https://s9.postimg.org/k3mozm4ov/6_Tela_Editar_Viaturas.png)

#### Tela Cadastro Equipamento
Nessa tela será possível cadastrar os materiais de uma Unidade, o usuário entrará com os dados do equipamento e ao clicar em salvar ele será cadastrado no sistema.
![](https://s9.postimg.org/e3yxvyjwf/7_Tela_Cadastro_Equipamento.png)

#### Tela Editar Equipamento
Tela onde será feita a edição de equipamentos. Na barra “Pesquisar” será digitado o nome do equipamento, na listagem abaixo ele será selecionado e assim podendo editá-lo ou excluí-lo.
![](https://s9.postimg.org/xac4z50e7/8_Tela_Editar_Equipamento.png)

#### Tela Cadastro SCO
Nessa tela será realizada a criação de um SCO, o usuário entrará com os dados do SCO e logo em seguida deverá adicionar os recursos na área “Adicionar recursos”.
![](https://s9.postimg.org/4m3s9nnlr/9_Tela_Cadastro_SCO.png)

#### Tela Cadastro Equipe
Nessa tela será realizado o cadastro das Equipes, o usuário entrará com os dados e ao clicar em salvar a Equipa será cadastrada.
![](https://s9.postimg.org/5pnwlm88v/10_Tela_Cadastro_Equipe.png)

#### Tela Editar Equipe
Tela onde será feita a edição de Equipe. Na barra “Pesquisar” será digitado o nome da Equipe, na listagem abaixo ele será selecionado e assim podendo editá-lo ou excluí-lo.
![](https://s9.postimg.org/uk7efot33/11_Tela_Editar_Equipe.png)

#### Tela Alocação de Recursos (Equipamento e Viatura)
Tela onde é feita a alocação das viaturas, partindo da lista de viaturas, e os equipamentos disponíveis para determinada viatura.
![](https://s9.postimg.org/hhbrwf2v3/12_Tela_Aloca_o_de_Recursos.png)


# DESCRIÇÃO DOS PADRÕES DE PROJETO UTILIZADOS

### MVC
De acordo com GAMMA (1998), MVC consiste em três tipos de objetos que compõem camadas bem definidas: Modelo (Model) é o objeto da aplicação, responsável por implementar a lógica da regras de negócio tal qual o armazenamento persistente. Visão (View) é camada que compõe a apresentação do sistema para o usuário. RUBY (2009) define o controlador (Controller) conduz a aplicação recebendo eventos do mundo externo, interagindo com o modelo e exibe uma visão apropriada.

GAMMA (1998) salienta que MVC desacopla visões e modelos estabelecendo um protocolo de subscrição/notificação entre eles. A visão deve assegurar que sua aparência reflita o estado do modelo, ao passo que, sempre que houver alterações nos dados do modelo, o mesmo notifica a visão que depende desses dados, de forma que essa visão possa se atualizar. Essa abordagem permite que sejam criadas diferentes visões para um mesmo modelo sem necessidade de alterá-lo, sendo esse um importante aspecto ao se tratar de aplicações web que, em sua maioria, são destinadas à utilização em múltiplas plataformas que podem demandar diferentes tratamentos de interface, enquanto preservam o mesmo modelo em um único servidor remoto ou em bases distribuídas.

### DAO - Data Access Object
Segundo um artigo publicado pela Oracle em 2002, o DAO gerencia a conexão com a fonte de dados para obter e armazenar dados. O DAO implementa o mecanismo de acesso necessário para trabalhar com a fonte de dados. A fonte de dados pode ser um armazenamento persistente, um serviço externo, um repositório, ou um serviço de negócios. O componente de negócios que depende do DAO usa a interface mais simples exposta pelo DAO. O DAO oculta completamente os detalhes de implementação da fontes de dados. Isso permite que o DAO se adapte a diferentes esquemas de armazenamento sem afetar seus clientes ou componentes de negócios. Essencialmente, a DAO atua como um adaptador entre o componente e a fonte de dados.


### Singleton
É um padrão de projeto de software (do inglês Design Pattern). Este padrão garante a existência de apenas uma instância de uma classe, mantendo um ponto global de acesso ao seu objeto.




# REFERENCIAS

#### DUARTE. Core J2EE Patterns - Data Access Object. Disponível em <http://www.oracle.com/technetwork/java/dataaccessobject-138824.html>. Acesso em: 25 out 2016.
#### DUARTE. Metodologia Rails: Análise Da Arquitetura Model View Controller Aplicada. Disponível em <http://www.bibliotecadigital.ufmg.br/dspace/bitstream/handle/1843/BUOS-94MMY9/andreyrochaduarte.pdf?sequence=1>. Acesso em: 25 out 2016.
#### GAMMA, Erich et al. Design Paterns: Elements of Reusable Object-Oriented Software. Reading: Addison-Wesley, 1998.
#### SOMMERVILLE, Ian. Engenharia de Software. 6 ed. São Paulo: Addison Wesley, 2006.
#### RUBY, Sam; THOMAS, Dave; HANSSON, David. Agile Web Development With Rails. 3 ed. Raleigh: The Pragmatic Bookshelf, 2009.