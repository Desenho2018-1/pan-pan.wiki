# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Roger Lenke | 14/03 |
| Josué Nascimento | 14/03 |
| Pablo Diego | 15/03 |
| Josué Nascimento | 15/03 |
| Rodrigo Oliveira | 15/03 |
| Álax Alves | 19/03 |
| Álax Alves | 22/03 |
| Álax Alves | 26/03 |
| Roger Lenke | 26/03 |
| Josué Nascimento | 26/03 |
| Rodrigo Oliveira | 26/03 |
| Josué Nascimento | 27/03 |

## Mas o que é Elicitação?

### Contextualizando...

O dicionário nos diz que _Elicitar_ consiste em descobrir, tornar explícito, obter o máximo de informações para o conhecimento do objeto em questão. De modo que, cabe a elicitação, em conjunto a outras técnicas, a tarefa de identificar os fatos que compõem os requisitos do sistema, de forma a prover o mais correto e mais completo entendimento do que é demandado daquele _software_.

### Elicitação

'A Elicitação de Requisitos é uma fase muito importante em qualquer projeto de desenvolvimento de software, pois se elaborada de maneira incorreta, todo o projeto estará comprometido. É importante, pois é nesse momento que identificamos e definimos a estratégia de desenvolvimento do software.' - Thiago Pereira, iMasters.

### Elicitação no contexto do projeto

Tomando como base a importância da Elicitação de Requisitos descrita no tópico anterior, como grupo decidimos planejar uma semana de elicitação totalmente incremental e maleável, o que infere que poderão haver alterações e que o time estará disposto a abraçar essas alterações.

# Resultados

## 1. 5W1

Esta técnica é utilizada para auxiliar na identificação de requisitos, planejamento e identificação e ações, de forma a facilitar a tomada de decisões por parte da gerência. A técnica trata-se de responder às seguintes questões de maneira que sejam aplicadas ao contexto do projeto:

- <b><i>WHAT:</i></b> O que será feito?

- <b><i>WHEN:</i></b>  Quando cada uma das tarefas deverá ser executada ?

- <b><i>WHERE:</i></b> Onde a aplicação será utilizada?

- <b><i>WHY:</i></b> Por que será feito? (Qual a demanda?)

- <b><i>WHO:</i></b>  Quem utilizará essa aplicação?

- <b><i>HOW:</i></b> Como serão realizadas as etapas / tarefas?


O 5W1H realizado pode ser encontrado no seguinte [tópico](https://github.com/Desenho2018-1/pan-pan/wiki/5W1H)


## 2. Sessão de Brainstorm

_Brainstorming_ é uma dinâmica em grupo, usada em várias empresas, start-ups, projetos e etc como uma técnica para resolver problemas específicos, para desenvolver novas ideias ou projetos, para juntar informação e para estimular o pensamento criativo. É um processo bastante comum realizado em sessões, onde um grupo de pessoas se reúne e expressa seus pensamentos e ideias para que possam chegar a um consenso ou até mesmo novos conceitos, gerando ideias inovadoras.

Se utilizando desta técnica, além de utilizarmos para alinhamento da equipe em relação as funcionalidade que irão compor o sistema, foi realizado um _brainstorming_ em duas etapas.

Primeiramente  todos os membros presentes durante a sessão dão sugestões sobre possíveis funcionalidades para compor o sistema e em um segundo momento procuramos priorizar as funcionalidades com o que é considerado de maior relevância, selecionando as que farão parte do sistema e serão implementadas.

Os resultados do brainstorn realizados pelo grupo podem ser encontrados [aqui]()

### 2.1 Geração de Ideias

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

## 3. Diagrama de Causa e Efeito

Com a finalidade de traçar os sub-problemas e que levam a raiz do problema, elaborou-se um Diagrama
de Causa e Efeito (Fishbone). Trata-se de uma ferramenta que permite a identificação e análise das potenciais causas de variação do
processo ou da ocorrência de um fenômeno, bem assim como da forma como essas
causas interagem entre si.

[[images/fishbone.jpg]]


## 4. MoSCoW - Priorização


|Prioridade|Id|Descrição|Comentários|Valor do Negócio|
|----------|:-----:|:-----:|:-----:|:-----:|
|Alta|1|[Manter Usuário][manter-usuario]|Funcionalidade indispensável, pois os usuários precisam ser capazes de se registrar, alterar seus próprios dados e visualizar os dados de outros usuários, além de poder se autenticar para usufruir das outras funcionalidades do site.|Must Have|
|Alta|2|[Manter Banda][manter-banda]|Funcionalidade indispensável, pois os usuários precisam cadastrar suas próprias bandas para poder gerenciá-las.|Must Have|
|Alta|3|[Manter Documentos Relevantes Para Banda][manter-documentos]|Funcionalidade indispensável. O ato de compartilhar e gerenciar cifras, letras e músicas da banda é essencial para o sistema e para o controle da banda.|Must Have|
|Média|4|[Manter Ensaio][manter-ensaio]|Funcionalidade importante. O gerenciamento de ensaios e eventos da banda no geral agrega um valor considerável ao sistema, sendo de extrema importância para o gerenciamento da banda.|Should Have|
|Média|5|[Manter Setlist][manter-setlist]|Funcionalidade importante. O gerenciamento das setlists nos eventos que a banda irá participar agrega um valor considerável ao sistema, sendo extremamente importante para o gerenciamento da banda como um todo.|Should Have|
|Baixa|6|[Notificar usuários][notificar-usuarios]|Funcionalidade não tão relevante, que seria interessante para os usuários do sistema, porém não é vital para o funcionamento deste.|Want|


## 3. Referencial Teórico

GUNDA, S. G. Requirements engineering: Elicitation techniques. Trollhättan, Suécia,
p. 38, 2008.

[manter-usuario]: https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-17---manter-usu%C3%A1rios
[manter-banda]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-12---manter-banda
[manter-documentos]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-15---manter-documentos-relevantes-para-banda
[manter-ensaio]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-14---manter-ensaio
[manter-setlist]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-13---manter-setlist
[notificar-usuarios]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-17---manter-usu%C3%A1rios