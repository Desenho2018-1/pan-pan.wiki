# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 26/04 |
| Pablo Diego | 30/04 |
## Introdução

Dentro de um projeto, é necessária a criação de uma solução específica para o problema, mas também genérica o suficiente para abarcar problemas e requisitos futuros. Os padrões de projeto GoF (Gang of Four) nomeiam, explicam e avaliam aspectos de projetos importantes e recorrentes em sistemas orientados à objeto. 

Este documento trata os padrões do grupo GoF que são implementados no sistema Pan Pan! Cada um está listado e possui sua especificação a seguir.

## Composite

Este padrão é utilizado para estruturação de dados que possuam hierarquia parte-todo, assim permitindo que os clientes tratem da mesma forma objetos individuais e composições de objetos.

### Estrutura genérica do padrão

![](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/generic-composite.png)

### Implementação no Projeto Pan Pan!

No nosso contexto, temos a classe música e uma música pode ser um medley, isto é, várias músicas combinadas em uma só que é tocada encadeadas em um show, sem mudança da harmonia entre as "submúsicas" que compõe o medley.

![Estrutura do padrão no nosso projeto](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/CompositeDiagram.png)


## Observer
O Observer define uma dependência entre objetos de modo que quando um objeto muda o estado, todos seus dependentes são notificados e atualizados automaticamente. Permite que objetos interessados sejam avisados da mudança de estado ou outros eventos ocorrendo num outro objeto.
### Estrutura genérica do padrão
### Implementação no Projeto Pan Pan!
Para a implementação das notificações em relação a atividade de uma banda, foi utilizado o padrão Observer entre os membros(Observers) e banda (Observable) que estejam interessados em receber as notificações das atividades executadas dentro da banda.

## Prototype
É um padrão criacional que permite a criação de novos objetos a partir de um modelo original ou chamado protótipo que é clonado.

### Estrutura genérica do padrão

### Implementação no Projeto Pan Pan!
As notificações do sistema são criadas pela banda de acordo com a sua atividade, porém, para manter um estado de visualização individual de cada membro da banda durante a utilização da página, é necessario o armazenamento de notificações por usuário. Dessa forma, a notificação criada pela banda é clonada para todos os usuários interessados nas notificações e salvos no banco.

# Referências

Gamma, E. (2009). Padrões de Projetos: Soluções Reutilizáveis. Bookman editora.