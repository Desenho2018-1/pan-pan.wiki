# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Roger Lenke | 14/03 |
| Josué Nascimento | 14/03 |
| Pablo Diego | 15/03 |
| Josué Nascimento | 15/03 |
| Rodrigo Oliveira | 15/03 |
| Álax Alves | 19/03 |

## Sumário

[1. Sessão de Brainstorm](#1-sess%C3%A3o-de-brainstorm)
- [1.1 Geração de Ideias](#11-gera%C3%A7%C3%A3o-de-ideias)
- [1.2 Busca da solução](#12-busca-da-solu%C3%A7%C3%A3o)
[2. Diagrama de causa e efeito](#2-diagrama-de-causa-e-efeito)
[3. Referencial teórico](#3-referencial-te%C3%B3rico)

## Mas o que é Elicitação?

### Contextualizando...

O dicionário nos diz que _Elicitar_ consiste em descobrir, tornar explícito, obter o máximo de informações para o conhecimento do objeto em questão. De modo que, cabe a elicitação, em conjunto a outras técnicas, a tarefa de identificar os fatos que compõem os requisitos do sistema, de forma a prover o mais correto e mais completo entendimento do que é demandado daquele _software_.

### Elicitação

'A Elicitação de Requisitos é uma fase muito importante em qualquer projeto de desenvolvimento de software, pois se elaborada de maneira incorreta, todo o projeto estará comprometido. É importante, pois é nesse momento que identificamos e definimos a estratégia de desenvolvimento do software.' - Thiago Pereira, iMasters.

### Elicitação no contexto do projeto 

Tomando como base a importância da Elicitação de Requisitos descrita no tópico anterior, como grupo decidimos planejar uma semana de elicitação totalmente incremental e maleável, o que infere que poderão haver alterações e que o time estará disposto a abraçar essas alterações.

# Resultados

## 1. Sessão de Brainstorm

_Brainstorming_ é uma dinâmica em grupo, usada em várias empresas, start-ups, projetos e etc como uma técnica para resolver problemas específicos, para desenvolver novas ideias ou projetos, para juntar informação e para estimular o pensamento criativo. É um processo bastante comum realizado em sessões, onde um grupo de pessoas se reúne e expressa seus pensamentos e ideias para que possam chegar a um consenso ou até mesmo novos conceitos, gerando ideias inovadoras.

Se utilizando desta técnica, além de utilizarmos para alinhamento da equipe em relação as funcionalidade que irão compor o sistema, foi realizado um _brainstorming_ em duas etapas.

Primeiramente  todos os membros presentes durante a sessão deram sugestões sobre possíveis funcionalidades para compor o sistema e em um segundo momento procuramos priorizar as funcionalidades com o que é considerado de maior relevancia ,
selecionando as que farão parte do sistema e serão implementadas.

### 1.1 Geração de Ideias

As seguintes funcionalidades foram abordadas durante a geração de ideias:

* Cadastro de banda<br/>
* Cadastro de membros<br/>
* Procura por membros temporários/permanentes para a banda<br/>
* Perfil de cada banda<br/>
* Convidar banda para um evento<br/>
* Área mínima para cadastro sem estar afiliado a uma banda<br/>
* Área da banda, similar a uma organização no git<br/>
* Gerenciar membros da banda<br/>
* Marcação de ensaios com dia/horário<br/>
* Calendário, múltiplos eventos<br/>
* Marcar eventos<br/>
* Colocar músicas novas em votação para serem tocadas num evento<br/>
* Disponibilizar documentos/cifra/letra/áudio de músicas<br/>
* Quadro de anotações/lembretes<br/>
* Sistema de notificações (feed)<br/>
* Separar o repertório (setlist) para cada evento<br/>
* Separar o setlist de acordo com o tempo de show<br/>
* Chat<br/>
* Afinador online<br/>
* Sistema de recomendação de músicas<br/>
* Divisão de grana<br/>
* Catálogo de instrumentos da banda<br/>
* Gerenciamento do evento<br/>

### 1.2 Busca da solução

Após a apresentação de todas as funcionalidades apontadas pela equipe, partimos para um momento de refinação onde foram abordadas e definidas as mais essenciais para este projeto.

* Cadastro de membros (usuário individual)<br/>
* Área mínima para cadastro sem estar afiliado a uma banda<br/>
* "Cadastro" de banda (organizações como no github)<br/>
* Separar o repertório (setlist) para cada evento<br/>
* Gerenciar membros da banda (quem toca o que, quem canta, quem toca gaita)<br/>
* Marcação de ensaios com dia/horário (calendário)<br/>
* Gerenciamento do evento<br/>
* Disponibilizar documentos/cifra/letra/áudio de músicas<br/>
* Quadro de anotações/lembretes<br/>
* Sistema de notificações (feed)<br/>

### 2.1.6. MoSCoW - Priorização

MoSCoW é uma técnica de priorização de requisitos muito conhecida na qual se elabora uma tabela capaz de mostrar quais requisitos são prioritários e o por quê. Nessa técnica cada item verificado é atribuído a uma das letras M, S, C ou W, de modo que, a letra M vem da palavra *Must*(Deve ter), S vem de *Should*(Deveria ter), C representa *Could*(Poderia ter) e W que vem de *Want*(Interessante ter). Os requisitos atribuídos a M são os mais prioritários da aplicação, seguidos pelos atribuídos a S, C e por último, de prioridade muito baixa, os requisitos de W. 

O grupo escolheu a técnica pelo fato de ser simples, de fácil compreensão e de boa usabilidade, sendo que foi considerado que as vantagens da técnica são interessantes para o objetivo de priorização perseguido.  

|Prioridade|Id|Descrição|Comentários|Valor do Negócio|
|----------|:-----:|:-----:|:-----:|:-----:|
|Alta|1|**Como** um usuário do Pan Pan! **gostaria** de cadastrar membros **para** manter registro dos integrantes.|Funcionalidade indispensável, pois os usuários precisam ser capazes de organizar seus registros.|Must Have|


## 2. Diagrama de Causa e Efeito

Com a finalidade de traçar os sub-problemas e que levam a raiz do problema, elaborou-se um Diagrama
de Causa e Efeito (Fishbone). Trata-se de uma ferramenta que permite a identificação e análise das potenciais causas de variação do
processo ou da ocorrência de um fenômeno, bem assim como da forma como essas
causas interagem entre si.

[[images/fishbone.jpg]]

## 3. Referencial Teórico

GUNDA, S. G. Requirements engineering: Elicitation techniques. Trollhättan, Suécia,
p. 38, 2008.
