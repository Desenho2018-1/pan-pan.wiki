# **Histórico de edição**
| Autor | Data |   
| ----- | ----- |
|Josué Nascimento|13/05|
|Álax Alves|13/05|

## Flux

Flux, em poucas palavras, é um padrão de arquitetura criado pelo _Facebook_ para lidar com um problema na construção de aplicações frontend baseadas em componentes, como o React. Daí React + Flux, temos o Redux. Flux esta mais para um novo conjunto de padrões do que um framework, e se utiliza da premissa de evitar escrever/reescrever muito código. 
Resumindo, o Flux é uma arquitetura utilizada para construir aplicações web ao lado do cliente, com foco na reutilização de código através do encapsulamento de componentes, complementando os componentes combináveis criados com ReactJs, utilizando um método de transporte de dados unidirecional.

![](http://i.stack.imgur.com/mpqFt.png)

Sempre será esse o fluxo da aplicação, caso um componente React (View-Controller) realizar alguma ação, uma nova _action_ será executada enviando informações ao _dispatcher_ que irá atualizar as _stores_ registradas que atualizará todas as _views_ que precisarem ser afetadas.

### Implementação no Projeto Pan Pan!

No Pan-Pan temos o seguinte exemplo, a _action_ 'userSignupRequest' cria um _dispatch_ que adiciona o método 'addFlashLoading' que irá exibir uma tela de carregamento enquanto o _request_ não é feito.

``` javascript
import axios from 'axios';
imporport { addFlashLoading } from '../Utils/FlashLoading.js';


export function userSignupRequest(userData) {
    return dispatch => {
        dispatch(addFlashLoading())
        return axios.post('http://localhost:8080/api/users/', userData);
    }
}
```
t { addFlashLoading } from '../Utils/FlashLoading.js';


export function userSignupRequest(userData) {
    return dispatch => {
        dispatch(addFlashLoading())
        return axios.post('http://localhost:8080/api/users/', userData);
    }
}
```
