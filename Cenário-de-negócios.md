***
### Cenário:
Nosso objetivo é tornar o consumo de eletrônicos mais prático, realizando-o de forma 100% online. 
Devido a pandemia, surgiu-se a necessidade de trabalhar de forma totalmente remota, ou seja, o consumo de eletrônicos aumentou muito nesses últimos dois anos, o que torna esse mercado muito lucrativo. Outro fator que a pandemia proporcionou, foi a compra pela internet. Muitos clientes optam por comprar online do que saírem de suas casas para adquirir algum produto. 
Portanto, o mercado de eletrônicos online é um dos ramos mais lucrativos que alguma empresa pode investir.  



### Quem e o quê pode ter interação com o negócio:
* Cliente
* Fornecedor
* Transportadora

### Atividades do negócio:
1. Cliente entra no site.
2. Cliente faz o cadastro no site.
3. Cliente escolhe os produtos.
4. Fornecedor verifica se há no estoque.
5. Cliente realiza o pagamento.
6. Fornecedor recebe o pedido.
7. Fornecedor separa os produtos.
8. Fornecedor leva os produtos para a transportadora.
9. Transportadora envia os produtos para o cliente.  

### Fluxograma do negócio:
![fluxograma](https://cdn.discordapp.com/attachments/696553897556181115/881672296404762675/unknown.png)

### Fluxograma de Casos de Uso
![fluxograma](https://cdn.discordapp.com/attachments/756247707118469300/889242773327314994/unknown.png)

***
## Dicionário de dados:
* Cliente: 
    * Escolhe o produto: Dentro do site, cliente escolhe o produto que deseja. 
    * Realiza o pagamento: Cliente compra o produto.
* Fornecedor:
    * Recebe o pedido: Após cliente realizar a compra, fornecedor recebe os dados.
    * Envia os produtos para a transportadora: O fornecedor separa os produtos e leva para a transportadora.
* Transportadora: 
    * Entrega os produtos: Ao receber os produtos, a transportadora os entrega no endereço do comprador.           
           
### Especificação de casos de uso:
## Realiza pedido:
* Feito por Pedro Lopes de Lucena
* Ator: Cliente
* Pré-condição: Cliente deve estar cadastrado no site.
* Pós-condição: Produto entregue na casa do cliente.
### Fluxo Principal

Ator                               | Sistema
-----------|--------
1-Cliente realiza cadastro no site | 2-Sistema aprova cadastro
3-Cliente busca o produto desejado | 4-Sistema verifica se tem no estoque
5-Cliente compra o produto| 6-Sistema aprova a compra

### Fluxo Alternativo
* Falha no cadastro

Ator | Sistema
-----|-------
1-Cliente tenta realizar cadastro no site | 2-Sistema não aprova o cadastro
 .               |  3-Email já registrado

* Falha na compra

Ator                               | Sistema
-----------|--------
1-Cliente realiza cadastro no site | 2-Sistema aprova cadastro
3-Cliente busca o produto desejado | 4-Sistema verifica se tem no estoque
5-Cliente compra o produto| 6-Sistema não aprova o pagamento

