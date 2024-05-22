| ID <br> UC005 | Acessa jogo |
| :-: | :- |
| Sumário | Acessa o jogo | 
| Pré-Condições | O Cliente precisa ter acessado a biblioteca e precisa ter algum jogo comprado. |
| Pós-Condições | **1. Sucesso:** <br> A Esteem permite o acesso ao jogo e o executa. <br> **2. Sem Sucesso:** <br> A Esteem não permite o acesso ao jogo.|

***

## Fluxo Principal:
```
1. O Cliente pede acesso ao jogo
2. A Esteem verifica a chave do produto.
3. A chave do produto é válida
4. A Esteem executa o jogo.
5. O Cliente tem acesso ao jogo.
```
***

## Fluxo Alternativo:
```
Não há fluxo alternativo.
```

## Fluxo de Exceção:
```
3.1.1 A chave do produto é inválida.
3.1.3 A Esteem não permite acesso a o jogo.
3.1.2 A Esteem informa ao Cliente que a chave do produto é inválida.   
3.1.4 A Esteem retorna o erro de código do produto inválido.
```