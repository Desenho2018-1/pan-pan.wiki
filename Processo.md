# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 15/03 |
| Fabíola Fleury | 19/03 |
| Roger Lenke | 25/03 |
| Roger Lenke | 27/03 |
| Roger Lenke | 31/03 |

## 1. Introdução

Este documento tem como objetivo descrever o processo de planejamento e de desenvolvimento a ser utilizado na disciplina de Arquitetura e Desenho de Software, explicando suas atividades e artefatos.

## 2. Processo

### 2.1 Processo Geral

O processo geral foi baseado no guia para o planejamento ágil de [Koppensteiner & Udo, 2009](https://www.pmi.org/learning/library/agile-guide-planning-agile-approach-6837). Neste processo, um projeto ágil é dividido em duas atividades principais:

1. Pré-Planejamento, onde são elicitados a visão do projeto, o roadmap, os requisitos e o custo do projeto.
2. Planejamento, onde é definido o planejamento das releases e das iterações.

No projeto **Pan Pan**, esse processo base foi adaptado para incluir a fase de **Desenvolvimento**, onde desenvolvimento do projeto durante as iterações é detalhado. As fases anteriores também tiveram acrecidas atividades extras para melhor se adaptar às necessidades da equipe.

A imagem abaixo descreve o processo geral, mostrando os subprocessos que o compõem. É importante lembrar que essas fases são iterativas, e alterações nos artefatos produzidos pelas atividades podem ser feitas conforme o necessário.

[[images/processo-pan-pan-6.png]]

[Clique aqui para abrir uma versão ampliada do processo](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/processo-pan-pan.png)

### 2.2 Subprocesso Pré-Planejamento

A fase de pré planejamento é responsável por descrever qual é o objetivo de negócio do projeto, seu custo, e fazer um planejamento de suas atividades a longo prazo. Para o **Pan-Pan**, essa fase também descreve a forma como o planejamento da gerência do projeto será realizado, assim como quais serão os artefatos utilizados para este fim.

A imagem abaixo descreve qual será este processo. As atividades do mesmo serão descritas nos tópicos abaixo.

[[images/processo-pre-planejamento.png]]

[Clique aqui para abrir uma versão ampliada do subprocesso](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/processo-pre-planejamento.png)


#### 2.2.1 Subprocesso Planejar Gerenciamento

O subprocesso planejar gerenciamento, incluido na fase de Pré-Planejamento do processo geral, tem como objetivo definir quais serão os artefatos que guiarão o gerenciamento do projeto. Desta forma, as atividades deste projeto são destinadas à produção destes artefatos, sendo todas elas feitas em paralelo, para acelerar o andamento do projeto.

A escolha destes artefatos em específico se deu de maneira arbitrária, de acordo com a experiência que a equipe teve em outros projetos.

[[images/subprocesso-planejar-gerenciamento.png]]

A seguir segue a descrição de cada atividade.

|Atividade|Entrada|Saída|Descrição|
|:--:|:--:|:--:|:--:|
|Definir Plano de Qualidade|--|Plano de Qualidade|Esta atividade tem como objetivo conduzir à produção do Plano de Qualidade. O plano de qualidade define qual será a metodologia usada para gerenciar a qualidade do projeto, descrevendo conceitos como qual será o foco de qualidade e os objetivos de medição.|
|Definir Gerenciamento do Tempo|--|Plano de Gerenciamento do Tempo|Esta atividade conduz à produção do Plano do Gerenciamento do tempo, que indica qual será o método utilizado pela equipe para estimar a produção do projeto a longo prazo, bem como suas políticas de controle.|
|Definir Políticas do Repositório|--|Políticas do Repositório|Esta atividade conduz à produção do documento de Políticas do Repositório, que descreve quais serão as políticas de _branches_, nomeclatura e contribuição para se desenvolver funcionalidades do projeto.|

#### 2.2.2 Subprocesso Requisitos

O subprocesso Requisitos, incluido na fase de Pré-Planejamento do processo geral, tem como objetivo definir qual será o processo e as técnicas utilizadas para que o contexto do projeto seja compreendido e para que os requisitos sejam elicitados.

[[images/subprocesso-requisitos.png]]

[Clique aqui para visualizar o processo em uma imagem ampliada](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/subprocesso-requisitos.png)

Abaixo segue a descrição de cada atividade.

|Atividade|Entrada|Saída|Descrição|
|:--:|:--:|:--:|:--:|
|Compreender contexto do problema|Brainstorm, Diagrama de Causa e Efeito|NFR, Rich Picture, Documento de Requisitos do projeto|A atividade de compreender o contexto do problema descreve a fase inicial de requisitos. Nesta fase, o objetivo é compreender qual o problema do cliente e quais são suas necessidades. Essa compreensão se dá com o brainstorm e com o diagrama de causa e efeito, que é fruto desta técnica. Ambos estes artefatos permitem que sejam gerados artefatos para descrever o problema, como o Rich Picture. O Documento de Requisitos do Projeto é o principal artefato gerado nesta atividade, sendo nele que os requisitos serão elicitados e descritos em seus diferentes níveis. O documento que descreve os requisitos funcionas em não funcionais utilizando o NFR Framework também auxilia na definição dos requisitos em diferentes patamares.|
|Identificar Fluxo de Valor|--|Épicos|A atividade de identificar o fluxo de valor tem como objetivo identificar, no contexto do problema, qual é sua causa raiz e qual será o produto desenvolvido para resolver esta causa raiz. Esta solução escolhida é o [Épico](https://www.scaledagileframework.com/epic/), que será integrado ao Documento de Requisitos do Projeto como a elicitação de um requisito em seu nível mais alto.|
|Identificar Features|--|Features|A atividade de identificar features tem como objetivo descrever a solução identificada por meio dos épicos em **Features**. Uma feature é uma funcionalidade que será passível de execução pelo usuário/usuários do sistema a ser desenvolvido, sendo ela testável e passível de medição. As features identificadas serão integradas ao Documento de Requisitos do Projeto, como requisitos no nível de solução.|

### 2.3 Subprocesso Planejamento

O subprocesso Planejamento, incluido no processo geral, tem como objetivo descrever as atividades que serão realizadas para a produção das **Features** da solução proposta. Esse subprocesso também contempla as atividades de arquitetura da solução.

[[images/subprocesso-planejamento.png]]

Abaixo segue a descrição de cada atividade.

|Atividade|Entrada|Saída|Descrição|
|:--:|:--:|:--:|:--:|
|Planejar Roadmap do Projeto|Features|Roadmap|A atividade de planejar o roadmap do projeto tem como objetivo permitir a equipe que realize um planejamento de quando as features do projeto serão executadas e de qual será a duração do projeto. Esta atividade recebe as features como entradas para produzir o **Roadmap**. O **Roadmap** é um artefato do SAFe que representa um planejamento do projeto ao longo prazo. No **Pan-pan**, o Roadmap pode ser encontrado na página de [milestones do projeto][milestone].
|Desenvolver Arquitetura do Projeto|--|Documento de Arquitetura|Esta atividade tem como objetivo permitir com que a equipe faça um estudo e planeje, em alto nível, qual será a arquitetura do projeto. Esta decisão inclui definir a linguagem de programaçãoa ser utilizada e sua versão, as restrições e limitações de desenvolvimento, e o nível mais alto de arquitetura. Todas estas decisões devem estar presentes no [Documento de Arquitetura][arquitetura]|
|Planejar Release|Features Priorizadas|Product Backlog, Diagrama de Classes, Diagrama de Caso de Uso|A atividade de Planejar release tem como objetivo tornar específicos quais serão os passos necessários para a implementação de uma **feature** priorizada, descrevendo-as por meio de **Histórias de Usuário**. Uma história de usuário é um pequeno pedaço de uma funcionalidade do usuário descrita utilizando a **voz do usuário**. O conjunto de histórias de usuário que descrevem uma feature formam o artefato conhecido como **Product Backlog**. Além deste artefato, essa atividade também tem como objetivo realizar o planejamento arquitetural da funcionalidade, utiliando o Diagrama de Classes e o Diagrama de Caso de Uso. É importante ressaltar que não serão feitos artefatos diferentes para cada Feature. Ao invés disso, a cada release, uma feature será planejada arquiteturalmente e esse planejamento será integrado aos artefatos já existentes.|
|Planejar Iteração|Product Backlog|Sprint Backlog|A atividade de **Planejar Iteração** descreve o planejamento das iterações a serem realizadas para o desenvolvimento de uma história de usuário, as **Sprints**. Uma sprint é um período de uma semana na qual os desenvolvedores realizam a codificação necessária para finalizar uma história de usuário. O planejamento desta sprint escolhe quais serão as histórias a serem desenvolvidas neste período de uma semana, assim como a especificação de cada uma das histórias em **Tasks** e **Critérios de Aceitação**, que ajudam os desenvolvedores a saberem qual serão os passos necessários para a finalização de uma história e o que é necessário para que ela seja aceita.|
|Repriorizar Product Backlog|Product Backlog|--|Esta atividade tem como objetivo indicar a repriorização do Product Backlog, caso a equipe não tenha sido capaz de finalizar todas as histórias de usuário do sprint backlog na sprint que foi finalizada. Essa repriorização é necessária para que a equipe consiga replanejar as suas releases.|
### 2.4 Subprocesso Desenvolvimento

O subprocesso Desenvolvimento, incluido no processo geral, tem como objetivo descrever as atividades e artefatos que serão realizadas para que o **Sprint Backlog** seja finalizado. Esse subprocesso também informa como serão gerenciados os artefatos de arquitetura durante o desenvolvimento do projeto.

[[images/subprocesso-desenvolvimento.png]]

Abaixo segue a descrição de cada atividade.

|Atividade|Entrada|Saída|Descrição|
|:--:|:--:|:--:|:--:|
|Desenvolver e testar história de usuário|Sprint Backlog|--|A atividade de desenvolver e testar a história de usuário é a atividade que explicita o desenvolvimento de uma história de usuário em código. O ato de testar essa funcionalidade se refere ao **teste unitário**, que é parte integral do desenvolvimento no projeto Pan-Pan.|
|Atualizar Artefatos de arquitetura|Diagrama de Caso de Uso, Diagrama de Classes|--|Esta atividade tem como objetivo indicar em que parte do processo os documentos de arquitetura (Diagrama de Caso de Uso e Diagrama de Classes) serão atualizados. Neste ponto, as histórias desenvolvidas e testadas terão criado modificações nas classes do projeto e, possívelmente, novos fluxos na feature, e é responsabilidade do desenvolvedor que fez as histórias criar uma nova versão dos artefatos de acordo com estas modificações.|
|Retrospectiva da Sprint|--|--|A retrospectiva da sprint é um ritual do [Scrum][scrum] que permite com que a equipe reflita sobre quais foram os pontos fortes e quais foram os pontos fracos da sprint que passou. Esse ritual é útil porque permite com que a equipe busque sempre melhorar a cada iteração.|
|Revisão da Sprint|--|--|A revisão da sprint é um ritual do [Scrum][scrum] que visa expor todas as funcionalidades e histórias de usuário que foram desenvolvidas naquela iteração, para todos os membros da equipe.|

[scrum]:https://github.com/Desenho2018-1/pan-pan/wiki/Metodologia-Utilizada#scrum
[arquitetura]:https://github.com/Desenho2018-1/pan-pan/wiki/Documento-de-Arquitetura
[milestone]:https://github.com/Desenho2018-1/pan-pan/milestones
