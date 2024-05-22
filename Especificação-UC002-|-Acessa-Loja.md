| ID <br> UC002 | Acessa loja |
| :-: | :- |
| Sumário | Acessa a Loja | 
| Pré-Condições | O Cliente precisa estar logado. |
| Pós-Condições | **1. Sucesso:** <br> A Esteem permite o acesso a Loja. <br> **2. Sem Sucesso:** <br> A Esteem não permite o acesso a Loja.|

***

## Fluxo Principal:
```
1. O Cliente pede acesso a Loja
2. A Esteem verifica se a Loja está disponível.
3. A Loja está disponível.
4. O cliente é redirecionado para a Loja.
```
***

## Fluxo Alternativo:
```
Não há fluxo alternativo.
```

## Fluxo de Exceção:
```
3.1.1 A Loja não está disponível. 
3.1.2 A Esteem não permite acesso a Loja.
3.1.3 A Esteem informa ao Cliente que a Loja está indisponível.  
3.1.4 A Esteem retorna o erro de Loja indisponível.
```