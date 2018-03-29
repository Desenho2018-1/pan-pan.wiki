# Histórico de Revisão
| Autor | Data |   
| ----- | ----- |
| Roger Lenke | 28/03 |

# 1. Introdução

Este documento provê uma visão geral da arquitetura de software para o sistema **Pan-Pan**. O **Pan-Pan** é um projeto que visa permitir e auxiliar o gerenciamento de bandas que não possuem um produtor.

O objetivo deste documento é detalhar as decisões significativas relacionadas a arquitetura e ao desenho na construção do sistema. Sua produção será iterativa, como definido no [Processo do Projeto Pan Pan][processo], sendo que cada artefato de arquitetura será incrementado conforme novas funcionalidades forem desenvolvidas e desenhadas.

# 2. Objetivos Arquiteturais e Restrições

A arquitetura do projeto Pan-Pan foi pensada e criada com os seguintes objetivos em mente:

1. Facilitar a tomada de decisões na hora de realizar a implementação de funcionalidades.
2. Facilitar a manutenção do código.
3. Permitir que técnicas de programação e padrões de projeto estudados na disciplina de [Arquitetura e Desenho de Software][plano-de-ensino] fossem aplicados.

As restrições de implementação do sistema são:

1.
2.

Uma lista com todos os requisitos do projeto pode ser encontrada no [Documento de Requisitos do Projeto][doc-requisitos]. Os requisitos não funcionas e seu mapeamento apra funcionalidades podem ser encontrados no [NFR][nfr].

# 3. Representação Arquitetural  

## 3.1 Visão Geral

* Linguagem de programação utilizada.

O Spring MVC é um framework para a linguagem de programação [Java](java) que tem como objetivo simplificar o desenvolvimento web nesta linguagem, introduzindo componentes prontos e implementando o padrão _Model-View-Controller_.

* Explicação básica do MVC
* Arquitetura do Spring MVC.

## 3.2 Artefatos
A modelagem e o desenho da estrutura do projeto **Pan Pan** é feita com diferentes artefatos, com o objetivo de mostrar como a arquitetura se comporta de diferentes perspectivas. Os artefatos que serão utilizados para essa representação são:

* Diagrama de Caso de Uso: Justificativa, link.
* Diagrama de Classes: Justificativa, link.
* Diagrama de Sequência: Justificativa, link.
* Diagrama de Pacotes: Justificativa, link.

[processo]
[java]:https://www.oracle.com/java/index.html
[nfr]:https://github.com/Desenho2018-1/pan-pan/wiki/NFR
[doc-requisitos]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto
[caso-de-uso]:https://github.com/Desenho2018-1/pan-pan/wiki/Caso-de-Uso
[sequencia]:
[pacotes]:
