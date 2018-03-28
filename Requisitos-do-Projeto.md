# ﻿**Histórico de edição**

| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 19/03 |
| Matheus Joranhezon | 26/03 |
| Roger Lenke | 26/03 |
| Álax Alves | 26/03 |
| Roger Lenke | 28/03 |

# Épico 01 - Gerenciamento da banda

![](https://raw.githubusercontent.com/wiki/Desenho2018-1/pan-pan/images/e01.png)

## Feature 1.1 - Gerenciamento de contatos
Critérios de aceitação:
- Criação de contatos por gerente de contas;
- Atualização de contatos por gerente de contas;
- Exclusão de contatos por gerente de contas;
- Visualização de lista de contatos de gerente de contas;
- Atribuição de contatos a gerente de contas.

## Feature 1.2 - Manter Banda
Critérios de aceitação:
- Criação de banda;
- Atualização de banda;
- Exclusão de banda;
- Visualização da lista de bandas;
- Vinculação de usuários do sistema a bandas;

## Feature 1.3 - Manter Setlist
Critérios de aceitação:
- Criação de setlist;
- Atualização de setlist;
- Exclusão de setlist;
- Visualização da lista de setlist;
- Vinculação de setlist a uma banda.

## Feature 1.4 - Manter Ensaio
Critério de aceitação:
- Criação de ensaio;
- Atualização de ensaio;
- Exclusão de ensaio;
- Visualização da lista de ensaios;
- Vinculação de ensaio a uma banda.

## Feature 1.5 - Manter Documentos Relevantes Para Banda
Critério de aceitação:
- Criação de documento relevante para banda;
- Atualização de documento relevante para banda;
- Exclusão de documento relevante para banda;
- Visualização de lista de documentos relevantes para banda.

## Feature 1.6 - Notificar usuários
Critério de aceitação:
- Criação de notificação para o usuário;
- Alerta de notificação para o usuário;
- Exclusão de notificação pelo usuário.

## Feature 1.7 - Manter usuários
Critério de aceitação
- Criação de uma conta de usuário;
- Alteração de uma conta de usuário;
- Desativação de uma conta de usuário;
- Visualizar uma conta de usuário


## 2. MoSCoW

Para priorização das <i>Features</i> dentro do projeto utilizamos o Moscow. O funcionamento desta técnica pode ser encontrado no [Documento de Engenharia de Requisitos][doc-requisitos]

|Prioridade|Id|Descrição|Comentários|Valor do Negócio|
|----------|:-----:|:-----:|:-----:|:-----:|
|Alta|1|[Manter Usuário][manter-usuario]|Funcionalidade indispensável, pois os usuários precisam ser capazes de se registrar, alterar seus próprios dados e visualizar os dados de outros usuários, além de poder se autenticar para usufruir das outras funcionalidades do site.|Must Have|
|Alta|2|[Manter Banda][manter-banda]|Funcionalidade indispensável, pois os usuários precisam cadastrar suas próprias bandas para poder gerenciá-las.|Must Have|
|Alta|3|[Manter Documentos Relevantes Para Banda][manter-documentos]|Funcionalidade indispensável. O ato de compartilhar e gerenciar cifras, letras e músicas da banda é essencial para o sistema e para o controle da banda.|Must Have|
|Média|4|[Manter Ensaio][manter-ensaio]|Funcionalidade importante. O gerenciamento de ensaios e eventos da banda no geral agrega um valor considerável ao sistema, sendo de extrema importância para o gerenciamento da banda.|Should Have|
|Média|5|[Manter Setlist][manter-setlist]|Funcionalidade importante. O gerenciamento das setlists nos eventos que a banda irá participar agrega um valor considerável ao sistema, sendo extremamente importante para o gerenciamento da banda como um todo.|Should Have|
|Baixa|6|[Notificar usuários][notificar-usuarios]|Funcionalidade não tão relevante, que seria interessante para os usuários do sistema, porém não é vital para o funcionamento deste.|Want|

[doc-requisitos]:https://github.com/Desenho2018-1/pan-pan/wiki/Engenharia-de-Requisitos#14-moscow
[manter-usuario]: https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-17---manter-usu%C3%A1rios
[manter-banda]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-12---manter-banda
[manter-documentos]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-15---manter-documentos-relevantes-para-banda
[manter-ensaio]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-14---manter-ensaio
[manter-setlist]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-13---manter-setlist
[notificar-usuarios]:https://github.com/Desenho2018-1/pan-pan/wiki/Requisitos-do-Projeto#feature-17---manter-usu%C3%A1rios