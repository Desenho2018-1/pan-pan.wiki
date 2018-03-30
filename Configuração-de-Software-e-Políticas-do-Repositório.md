## Histórico de modificações

| Data | Autor |
|:----:|:-----:|
|18/03|Pablo Diego|
|24/03|Pablo Diego|
|25/03|Pablo Diego|
|26/03|Álax Alves|
|27/03|Roger Lenke|

## 1. Introdução
Neste documento, será descrito o planejamento dos principais itens relevantes em relação a Gerência de Configuração do Projeto. Objetiva-se por meio deste, definir as Políticas de Configuração do projeto, que serão utilizadas ao longo do desenvolvimento e manutenção do mesmo. 

## 2. Objetivo
O objetivo deste documento é orientar a equipe na contribuição com o repositório e o projeto, apresentando padrões, políticas, ferramentas, instruindo sobre o ambiente de desenvolvimento e qualquer atividade de configuração necessária.

## 3. Itens de configuração
Os itens de configuração para este projeto são o **código** disposto no repositório e a **documentação** apresentada na wiki. Sendo eles:
* **Documento**: Arquivo de texto contendo os planejamentos, descrição do produto e projeto, relatos de reunião ou do fluxo de projeto.
* **Código**: Artefato composto por um conjunto de arquivos de texto, contendo código de uma ou mais linguagens de programação ou marcação.

## 4. Ferramentas
Para o projeto são utilizadas algumas ferramentas. A tabela a seguir relaciona as ferramentas utilizadas e sua respectiva função.

|Ferramenta| Descrição de Uso|
|:----:|:---------:|
|Git|Ferramenta utilizada para controle de versões e gerenciamento do código produzido e da própria documentação inerente ao código|
|Github|Responsável pela hospedagem do código fonte, documentações e outros itens do projeto|
|Docker|Utilizado para automatizar a configuração do ambiente de desenvolvimento, garantir que os desenvolvedores trabalhem em ambientes padronizados e eliminar problemas de compatibilidade|
|Zenhub|Utilizado para gerenciar as issues e milestones do projeto|
|Travis CI|Utilizado para manter a integração contínua no repositório do GitHub, e será configurado em todas as <i>branches</i>| 

## 5. Repositório de código
### 5.1 Política de Commits
Adota-se para este projeto padrões para o comentário e execução dos commits. O idioma padrão para efetuar commits neste repositório é o inglês. As mensagens devem ser sucintas e expressarem de forma clara e objetiva a ação do commit.

Como exemplo, considere o trabalho da construção de uma tela inicial da aplicação. O commit deverá ser efetuado como segue:
```
git commit -m "Create new home Screen"
```

Atente ainda para os seguintes aspectos:
* O commit deve iniciar com letras maiúsculas.
* O commit deve iniciar com verbo no infinitivo.

Caso o trabalho tenha sido realizado por mais de um autor. O commit deverá possuir a assinatura das pessoas envolvidas. Nestes casos deve-se utilizar a flag `--author` ou a opção `signed-off-by`, de maneira que o trabalho de todos desenvolvedores possa ser refletido por sua contribuição.
Como exemplo, veja as instruções:
```
git commit --author
```
```
git commit -s
```

### 5.2 Política de Branches
O repositório possui uma branch `master`, que possui objetivo de manter a versão estável do projeto.
Possui também uma branch para desenvolvimento chamada `devel`, cujo objetivo é manter-se atualizada.
Desta forma nenhum commit deve ser efetuado diretamente nestas branchs. As alterações devem ser criadas inicialmente em branchs de funcionalidades ou de configuração e correção, toda branch de funcionalidade deve ser criada a partir da branch devel. 

A imagem a seguir, ilustra como deve ser a organização das branchs e os eventos de criação e merge de acordo com o [Git Flow](https://leanpub.com/git-flow/read).
[[https://leanpub.com/site_images/git-flow/git-workflow-release-cycle-2feature.png]]

Como pode ser visto, após a etapa de desenvolvimento em uma branch de funcionalidade ser concluída, deve ser submetido um pull request antes do merge da mesma. O pull request deve ser conferido por um membro da equipe e se estiver em conformidade, então o pull request é aceito. 

### 5.3 Padrões para criação e uso das branches
Deve-se criar novas branches para trabalho em Histórias de usuário seguindo padrão [GitFlow](https://datasift.github.io/gitflow/IntroducingGitFlow.html). Estas devem ser galhos da branch `devel`, e devem seguir a nomenclatura indicada abaixo, redigidas no idioma inglês. 

### 5.4 Padrões para Histórias de Usuário
Branches de Histórias de Usuário devem seguir a convenção `cammel case` e usar o prefixo `US`. Exemplo: `US_[NomeDaUSEmCamelCase]`.

### 5.5 Padrões para Correções e Configuração
Seguindo o padrão para as branchs de correção de algum defeito ou configuração de ferramentas novas, o padrão para nomenclatura será `FIX_[NomeDaCorreçãoOuConfiguracao]`

## 6. Repositório de documentação
O repositório de documentação é encontrado na [wiki](https://github.com/Desenho2018-1/pan-pan/wiki) do projeto. Seu objetivo é armazenar a documentação proveniente do projeto, bem como, as práticas adotadas pela equipe de desenvolvimento. Este repositório segue especificações semelhantes ao repositório de código. Os commits devem seguir o mesmo padrão. Porém, os documentos devem ser mantidos na branch master e não há instruções a respeito da criações de novas branches.

## 7. Monitoramento e controle
O monitoramento e o controle de todas as atividades do projeto será feito somente pelo repositório do github. O processo abaixo exemplifica como é feito esse controle. Segue também uma descrição de suas atividades.

[[images/activity-control.png]]

### 7.1 Atividades do processo

#### 7.1.1 Definir milestone

O planejamento do Projeto **Pan Pan** será realizado por **milestones**. Uma milestone é um marco no ciclo de vida de um projeto. Ela indica em qual ponto no projeto haverá uma mudança de fase, uma grande entrega, ou outro evento importante.

Neste projeto, as **milestones** são definidas de acordo com o [Plano de Ensino da Disciplina de Arquitetura e Desenho de Softwaare](https://aprender.ead.unb.br/mod/resource/view.php?id=46155). Novas milestones podem ser criadas de acordo com mudanças neste plano de ensino, ou de acordo com novas demandas da equipe.

#### 7.1.2 Definir atividades da milestone

Esta atividade tem como objetivo escolher quais serão as atividades que vão ser realizadas no prazo de uma milestone. A escolha destas atividades se dará com a **demanda de artefatos** ou de acordo com o **product backlog**.

A **demanda de artefatos** está mais ligada a fase de planejamento de um projeto. Ela descreve quais são os artefatos exigidos pelo [Plano de Ensino](), ou artefatos que a equipe de projeto acha necessário ter. Um **artefato** é um conjunto de informações auto-descritivas e concretas que auxiliam a um gerente de projeto a gerenciar esse mesmo projeto ([Nigam & Caswell, 2003](https://dl.acm.org/citation.cfm?id=1014805)). Exemplos de artefatos são os planos de gerenciamento, o documento de requisitos, ou mesmo este cronograma.

O **product backlog** é o conjunto de histórias de usuário, ou funcionalidades, que serão realizadas no prazo de uma milestone. Mais informações sobre o **product backlog** podem ser encontradas em []().

#### 7.1.3 Priorizar atividades da milestone

As atividades da milestone devem ser priorizadas, de maneira que sempre sejam considerados dois aspectos no momento de decidir qual atividade será realizada primeiro:

1. Essa atividade é importante para o cliente do projeto?
2. Essa atividade é importante para a equipe do projeto?

As atividades que agregarem mais valor para o cliente do projeto serão alocadas prioritariamente em relação às atividades que são mais importantes para a equipe. É importante saber que **está estrutura de priorização pode mudar de acordo com a dependência entre atividades, ou de acordo com novas entregas adicionadas ao [Plano de Ensino]()**.

A decisão da importância de uma atividade é papel do [Product Owner]().

#### 7.1.4 Alocar no Roadmap

Caso a atividade priorizada na milestone seja uma  **funcionalidade**, ela será alocada no [Roadmap](). O Roadmap é um artefato do [SAFE]() que é um cronograma e uma previsão de quando cada feature será finalizada.

#### 7.1.5 Definir Deadline

Caso a atividade priorizada na milestone esteja relacionada a produção de um artefato, este terá uma **deadline** definida para a sua entrega. Isso acontece porque a equipe entende que a produção de artefatos deve ser **independente de sprints**, já que a maior parte dos artefatos será produzida na fase de pré-planejamento, onde não existem sprints.

As deadlines para a produção de um artefato serão definidas de maneira arbitrária pelos membros da equipe, assim como a escolha do membro que irá produzí-lo.

## 8. Referências
* PMI. *Um guia do conhecimento em gerenciamento de projetos.* Guia PMBOK® 5a. ed. - EUA: Project Management Institute, 2013

* **PlataformaJogosUnB**. Plano de Gerenciamento de Configuração de Software. Disponível em <[https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software](https://github.com/fga-gpp-mds/2017.1-PlataformaJogosUnB/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o-de-Software)>