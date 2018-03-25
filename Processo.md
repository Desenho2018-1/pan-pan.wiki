# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 15/03 |
| Fabíola Fleury | 19/03 |
| Roger Lenke | 25/03 |

## 1. Introdução

Este documento tem como objetivo descrever o processo de planejamento e de desenvolvimento a ser utilizado na disciplina de Arquitetura e Desenho de Software, explicando suas atividades e artefatos.

## 2. Processo

### 2.1 Processo Geral

O processo geral foi baseado no guia para o planejamento ágil de [Koppensteiner & Udo, 2009](https://www.pmi.org/learning/library/agile-guide-planning-agile-approach-6837). Neste processo, um projeto ágil é dividido em duas atividades principais:

1. Pré-Planejamento, onde são elicitados a visão do projeto, o roadmap, os requisitos e o custo do projeto.
2. Planejamento, onde é definido o planejamento das releases e das iterações.

No projeto **Pan Pan**, esse processo base foi adaptado para incluir a fase de **Desenvolvimento**, onde desenvolvimento do projeto durante as iterações são definidos. As fases anteriores também tiveram acrecidas atividades extras para melhor se adaptar às necessidades da equipe. 

A imagem abaixo descreve o processo geral, mostrando os subprocessos que o compõem. É importante lembrar que essas fases são iterativas, e alterações nos artefatos produzidos pelas atividades podem ser feitas conforme o necessário.

[[images/processo-geral.png]]

### 2.2 Subprocesso Pré-Planejamento

A fase de pré planejamento é responsável por descrever qual é o objetivo de negócio do projeto, seu custo, e fazer um planejamento de suas atividades a longo prazo. Para o **Pan-Pan**, essa fase também descreve a forma como o planejamento da gerência do projeto será realizado, assim como quais serão os artefatos utilizados para este fim. 

A imagem abaixo descreve qual será este processo. As atividades do mesmo serão descritas nos tópicos abaixo.

[[images/processo-pre-planejamento.png]]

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

[Imagem do Processo](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/process.png)
