| ID <br> UC004 | Compra jogo |
| :-: | :- |
| Sumário | O cliente tenta comprar um jogo na Loja. | 
| Pré-Condições | O Cliente precisa estar na Loja e ter produtos no carrinho. |
| Pós-Condições | **1. Sucesso:** <br> A Esteem adiciona os jogos comprados na Biblioteca. <br> **2. Sem Sucesso:** <br> A Esteem não adiciona o jogo na biblioteca.|

***

## Fluxo Principal:
```
1. O Cliente, com itens no carrinho, pede para finalizar a compra.
2. A Esteem mostra as formas de pagamento possíveis para realizar a compra.
3. O Cliente escolhe sua carteira como meio de pagamento.
4. A Esteem desconta os fundos da carteira do Cliente.
5. A Esteem confirma a compra do jogo.
6. A Esteem coloca o jogo comprado na biblioteca do Cliente.
```
***

## Fluxo Alternativo:

### O cliente escolhe um meio de pagamento diferente da carteira:
```
3.1 A Esteem redireciona o Cliente para o provedor de serviço de pagamento que irá realizar o processamento do mesmo.
3.2 O provedor de serviço de pagamento retorna se o pagamento foi efetivado para a Esteem.
3.3 Retorna para o 5.
```
### O pagamento do Cliente não é efetuado com sucesso:
```
5.1 A Esteem cancela a compra do jogo
5.2 A Esteem informa ao Cliente que a compra foi malsucedida, pelo pagamento não ter sido efetuado.
```
## Fluxo de Exceção:
### O sistema de pagamento não está funcionando. 
```
3.1.1 A Esteem não permite cancela a compra.
3.1.2 A Esteem informa ao Cliente que o sistema de pagamento não está funcionando.  
3.1.3 A Esteem retorna o erro de sistema de pagamento indisponível.
```