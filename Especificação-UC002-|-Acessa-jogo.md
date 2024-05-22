| ID <br> UC003 | Acessa jogo |
| :-: | :- |
| Atores | Cliente |
| Sumário | Acessa o jogo | 
| Pré-Condições | A Esteem analisa se a chave do produto, que neste caso é um jogo, é valida |
| Pós-Condições | A Esteem permite o acesso ao jogo e o executa |
| Fluxo Principal | 1. O cliente pede acesso ao jogo <br> 2. A Esteem verifica a chave do produto. <br> 3. A chave do produto é válida <br> 4. A Esteem executa o jogo. <br> 5. O cliente tem acesso ao jogo |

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
3.1.2 A Esteem informa ao Cliente que a chave do produto é inválida.   
3.1.3 A Esteem não permite acesso a o jogo.
3.1.4 Retorna ao passo 1 do Fluxo Principal.
```