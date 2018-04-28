# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
| Fabíola Fleury | 26/04 |
| Fabíola Fleury | 28/04 |

## Introdução

Os padrões representados do grupo representado pela sigla GRASP (General Responsability Assignement Software Patterns) são utilizados para auxiliar na decisão de qual responsabilidade deve ser atribuída para qual classe ou objeto. Além de identificarem objetos e responsabilidades no domínio do problema, também identificam como os objetos interagem entre si. Dado que o projeto desenvolvido neste repositório está dentro do contexto da disciplina Desenho e Arquitetura de Software, vê-se como necessário explicitar quais padrões encontram-se implementados e como.

### Criador

A noção de que quem contém cria o que está contido é mantida na aplicação. Os repositories são responsáveis por instanciar objetos por meio da conversão dos objetos json enviados do frontend para o backend do projeto, adiando também a criação o máximo o possível. Logo, usuários, banda, música, são criados apenas nos seus respectivos repositories.

### Especialista na Informação 

A responsabilidade do conhecimento de informações são contidas em especialistas. Um exemplo é, a setlist de uma banda é armazenada pela banda, mesmo que os músicos que fazem parte dela também tenham acesso, ela fica responsável por manipula-lá.

### Baixo Acoplamento

Priorizou-se baixo acoplamento, cada classe é responsável por uma tarefa específica, não sobrecarregando com várias funcionalidades, o que facilita o entendimento do código e seu reuso. Cada classe de domínio está bem delimitada, e seguir o padrão arquitetural do Spring REST facilita o baixo acoplamento.

### Alta coesão

Em definições de seguimento de padrões de projeto GoF e hierarquias dentro das classes de domínio houve-se o cuidado para que a complexidade fosse controlada em código.

### Controladora

O código está separado em backend e frontend, além disso segue o REST, os eventos que ocorrem no sistema são controlados via camadas específicas.
