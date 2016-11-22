# METODOLOGIA


## INTRODUÇÃO

Como é dito na documentação da MPS.BR, “O propósito do processo Gerência de Configuração é estabelecer e manter a integridade de todos os produtos de trabalho de um processo ou projeto e disponibilizá-los a todos os envolvidos.".

Dados o que a Gerência de Configuração se propõe, existem resultados que se espere que se atinja. Dado o que se espera, nosso projeto utilizou dos seguintes GCO:

* GCO 1 - Um Sistema de Gerência de Configuração é estabelecido e mantido;
* GCO 2 - Os itens de configuração são identificados com base em critérios estabelecidos;
* GCO 4 - A situação dos itens de configuração e das baselines é registrada ao longo do tempo e disponibilizada;
* GCO 5 - Modificações em itens de configuração são controladas;
* GCO 6 - O armazenamento, o manuseio e a liberação de itens de configuração e baselines são controlados;

Em relação aos atributos RAP são eles: 
* RAP 3 - A execução do processo é planejada;

* RAP 4 - A execução do processo é monitorada e ajustes são realizados.


## REPOSITÓRIOS - GIT, SVN E CVS

A Gerência de configuração está preocupada com as políticas, os procedimentos e as ferramentas utilizadas para gerenciar as mudanças de um software.  Essa possui as seguintes atividades:

* Controle de mudanças (Change Management): monitorar as mudanças no software por consumidores ou desenvolvedores e avaliar se serão implementadas, levando em consideração custo e impacto.

* Controle de versão (Version Management): monitorar as mudanças dos componentes do software e assegurar que essas não interfiram no funcionamento de outros componentes.

* Construção do Sistema (System Building): processo de criação do executável do sistema

* Gestão de Releases (Release management): processo preparar o software para entrega ao usuário final

Dito isso é necessária utilizar controle de versão para nos ajudar no desenvolvimento, manutenção do código, entre outras coisas. O controle de versão é um sistema que registra as mudanças feitas em um arquivo ou um conjunto de arquivos ao longo do tempo de forma que você possa recuperar versões específicas. Para a escolha avaliamos o CSV, SVN e Git.


### DIFERENÇAS

#### CVS
Foi um dos primeiros sistemas de controle de versão a ter fluxos alternativos de desenvolvimento e a permitir livre edição de arquivos somente-texto entre várias pessoas de um mesmo time ao mesmo tempo. A ideia de um repositório dentro das normas do cvs é no esquema de árvore, compreendendo um fluxo principal de desenvolvimento (chamado de trunk, ou tronco em português), fluxos alternativos de desenvolvimento (chamados de branches, ou galhos), em que são implementadas mudanças em separado do fluxo principal, e tags (etiquetas, que são revisões dos outros dois fluxos que não podem mais ser alteradas, ideais para indicar versões estáveis).

Utiliza uma arquitetura cliente-servidor em que todo o código é centralizado. Ideal para desenvolvimento linear, cujos projetos estejam em fase de manutenção ou pequenos melhoramentos.

#### SVN
É a evolução do modelo do CVS que resolve bem várias limitações do CVS, como a introdução dos comandos Rename e Move, que não apenas renomeia/move o arquivo como mantém seu histórico de alterações, o comando Commit (de envio de arquivos) ser verdadeiramente atômico, suportando rollbacks em caso de falhas e versionamento de arquivos não suportados pelo cvs, como links simbólicos.

#### GIT
É um controle de versão bastante diferente do cvs e svn, pois o modelo de versionamento é descentralizado (não há exatamente um fluxo central, e quando ele existe, não deve ser alterado, recebendo apenas merges de outros fluxos de desenvolvimento) e o envio de arquivos é em duas fases:
Como o git não é um servidor de arquitetura linear, é ideal para projetos em início de desenvolvimento em que conflitos são comuns e funcionalidades são desenvolvidas em separado. O processo de merge é o mais completo e tolerante dentre os três.
Decidimos escolher o Git utilizando a solução GitHub, podendo ser feito também com a Bitbucket caso futuramente precisemos de deixar o código fechado, visto que é um software do corpo de bombeiros pode haver coisas que não possam ser públicas por motivos diversos.


## DINÂMICAS DE TRABALHO

#### CENTRALIZADO
Aqui, a equipe centraliza todo o seu trabalho em um único repositório e um único branch desse repositório (master). É bom para equipes que estão iniciando com o uso do git ou nunca usaram um versionador antes. Porém é muito simples e limitada.

#### BRANCH DE FUNCIONALIDADE
Aperfeiçoa um pouco a dinâmica centralizada acrescentando flexibilidade. Nessa dinâmica, há o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

Assim, as pessoas que vão trabalhar nessa funcionalidade, poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal.
Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório.

#### GITFLOW
O Gitflow define um modelo voltado para as releases do projeto. Ele se baseia no trabalho de Vincent Driessen originalmente postado no seu blog, porém com algumas modificações por parte da Atlassian.

Enquanto ele é um pouco mais complicado que a dinâmica de Branches de Funcionalidade, ele é bom para gerenciar grandes projetos.

Nessa dinâmica, há categorias especias para cada branch. Essas categorias de branch tem significados especiais e, apenas para enumerar aqui, elas são: branch principal (master), branch de desenvolvimento, branches de releases, de funcionalidades e de reparos.

Como é possível notar, essas novas branches adicionam uma certa complexidade. E por isso é normalmente usada com equipes mais experientes e projetos mais robustos.

#### FORKING
Nessa dinâmica, ao invés de todo o código do projeto estar centralizado em um único repositório, cada contribuidor tem o seu repositório. Sendo que existe um repositório oficial que está em posse dos mantenedores oficiais do projeto.

Essa dinâmica combina muito com projetos open source, pois enquanto mantém o controle da versão oficial é possível aceitar contribuições de várias partes.

#### PULL REQUEST
Esse workflow existe para ser combinado com alguns dos outros já citados. Ele apenas especifíca que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests.

Por exemplo, João criou uma branch, no repositório de seu projeto, para desenvolver uma nova funcionalidade. Ao terminar a funcionalidade, ele criará uma pull request solicitando que as suas mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch de João à branch master.

## POLÍTICA DE TRABALHO

#### CONTROLE DE PERMISSÕES DO REPOSITÓRIO
Por segurança, existe a necessidade de controlar o acesso da equipe aos repositórios. Os membros da equipe devem ter permissão para leitura e escrita, mas não devem ter acesso às funções de administrador. Isso para evitar que qualquer acidente aconteça.

A reescrita da estória deve ser bloqueada no branch master, e bem como a sua deleção, para que não haja danos graves em casos de acidente. Porém, a reescrita da estória nos branches de funcionalidade deve ser permitida, para que a equipe tenha mais liberdade para fazer um rebase e manipular os commits para comporem uma estória mais organizada, suprimindo, retirando e repartindo os commits conforme desejável.

#### INÍCIO DE SPRINT

A cada sprint, novas tarefas são definidas para a equipe. Para cada uma das tarefas que envolvem codificação, um novo branch deve ser criado. Independentemente do tamanho da tarefa e do esforço necessário. Mesmo se a tarefa puder ser feita através em um único commit, um branch deve ser criado para ela. Isso é necessário, pois na conclusão da tarefa um pull request será criado para que a equipe revise as mudanças.

É importante notar que os branchs de funcionalidade são orientados as tarefas, e não a um membro da equipe. Logo, se mais de uma pessoa estiverem responsáveis por uma única tarefa, um único branch será criado para que elas trabalhem juntas naquela tarefa.

#### FINALIZAÇÃO DE UMA TAREFA
Quando uma tarefa for finalizada, os responsáveis pela tarefa devem abrir um pull request, solicitando a junção (merge) do branch ao master. E devem notificar o administrador do repositório, assim que possível.

E quando o administrador tomar ciência do pull request, ele deve testar a build e realizar os testes, garantindo a integridade do projeto. Se necessário, ele deve chamar outros membros da equipe para revisarem o código.

Se a funcionalidade sugerida pelo pull request não puder ser integrada ao projeto principal por qualquer motivo (por quebrar a build, por exemplo), o administrador deve avisar aos notificadores do pull request para que eles façam as alterações que forem necessárias.

#### FINALIZAÇÃO DE SPRINT
Optamos por utilizar Branch de funcionalidade em conjunto com o Pull Request. Existirá o branch principal (master) que detém a estória oficial do projeto. Quando uma nova funcionalidade for iniciada, uma nova branch deve ser criada na ponta de master.

Porem com o decorrer do desenvolvimento acabamos utilizando Branch por desenvolvedor nos caso onde todo um domínio esta a cargo de um desenvolvedor, como por exemplo todas as funcionalidade que compõem a criação de um SCO.

Assim, os membros do projeto que irão trabalhar nessa funcionalidade poderão trabalhar independentemente dos outros, e sem se preocupar em atrapalhar o funcionamento do projeto principal.

Essa dinâmica pode ser utilizada junto com a dinâmica de Pull Request para que haja maior controle do repositório. O Pull Request é um workflow que existe para ser combinado com outras políticas. Ele apenas especifica que novas contribuições podem (ou talvez devam) ser integradas ao projeto usando pull requests.

Ao terminar uma funcionalidade, é feito um pull request solicitando que as mudanças sejam revistas e então integradas ao projeto oficial quando forem aceitas.

As pull request também são um ótimo meio de discutir sobre o código, já que referenciam mudanças específicas no projeto. A equipe pode então discutir a contribuição de João e, se necessário, fazer mudanças ao código. E somente quando tudo estiver correto, a pull request será aceita, sendo feito, então, um merge da branch a branch master.

#### ATRASOS
No final do sprint é de se esperar que todas as tarefas tenham finalizado. Porém se ainda existir alguma branch de uma tarefa pendente, ela pode tranquilamente ser continuada sem prejuíso para o repositório. E, somente na sua finalização, a branch deve ser integrada ao projeto (mesmo que em outro sprint).

Contudo as pessoas responsáveis por aquele branch não serão beneficiados com todas as atualizações e melhoramentos feitos pelo resto da equipe no sprint. Para resolver isso, pode-se fazer um rebase do branch em cima do master, para dar um “ar fresco” ao branch.

Isso impede que branches com muito tempo de vida fiquem desatualizados e sem os melhoramentos feitos pelos outros membros da equipe.

#### DIRETRIZES
Existem padrões para a nomenclatura dos branches, dos usuários, para as mensagens de commits e etc. Para que assim os outros membros possam entender de maneira mais rápida do que se trata o commit e dos branches.

* Nomenclaturas
> Os branchs devem ser escritos em letras minúsculas, sem caracteres especiais, e as palavras devem ser separadas por hífen. Como por exemplo: acerto-no-css, salvar-notificacao, gerar-termo-doacao.

* Mensagem de commit
> Há um padrão de mensagens de commit para se usar com o git. A primeira linha deve descrever brevemente o que foi feito no commit, em no máximo 70 caracteres. Em seguida, deve ser deixado uma linha em branco. E em seguida, quantos parágrafos forem necessários para explicar com mais detalhes o commit. Exemplo:
>> Reorganização dos scripts de insert.
>> Havia um único script que fazia todas as inserções em todas as tabelas. Essa responsabilidade agora foi quebrada em múltiplos scripts.
>> Para conveniência foi criado um arquivo shell script que une todos esses scripts sql em um único arquivo. E para ignorar esse arquivo que é gerado, foi criado um `.gitignore`.




# ARQUITETURA

#### FERRAMENTAS UTILIZADAS

* GitHub
* Travis
* Slack

#### GITHUB
Será utilizado o GitHub como ferramenta de apoio para a gerência de configuração do projeto, como controle de armazenamento e de versão.

GitHub é um sistema de controle de versão de arquivos. Através deles podemos desenvolver projetos na qual diversas pessoas podem contribuir simultaneamente no mesmo, editando e criando novos arquivos e permitindo que os mesmos possam existir sem o risco de suas alterações serem sobrescritas.

#### TRAVIS CI
O GitHub será atrelado ao Travis. O Travis CI é um serviço de Integração Contínua na nuvem que pode ser conectado a repositórios no GitHub. Ele é gratuito para repositórios públicos e pago para repositórios privados.

A característica mais importante do CI está seu reporting. O fato de que é possível ver se um commit foi feito, teste estão falharam, quem fez o quê, quando e como, tudo isso é notificado por e-mail, essas coisas fazem do Travis uma ferramenta valiosa no conjunto de ferramentas de um projeto.

Toda vez que dermos um push no nosso repositório do GitHub, o Travis irá executar os seguintes passos:
* Criar uma máquina virtual em branco
* Pegar o código-fonte no GitHub
* Fazer o deploy da aplicação
* Rodar os testes
* Notificar o usuário (via e-mail, por exemplo, mas no nosso caso será via Slack)

#### SLACK
Slack é um software de comunicação de equipes com suporte a canais, conversas privadas, integração com serviços externos.

O Slack conta com milhares de integrações de outros serviços, como o popular Trello. Você é notificado, por exemplo, sobre cards que mencionam seu nome ou prazos finais de tarefas que estão se aproximando, tudo isso diretamente no ambiente de discussão da sua equipe. Dito isso usaremos isso, mas integrado com o Travis, ou seja, aquela função do Travis de notificação por e-mail que foi citada acima agora essas notificações serão redirecionadas para o grupo do projeto no Slack, também deixando nossos e-mails mais limpos.




# REFERÊNCIAS

#### SOFTEX. MPS.BR - Melhoria de Processo do Software Brasileiro: Guia Geral MPS de Software. Disponível em: <http://www.softex.br/wp-content/uploads/2013/07/MPS.BR_Guia_Geral_Software_2012-c-ISBN-1.pdf>. Acesso em: 25 out 2016.

#### LEDS. Política de Versionamento com o Git. Disponível em: <https://docs.google.com/document/d/1pK-mHVPaQ5UowujS13bHBMRMVQ0ydXvl1aH7N_c5hm8/pub>. Acesso em: 25 out 2016.

#### GIT. Pro Git Book. Disponível em: <https://git-scm.com/doc>. Acesso em: 14 nov 2016.