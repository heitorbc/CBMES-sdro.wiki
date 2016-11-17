# 1 - COMPONENTES
Ricardo Sabaini e Tiago Assunção




# 2 - INTRODUÇÃO E MOTIVAÇÃO
O Corpo de Bombeiros Militar do Espírito Santo buscando melhoria no controle de disponibilidade de Recursos Operacionais em tempo real, busca o desenvolvimento de um sistema para executar tarefas relativas ao gerenciamento de viaturas, pessoas e equipamentos. Este documento irá apresentar a documentação do sistema para a implementação de um controle de Disponibilidade de pessoas, equipamentos e viaturas visando o controle em tempo real de utilização destes. O sistema tem por propósito disponibilizar em tempo real a situação de efetivo materiais e viaturas para subsidiar a tomada de decisões em casos de eventos de grande vulto (grandes incêndios, desabamentos, fortes chuvas, enchentes etc) na formação do Sistema de Comando de Incidentes (SCO) - estrutura não convencional durante o atendimento rotineiro - baseado nas informações que são atualizadas diariamente pelas equipes ao assumirem o serviço, pelos almoxarifes das unidades e pela diretoria de operações. Após implementado o sistema permitira uma resposta mais rápida aos eventos, através da composição e gerenciamento dos recursos operacionais otimizados pelo sistema e em tempo real.




# 3 - MINI-MUNDO
O Corpo de Bombeiros Militar do Espírito Santo – CBMES, em eventos de grandes proporções como por exemplo, grandes incêndios, desabamentos, fortes chuvas, enchentes, entre outros, possui a necessidade de realocar recursos (viaturas, bombeiros, equipamentos diversos) de outros Quartéis/Unidades e concentrá-los no atendimento e resolução da situação de maneira efetiva.

Com isso existe a necessidade de saber, quais recursos cada Unidade possui e quais estão disponíveis, pois existe a possibilidade de que de 10 viaturas de uma Unidade 4 estejam em manutenção, e assim a Diretoria de Operações realocar esses recursos ao Sistema de Comando de Incidentes - SCO. O SCO é uma Unidade temporária criada quando eventos de grandes proporções ocorrem, sendo ela a responsável por gerenciar os recursos de outras unidades e assim atender ao evento em questão e a Diretoria de Operações é a responsável por alocar recursos, dar início e fim aos SCO.

Atualmente essa tarefa de realocação é feita de maneira manual, utilizando planilhas de Excel. CBMES buscando melhoria no controle de disponibilidade de Recursos Operacionais em tempo real, busca o desenvolvimento de um sistema para executar tarefas relativas ao gerenciamento de recursos.

O sistema tem por propósito disponibilizar em tempo real a situação dos recursos para subsidiar a tomada de decisões em casos de eventos de grandes proporções. Após implementado o sistema permitirá uma resposta mais rápida aos eventos, através da composição e gerenciamento dos recursos operacionais otimizados pelo sistema e em tempo real, assim melhorando de forma visível a qualidade do atendimento à população por parte do CBMES.




# 4 - RASCUNHOS BÁSICOS DA INTERFACE (MOCKUPS)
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




# 5 - MODELO CONCEITUAL

## 5.1 - NOTACAO ENTIDADE RELACIONAMENTO
![](https://s11.postimg.org/qnoqpcje9/image.jpg)

## 5.2 - NOTAÇÃO UML
![](https://s15.postimg.org/gw8o82p6j/Sem_t_tulo.png)

## 5.3 - DECISÕES DE PROJETO

* Campo isCBMES: em nosso projeto optamos por um campo boolean na tabela Viatura, pois no corpo de bombeiros em casos de urgência existem viaturas que podem ser mandadas de outras partições do governos, por exemplo um ambulância do SUS. Por isso a necessidade de identificar se viatura X pertence ao corpo de bombeiros. <br>

## 5.4 DESCRIÇÃO DOS DADOS

> EMPENHO: Tabela que armazena as informações relativas ao um empenho <br>
> * descricao: descrição do registro do uso de equipes de um SCO <br>
> * dataInicio: data de início do empenho. <br>
> * dataFim: data de fim do empenho. <br><br>

> EQUIPE: Tabela que armazena as informações relativas a uma equipe <br>
> * descricao: conjunto de militares que atenderá um SCO <br><br>

> MILITAR: Tabela que armazena as informações relativas a um militar <br>
> * isAlocado: valor booleano que indica se o militar está ou não disponível. <br><br>

> SAFO_funcionario: Tabela que armazena as informações relativas a um funcionário <br>
> * data_ult_alteracao: data da última vez que foi feita a consulta ao banco externo <br>
> * usuario_ult_alteraca: ultimo usuário a acessar o sistema e modifica-lo <br>
> * versao: versão da alteração <br><br>

> SCO:  <br>
> * nome: nome do SCO <br>
> * dataInico: data de início <br>
> * dataFim: data de fim <br>
> * local: local do evento do SCO <br><br>

> VIATURA: <br>
> * isAlocado: valor booleano que informa se uma viatura está ou não alocada <br>
> * isCBMES: informa se um viatura é ou não do CBMES <br>
> * prefixo: códigos que identificam as viaturas <br>
> * placa: valor que identifica a placa do veículo <br>
> * marca: marca do veículo <br>
> * modelo: modelo do veículo <br>
> * ano: ano de fabricação do carro <br>
> * capAgua: capacidade de água de um carro <br>
> * capPessoas: capacidade de pessoas do carro <br><br>

> TIPOCOMBUSTIVEL: <br>
> * descricao: descrição do tipo do combustível <br><br>

> CATEGORIA: <br>
> * descricao: descrição da categoria <br><br>

> TIPOVIATURA: <br>
> * descricao: descrição do tipo da viatura <br><br>

> STATUS: <br>
> * descricao: descrição do status <br><br>

> UNIDADE: <br>
> * nome: nome da unidade <br><br>

> EQUIPAMENTE: <br>
> * nome: nome do equipamento <br>
> * marca: marca do equipamento <br>
> * isAlocado: valor que informa se o equipamento está ou não alocado <br><br>




# 6 - MODELO LÓGICO
![](https://s17.postimg.org/5rbt67pmn/Sem_t_tulo.png)




# 7 - MODELO FÍSICO
```sql
-- -----------------------------------------------------
-- Table Unidade
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Unidade (
  idUnidade SERIAL NOT NULL ,
  nome VARCHAR(80) ,
  idComandante INT NOT NULL ,
  idSubComandante INT NOT NULL ,
  PRIMARY KEY (idUnidade)  
);

-- -----------------------------------------------------
-- Table Categoria
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Categoria (
  idCategoria SERIAL NOT NULL ,
  descricao VARCHAR(60) NOT NULL,
  PRIMARY KEY (idCategoria)  
);

-- -----------------------------------------------------
-- Table TipoViatura
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS TipoViatura (
  idTipoViatura SERIAL NOT NULL ,
  descricao VARCHAR(45) NOT NULL ,
  PRIMARY KEY (idTipoViatura)  
);

-- -----------------------------------------------------
-- Table Status
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Status (
  idStatus SERIAL NOT NULL ,
  descricao VARCHAR(45) NOT NULL ,
  PRIMARY KEY (idStatus)  
);

-- -----------------------------------------------------
-- Table TipoCombustivel
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS TipoCombustivel (
  idTipoCombustivel SERIAL NOT NULL ,
  descricao VARCHAR(45) NOT NULL ,
  PRIMARY KEY (idTipoCombustivel)  
);

-- -----------------------------------------------------
-- Table SCO
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS SCO (
  idSCO SERIAL NOT NULL ,
  nome VARCHAR(80) NOT NULL ,
  dataInicio DATE NOT NULL ,
  dataFim DATE NOT NULL ,
  local VARCHAR(80) NOT NULL ,
  idFuncionarioComando INT ,
  idFuncionarioOperacoes INT ,
  idFuncionarioPlanejamento INT ,
  idFuncionarioLogistica INT ,
  idFuncionarioAdministracao INT ,
  PRIMARY KEY (idSCO)  
);

-- -----------------------------------------------------
-- Table Equipe
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Equipe (
  idEquipe SERIAL NOT NULL ,
  Descricao VARCHAR(100) NOT NULL ,
  PRIMARY KEY (idEquipe)  ,
  idSCO INT REFERENCES sco(idSCO),
  idUnidade INT REFERENCES Unidade(idUnidade)
);

-- -----------------------------------------------------
-- Table Viatura
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Viatura (
  idViatura SERIAL NOT NULL ,
  isAlocado BOOLEAN NOT NULL ,
  isCBMES BOOLEAN NOT NULL ,
  prefixo VARCHAR(45) NOT NULL ,
  placa VARCHAR(45) NOT NULL ,
  marca VARCHAR(45) NOT NULL ,
  modelo VARCHAR(45) NOT NULL ,
  ano INT NOT NULL ,
  capAgua INT NOT NULL ,
  capPessoas INT NOT NULL ,
  PRIMARY KEY (idViatura)  ,
  idCategoria int NOT NULL REFERENCES Categoria(idCategoria),
  idTipoViatura int NOT NULL REFERENCES TipoViatura(idTipoViatura),
  idStatus int NOT NULL REFERENCES Status(idStatus),
  idTipoCombustivel int NOT NULL REFERENCES TipoCombustivel(idTipoCombustivel),
  idUnidade INT NOT NULL REFERENCES Unidade(idUnidade),
  idEquipe INT NULL REFERENCES Equipe(idEquipe),
  idSCO INT NULL REFERENCES SCO(idSCO)
);

-- -----------------------------------------------------
-- Table Empenho
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Empenho (
  idEmpenho SERIAL NOT NULL ,
  descricao VARCHAR(100) NOT NULL ,
  dataInicio DATE NOT NULL ,
  dataFim DATE NOT NULL ,
  PRIMARY KEY (idEmpenho)  ,
  idEquipe INT NOT NULL REFERENCES Equipe(idEquipe)
);

-- -----------------------------------------------------
-- Table Equipamento
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Equipamento (
  idEquipamento SERIAL NOT NULL ,
  nome VARCHAR(100) NOT NULL ,
  marca VARCHAR(60) NOT NULL ,
  isAlocado BOOLEAN NOT NULL ,
  PRIMARY KEY (idEquipamento)  ,
  idStatus INT NOT NULL REFERENCES Status(idStatus),
  idUnidade INT NOT NULL REFERENCES Unidade(idUnidade),
  idViatura INT NULL REFERENCES Viatura(idViatura)
);


--#########################################################
--#########################################################


-- -----------------------------------------------------
-- Table SAFO_funcionario
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS SAFO_lotacao (
    idLotacao SERIAL NOT NULL,
    data_ult_alteracao DATE NOT NULL,
    usuario_ult_alteracao VARCHAR(150) NOT NULL,
    versao INT NOT NULL,
    atual VARCHAR(1) NOT NULL,
    data_fim date NOT NULL,
    data_inicio date NOT NULL,
    substituicao VARCHAR(1) NOT NULL,
    funcaoqdi INT NOT NULL,
    funcionario INT NOT NULL,
    local INT NOT NULL,
    primary key (idLotacao)
);

CREATE TABLE IF NOT EXISTS SAFO_posto_graducao (
    idPostoGraducao SERIAL NOT NULL,
    data_ult_alteracao date NOT NULL,
    usuario_ult_alteracao VARCHAR(150) NOT NULL,
    versao INT NOT NULL,
    abreviacao VARCHAR(15) NOT NULL,
    descricao VARCHAR(30) NOT NULL,
    numero_ordem VARCHAR(3),
    primary key (idPostoGraducao)
);

CREATE TABLE IF NOT EXISTS SAFO_funcionario (
  idFuncionario SERIAL NOT NULL ,
  data_ult_alteracao date NOT NULL,
  usuario_ult_alteracao VARCHAR(150) NOT NULL,
  versao INT NOT NULL,
  ativo VARCHAR(1),
  celular VARCHAR(100),
  cidade_nascimento VARCHAR(50),
  cpf VARCHAR(14),
  agencia_conta_banco VARCHAR(10),
  banco_conta_banco VARCHAR(10),
  banco_pis_pasep VARCHAR(10),
  conta_conta_banco VARCHAR(10),
  data_pis_pasep date,
  gera_pasep VARCHAR(1),
  numero_pis_pasep VARCHAR(20),
  tipo_pagamento_conta_banco VARCHAR(10),
  data_incorporacao date,
  data_nascimento date,
  categoriacnh VARCHAR(20),
  datactpsidentidadep date,
  data_carteira_profissional date,
  data_emissaocnh date,
  data_expedicao_documentom date,
  data_expedicaorg date,
  numerocnh VARCHAR(20),
  numero_carteira_profissional VARCHAR(20),
  numero_identidade_profissional VARCHAR(20),
  numerorg VARCHAR(9) NOT NULL,
  numero_titulo_eleitor VARCHAR(20),
  orgao_expeditorrg VARCHAR(20),
  secao_titulo_eleitor VARCHAR(10),
  serie_carteira_profissional VARCHAR(10),
  serie_identidade_profissional VARCHAR(10),
  tipo_identidade_profissional VARCHAR(20),
  tiporg VARCHAR(20),
  ufcnh VARCHAR(255),
  uf_carteira_profissional VARCHAR(255),
  uf_identidade_profissional VARCHAR(255),
  ufrg VARCHAR(255),
  uf_titulo_eleitor VARCHAR(255),
  validadecnh date,
  zona_titulo_eleitor VARCHAR(10),
  email VARCHAR(200),
  estado_civil VARCHAR(255),
  fone VARCHAR(100),
  grupo_sanguineo VARCHAR(255),
  ano_primeiro_emprego VARCHAR(4),
  data_censo date,
  data_inatividade date,
  escolaridade VARCHAR(255),
  existe_tempo_averbado VARCHAR(20),
  motivo_inatividade VARCHAR(200),
  uf_emprego_anterior VARCHAR(255),
  nacionalidade VARCHAR(50),
  nome VARCHAR(100) NOT NULL,
  nome_guerra VARCHAR(50),
  nome_mae VARCHAR(200),
  nome_pai VARCHAR(200),
  numero_funcional VARCHAR(20) NOT NULL,
  pais_nascimento VARCHAR(50),
  prontuariohpm VARCHAR(20),
  raca_cor VARCHAR(255),
  sexo VARCHAR(1),
  tipo_cadastro VARCHAR(50),
  uf_nascimento VARCHAR(255),
  posto_graduacao INT,
  PRIMARY KEY (idfuncionario),
  idPostoGraducao INT NOT NULL REFERENCES SAFO_posto_graducao(idPostoGraducao),
  idLotacao INT NOT NULL REFERENCES SAFO_lotacao(idLotacao)
);


--#########################################################
--#########################################################


-- -----------------------------------------------------
-- Table Militar
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Militar (
  idMilitar SERIAL NOT NULL ,
  isAlocado BOOLEAN NOT NULL ,
  PRIMARY KEY (idMilitar)  ,
  idEquipe INT NOT NULL REFERENCES Equipe(idEquipe),
  SAFO_idfuncionario INT NOT NULL REFERENCES SAFO_funcionario(idFuncionario),
  idUnidade INT NOT NULL REFERENCES Unidade(idUnidade)
);

-- -----------------------------------------------------
-- Table Usuario
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS Usuario (
  idUsuario SERIAL NOT NULL ,
  login VARCHAR(50) NOT NULL,
  senha VARCHAR(50) NOT NULL,
  tipo_login INT NOT NULL,
  idmilitar int not null,
  PRIMARY KEY (idUsuario),
  foreign key(idmilitar) references militar(idmilitar)
);

CREATE TABLE historicoPostoMilitar (
	id serial NOT NULL,
	id_funcionario INT NOT NULL,
	data_saida DATE NOT NULL,
	id_posto_graduacao INT NOT NULL,
	PRIMARY KEY(id),
	PRIMARY KEY(id_funcionario) REFERENCES safo_funcionario(idfuncionario),
	PRIMARY KEY(id_posto_graduacao) REFERENCES safo_posto_graducao(idpostograducao)
);
```




# 8 - INSERT APLICADO NAS TABELAS DO BANCO DE DADOS

## 8.1 - DETALHAMENTO DAS INFORMAÇÕES
> Detalhamento sobre as informações e processo de obtenção ou geração dos dados. <br>
>    Referenciar todas as fontes referentes a : <br>
>    a) Todos os dados foram fornecidos pelo Corpo de Bombeiros Militar do Espírito Santo. Processo de obtenção coloca reuniões com stakeholder. Parte dos dados foram coletadas de uma planilha do Excel ja existente. <br>
>    b) Todos os códigos reutilizados, foram fornecidos pelo Corpo de Bombeiros Militar do Espírito Santo - CBMES. Que no caso foram algumas tabelas que já constam no Banco de Dados do CBMES, e parte de um sistema já existente. <br>
>    c) Um de nosso membros trabalha no CBMES, por isso todas e informações obtidas foram por meio do mesmo. Foram feitas um total de 3 reuniões, e alongo delas nos foi passado as informações necessárias. <br>

## 8.2 INCLUSÃO DO SCRIPT PARA CRIAÇÃO DE TABELA E INSERÇÃO DOS DADOS
Link para os codigos SQL: https://goo.gl/o9INos

> a) Executar o arquivo denominado "0 - CreateBD" para criar as tabelas. <br>
> b) Executar os arquivos na ordem de 1 até a 12. <br>
> c) ATENÇÃO!!! Se for utilizar as funções de inserção de um milhão e meio de registros, favor não executar o arquivo 8 - "insert_viatura". <br>




# 9 - TABELAS E PRINCIPAIS CONSULTAS

## 9.1 - GERACAO DE DADOS (MÍNIMO DE 1,5 MILHÃO DE REGISTROS PARA PRINCIPAL RELAÇAO)
```sql
CREATE OR REPLACE FUNCTION random_string(INTEGER)
RETURNS text AS
$BODY$
SELECT array_to_string(
    ARRAY (
        SELECT substring(
            'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz'
            FROM (ceil(random()*62))::int FOR 1
        )
        FROM generate_series(1, $1)
    ), 
    ''
)
$BODY$
LANGUAGE sql VOLATILE;


################################################################################################


CREATE or replace FUNCTION insert_viatura() 
RETURNS void AS $$
BEGIN
	FOR i IN 1..1300000 LOOP
		INSERT INTO public.viatura(isalocado, iscbmes, prefixo, placa, marca, modelo, ano, capagua, cappessoas, idcategoria, idtipoviatura, idstatus, idtipocombustivel, idunidade, idequipe, idsco)
		VALUES (false, false, random_string(4), random_string(5), random_string(10), random_string(10), 1+ round(random() * 2000), 1+ round(random() * 10),1+ round(random() * 8) , 1+ round(random() * 4),1+ round(random() * 19), 1+ round(random() * 3), 1+ round(random() * 7),1+ round(random() * 18), 1+ round(random() * 99), 1+ round(random() * 99));
	END LOOP;
END;
$$ LANGUAGE 'plpgsql';

------------------------------------------------------------------------------------------------

select insert_viatura();


################################################################################################


CREATE or replace FUNCTION insert_equipamento() 
RETURNS void AS $$
BEGIN
	FOR i IN 1..1500000 LOOP
		INSERT INTO public.equipamento(nome, marca, isalocado, idstatus, idunidade, idviatura)
		VALUES (random_string(10),random_string(10),false, 1+ round(random() * 3), 1+ round(random() * 18),1 + round(random() * 90000));
	END LOOP;
END;
$$ LANGUAGE 'plpgsql';

------------------------------------------------------------------------------------------------

select insert_equipamento();
```

## 9.2 SELECT DAS TABELAS COM PRIMEIROS 10 REGISTROS INSERIDOS

> ?????? Tirar os prints e colocar junto com os códigos correspondentes ??????

```sql
SELECT * FROM categoria LIMIT 10;
SELECT * FROM empenho LIMIT 10;
SELECT * FROM equipamento LIMIT 10;
SELECT * FROM equipe LIMIT 10;
SELECT * FROM militar LIMIT 10;
SELECT * FROM safo_funcionario LIMIT 10;
SELECT * FROM safo_lotacao LIMIT 10;
SELECT * FROM safo_posto_graducao LIMIT 10;
SELECT * FROM sco LIMIT 10;
SELECT * FROM status LIMIT 10;
SELECT * FROM tipocombustivel LIMIT 10;
SELECT * FROM tipoviatura LIMIT 10;
SELECT * FROM unidade LIMIT 10;
SELECT * FROM viatura LIMIT 10;
```

## 9.3 SELECT DAS VISÕES COM PRIMEIROS 10 REGISTROS DA VIEW

> ?????? Tirar os prints e colocar junto com os códigos correspondentes. Elaborar comandos mais complexos. ??????

```sql
CREATE VIEW dados_essenciais_das_viaturas AS SELECT isalocado, iscbmes, marca, modelo, capagua, cappessoas FROM viatura  LIMIT 10;
CREATE VIEW dados_essenciais_das_unidades AS SELECT nome, idcomandante, idsubcomandante FROM unidade LIMIT 10;
CREATE VIEW dados_essenciais_das_equipamentos AS SELECT nome, marca, isalocado, idunidade, idviatura FROM equipamento LIMIT 10;
```

## 9.4 - LISTA DE CODIGOS DAS FUNÇÕES, ASSERÇOES E TRIGGERS

## 9.4.1 - Justificativa da Trigger
> O Corpo de Bombeiro precisa do histórico dos postos/graduação já ocupados por seus militares, para que não se tenha a necessidade de se inserir manualmente esses dados foi criada essa Trigger, quando o posto do militar é atualizado ela insere um novo registro na tabela HistoricoPostoMilitar contendo o posto antigo. <br>

```sql
CREATE OR REPLACE FUNCTION militar_log_posto()
RETURNS trigger AS '
BEGIN
	IF NEW.idpostograducao <> OLD.idpostograducao THEN
		INSERT INTO historicopostomilitar(id_funcionario, data_saida,id_posto_graduacao)
		VALUES(new.idfuncionario, current_timestamp,OLD.idpostograducao);
	END IF;
	RETURN NEW;
END;
' LANGUAGE plpgsql;
-------------------------------------------------------------------------------------------------
CREATE TRIGGER log_posto_militar
	AFTER UPDATE ON safo_funcionario
	FOR EACH ROW
	EXECUTE PROCEDURE militar_log_posto();
```

## 9.4.2 - Justificativa da Assertion
> Para garantir que um equipamento esteja alocado ou não em uma viatura foi necessário criar essa Assertion, um equipamento alocado deve ter uma viatura associada quando estiver com o campo isAlocado igual a True, e um equipamento livre não tem nenhuma viatura associada quando estiver com o campo isAlocado igual a False. <br>

``` sql
CREATE OR REPLACE FUNCTION checkEquipamentoIsAlocado() 
RETURNS trigger AS '
BEGIN
	IF EXISTS (
		Select E.idequipamento FROM equipamento as E WHERE ((isalocado = FALSE) AND (idviatura IS NOT NULL)) OR ((isalocado = TRUE) AND (idviatura IS NULL))
		)
		THEN RAISE EXCEPTION ''Erro: Um Equipamento deve estar associado a uma viatura na alocacao!'';
	END IF;
	RETURN NULL;
END
'
LANGUAGE plpgsql;
-------------------------------------------------------------------------------------------------------------
CREATE TRIGGER checkEquipamentoIsAlocadoTrigger
	AFTER INSERT OR UPDATE OF isalocado ON equipamento
	FOR EACH ROW 
	EXECUTE PROCEDURE checkEquipamentoIsAlocado();
```


## 9.5 Backup do Banco de Dados <br>

* ?????? Criar .sh para fazer Backup e restauração automáticas capturando os tempos. ??????

> Detalhamento do backup. <br>
> a) Tempo <br>
> b) Tamanho <br>
> c) Teste de restauração (backup) <br>
> d) Tempo para restauração <br>
> e) Teste de restauração (script sql) <br>
> f) Tempo para restauração (script sql) <br>

## 9.6 - APLICAÇAO DE ÍNDICES E TESTES DE PERFORMANCE
> a) Lista de índices, tipos de índices com explicação de porque foram implementados <br>
> b) Performance esperada VS Resultados obtidos <br>
> c) Tabela de resultados comparando velocidades antes e depois da aplicação dos índices. <br>

## 9.7 - ANÁLISE DOS DADOS COM ORANGE
> a) aplicação de algoritmos e interpretação dos resultados <br>




# 10 - ATUALIZAÇÃO DA DOCUMENTAÇÃO/ SLIDES E ENTREGA FINAL




# 11 - DIFICULDADES ENCONTRADAS PELO GRUPO




# 12 - FORMATACAO NO GIT: https://help.github.com/articles/basic-writing-and-formatting-syntax/