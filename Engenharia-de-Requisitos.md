# ﻿**Histórico de edição**

| Autor | Data |   
| ----- | ----- |
| Pablo Diego | 15/03 |
|Josué Nascimento|15/03|
|Fabíola Fleury|15/03|
|Josué Nascimento|16/03|
|Fabíola Fleury|17/03|
|Josué Nascimento|19/03|
|Álax Alves|26/03|
|Josué Nascimento|27/03|

# 1. Elicitação de Requisitos

A Elicitação de Requisitos pode ser definida como o processo de compreensão dos requisitos dos _stakeholders_, e o primeiro estágio para a construção do entendimento sobre o problema que o software deve resolver. É um processo fundamentalmente humano onde são identificados os _stakeholders_ e estabelecidas as relações entre o cliente e o time de desenvolvimento (IEEE, 2004).

## 1.1 Brainstorm

Para a elicitação inicial dos requisitos do projeto, será utilizada a técnica de brainstorm entre os membros da equipe, buscando ideias e soluções para os problemas que iremos solucionar.  

Brainstorming é uma técnica de grupo utilizada para criar novas ideias para o projeto e/ou encontrar soluções para um problema específico, além de possibilitar o diagnóstico de problemas em pouco tempo. O Brainstorm é composto de duas fases: a geração de ideias e a busca da solução. Durante a geração de ideias iremos exercitar a criatividade da equipe para o problema proposto, buscando apresentar todas as possibilidades que agregariam valor a nossa solução.  

Na busca da solução iremos priorizar as ideias apresentadas na fase anterior, concatenando ideias similares ou que funcionam bem juntas, definindo então as features do sistema que geram mais valor, cabem no escopo e recursos do projeto.  

## 1.2 5W1H

Para auxílio na definição do escopo da solução, iremos utilizar uma adaptação do modelo 5W2H, removendo a questão "how much", que ajuda a definir os custos do projeto. Esta decisão foi tomada pelo caráter educacional e acadêmico do projeto, onde os custos de desenvolvimento são mínimos e não condizentes com a realidade de mercado, mas a criação de estimativas pelo o time destes custos é árdua. Partindo desse situação teremos aplicação do 5w1H.

A ferramenta 5W1H pode ser definida sendo um documento de forma organizada que identifica as ações e as responsabilidades de quem irá executar, através de um questionamento. A lista de verificação deve ser estruturada de forma que permita rápida identificação dos elementos que serão necessários a implementação do projeto.

## 1.3 Prototipação

A Prototipação é uma técnica de elicitação de requisitos comumente utilizadas para levantamento de Requisitos.

Essa técnica consiste em dois tipos <b>Descartável</b> e <b>Evolutiva</b>.

<b>Prototipação Evolutiva:</b> O protótipo é incrementado ao longo do projeto, na medida em que o projeto evolui, o prototipo acompanha a evolução.

<b>Prototipação Descartável:</b> É descartáveis são criados com a função de ilustrar para os usuários e/ou clientes do sistema o que o analista entendeu sobre os requisitos que deverão ser contemplados no
produto.

## 1.4 Moscow

MoSCoW é uma técnica de priorização de requisitos muito conhecida na qual se elabora uma tabela capaz de mostrar quais requisitos são prioritários e o por quê. Nessa técnica cada item verificado é atribuído a uma das letras M, S, C ou W, de modo que, a letra M vem da palavra *Must*(Deve ter), S vem de *Should*(Deveria ter), C representa *Could*(Poderia ter) e W que vem de *Want*(Interessante ter). Os requisitos atribuídos a M são os mais prioritários da aplicação, seguidos pelos atribuídos a S, C e por último, de prioridade muito baixa, os requisitos de W.
 
|Prioridade|Id|Descrição|Comentários|Valor do Negócio|
 |----------|:-----:|:-----:|:-----:|:-----:|
 |Alta|1|**Como** um usuário do Pan Pan! **gostaria** de cadastrar membros **para** manter registro dos integrantes.|Funcionalidade indispensável, pois os usuários precisam ser capazes de organizar seus registros.|Must Have|

## 1.5 RichPicture

Para entendermos um _RichPicture_ e seu contexto, precisamos primeiro entender o que é rastreabilidade e a sua importância no nicho de Engenharia de Requisitos, assim sendo, temos que _rastreabilidade_ define a capacidade de _rastrear_ um requisito, desde o que motivou sua existência até a funcionalidade que o satisfaz, em outras palavras, permite "voltar no tempo" com um requisito, até a fonte de informação ou _stakeholder_ que propôs sua criação, bem como a forma que deve se comportar - isso já falando de implementação. No final das contas, o que queremos dizer é que um requisito é rastreável se for possível recuperar facilmente todos os artefatos, documentos, motivações, até mesmo conversas que estão relacionadas a ele.

A importância da rastreabilidade está atrelada ao gerenciamento, manutenção e evolução de um projeto. Isso acontece porque o _rastro_ permite que os membros entendam melhor o contexto, as dificuldades, a origem das funcionalidades implementadas e requisitos e também tomem melhores e mais justificadas decisões, assim garantindo uma maior segurança ao próprio projeto.

Junto a Rastreabilidade, temos a Pré-Rastreabilidade, esta irá abranger o contexto que existia antes da implementação da aplicação, que é exatamente o que o RichPicture se propõe a fazer.

Basicamente, _RichPictures_ são representações pictóricas de sistemas ambientais ou sociais. Eles podem ajudar a organizar situações complexas e identificar os problemas subjacentes, incluindo todos os elementos relevantes e os _stakeholders_ de um sistema. É um modelo informal, de simples entendimento e sua intenção é que seja construído colaborativamente com o cliente. 

Pode auxiliar em muitíssimos aspectos, dentre eles: identificação de processos de negócio, requisitos dos processos de negócio, envolvidos nos processos de negócio e suas responsabilidades, relacionamentos entre processos e envolvidos, além de facilitar também na identificação de potenciais problemas e conflitos. 

A "convenção" adotada para desenhar rege que comecemos com um aspecto em foco, ou seja, no centro de uma página em branco, e acrescentemos posteriormente fatores, processos, aspectos, e outros mais que estejam relacionados a "problemática" inicial.

## 1.6 NFR FrameWork

O **NRF** é um framework para modelagem de **requisitos não-funcionais**, sendo que esses são explicitamente representados como metas a serem obtidas. As metas são normalmente representadas por gráficos _SIG_ (_Softgoal Interdependency Graph_).

Através do modelo é possível identificar relacionamentos e conflitos entre os requisitos que, inicialmente, não eram observados. O modelo permite decompor os requisitos não-funcionais ao nível operacional, para garantir que as necessidades descritas pelos _stakeholders_ estão sendo realmente atendidas, e também como o cumprimento de determinado requisito impacta no outro.

# 2. Tipos de Requisitos

Os requisitos são divididos de acordo com os três níveis definidos pelo processo: Portfólio, Programa e Time. É definido entre eles também uma rastreabilidade.

### Habilitadores (Hxx00)

Os habilitadores existem nos três níveis, também conhecidos como requisitos não-funcionais, são responsáveis por habilitar e dar suporte para o negócio. Serão a depender dos níveis em que se encontram, por exemplo:

- EH00 (Épico Habilitador)

- FH00 (Feature Habilitadora)

- USH00 (História de usuário habilitadora)

### Épicos (E00)

São definições que guiam a visão do portfólio do produto, sendo de maior generalização. Eles são documentados utilizando uma adaptação do **Lightweight Business Case** definido pelo SAFe, demonstrado pela tabela a seguir. 	

![Lightweight Business Case](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/business_case.png)

### Features (F00)

São funcionalidades que endereçam problemas do usuário, derivadas dos épicos. São descritas por meio de uma frase.

### História de Usuário (US00)

Descrevem, em nível de time, as features. Podem haver histórias originadas no _backlog_ do time, para atender alguma necessidade específica. São escritas utilizando voz de usuário:

> Eu como [papel] desejo [atividade] para [valor]

# 3. Rastreabilidade

Fundamental para a análise de impacto de mudanças, entendimento da relação do requisito em relação ao todo do projeto, suas precedências e prioridades, a rastreabilidade dos requisitos nesse projeto será feita de forma horizontal e vertical, como ilustrado abaixo.

![Rastreabilidade](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/traceability.png)

Além disso, será também rastreável a evolução do requisito em relação ao tempo e suas possíveis alterações. Todos esses dados e análises serão mantidos dentro do github, por meio da integração com a ferramenta ZenHub e a utilização de issues.

Cada issue representará um requisito, e possuirá uma *label* que indicará o seu nível (épico, *feature* ou história de usuário), além de identificação caso seja não funcional (habilitador), e se depende de outros requisitos.
Em cada issue, também é guardado um histórico de alterações e seu caminho percorrido pelo quadro *kanban*.

# 4. Referencial teórico

- YOUSUF, M.; ASGER, M. Comparisson of various requirements elicitation techniques.
2015.
- IEEE. Swebok v.3. 2004.

- SCALED AGILE. SAFe® 4.0 Introduction Overview of the Scaled Agile Framework® for Lean Software and Systems Engineering​. A Scaled Agile, Inc. White Paper July, 2018.

- PONTES, H. L. J; et al. (2005). Melhoria no sistema produtivo de uma fábrica de café:
estudo de caso. In Simpósio de Engenharia de Produção, 12, Bauru. Anais... São Paulo:
SIMPEP, 2005.
