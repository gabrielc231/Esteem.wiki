| ID <br> UC002 | Acessa Biblioteca|
| :-: | :- |
| Sumário | Acessa a Biblioteca | 
| Pré-Condições | O Cliente precisa estar logado. |
| Pós-Condições | **1. Sucesso:** <br> A Esteem permite o acesso a Biblioteca. <br> **2. Sem Sucesso:** <br> A Esteem não permite o acesso a Biblioteca.|

***

## Fluxo Principal:
```
1. O Cliente pede acesso a Biblioteca
2. A Esteem verifica se a Biblioteca está disponível.
3. A Biblioteca está disponível.
4. O cliente é redirecionado para a Biblioteca.
```
***

## Fluxo Alternativo:
```
Não há fluxo alternativo.
```

## Fluxo de Exceção:
```
3.1.1 A Biblioteca não está disponível. 
3.1.2 A Esteem não permite acesso a Biblioteca.
3.1.3 A Esteem informa ao Cliente que a Biblioteca está indisponível.  
3.1.4 A Esteem retorna o erro de Biblioteca indisponível.
```