# ﻿**Histórico de edição**

| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 24/03 |
| Álax Alves | 26/03 |
|Josué Nascimento|27/03|

# O que é NFR Framework?

O **NRF** é um framework para modelagem de **requisitos não-funcionais**, sendo que esses são explicitamente representados como metas a serem obtidas. As metas são normalmente representadas por gráficos _SIG_ (_Softgoal Interdependency Graph_).

Através do modelo é possível identificar relacionamentos e conflitos entre os requisitos que, inicialmente, não eram observados. O modelo permite decompor os requisitos não-funcionais ao nível operacional, para garantir que as necessidades descritas pelos _stakeholders_ estão sendo realmente atendidas, e também como o cumprimento de determinado requisito impacta no outro.

# 2. NFR Framework
## Estratégia Adotada
O time concluiu que por ser um modelo mais complexo, as versões do mesmo seriam feitas em conjunto, de modo que integrasse os conhecimentos de todos os membros do time. Daí as versões seriam melhor compreendidas pelo grupo como um todo. Entretanto, foi acordado que os membros do time teriam liberdade para criar suas próprias representações do modelo.

Abaixo as versões desenvolvidas:

## Versão atual

![NFR Graph](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/nfr_framework.jpeg)

[Clique para ampliar a imagem](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/nfr_framework.jpeg)


#  Legenda:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[images/nuvenzinha.png]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Requisitos não funcionais.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[images/nuvenzinha_negrito.png]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Funcionalidade para se atingir o requisito não funcional.<br/>
[[images/setamais.png]] &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Composição que ajuda a satisfazer o nó a qual a seta aponta.<br/>
[[images/setamaismais.png]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Composição primordial para a realização do nó a qual a seta aponta.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;[[images/and.png]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Composição de <i>and</i> só satisfaz o nó superior caso seja concretizado.<br/>

## Referências

Couto, Anselmo & Martins, Luiz Eduardo. (2009). [Um Processo de Validação de Requisitos Não-Funcionais Baseado no NFR-Framework](https://www.researchgate.net/publication/221235239_Um_Processo_de_Validacao_de_Requisitos_Nao-Funcionais_Baseado_no_NFR-Framework).
