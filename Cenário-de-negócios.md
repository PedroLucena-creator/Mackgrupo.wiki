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
![fluxograma](https://media.discordapp.net/attachments/906931988890546217/912435136400883712/unknown.png)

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

## Fornece o produto:
* Feito por João Paulo Bulhões Pequeno
* Ator: Fornecedor
* Pré-condição: Ter o produto no estoque.
* Pós-condição: Levar o produto para transportadora.
### Fluxo Principal
Ator                               | Sistema
-----------|--------
1-Fornecedora faz o inventário do estoque | 2-Sistema baixa o inventário para o site
3-Fornecedora recebe o pedido do cliente | 4-Sistema confirma que tem o produto 
5-Fornecedora envia produto para transportadora | 6-Sistema notifica cliente que o produto foi enviado para transportadora

### Fluxo Alternativo
* Sem produto no estoque
 
Ator                               | Sistema
-----------|--------
1-Fornecedora faz o inventário do estoque | 2-Sistema baixa o inventário para o site
3-Fornecedora recebe o pedido do cliente | 4-Sistema informa ao cliente que não tem o produto

## Envia o produto:
* Feito por Cássio Luis Junqueira Mellem Filho
* Ator: Transportadora
* Pré-condição: Ter o produto.
* Pós-condição: Produto chega na casa do cliente.
### Fluxo Principal
Ator                               | Sistema
-----------|--------
1-Transportadora recebe o produto da fornecedora | 2-Sistema notifica o cliente que o produto chegou na transportadora
3-Transportadora sai para rota de entrega | 4-Sistema notifica o cliente que a transportadora saiu para rota de entrega 
5-Transportadora entrega o produto para o cliente | 6-Sistema notifica o cliente que o produto chegou

### Fluxo Alternativo
* Endereço não corresponde com o cadastro do cliente 

Ator                               | Sistema
-----------|--------
1-Transportadora recebe o produto da fornecedora | 2-Sistema notifica o cliente que o produto chegou na transportadora
3-Transportadora sai para rota de entrega | 4-Sistema notifica o cliente que a transportadora saiu para rota de entrega 
5-Transportadora não encontra o endereço do cliente | 6-Sistema notifica o cliente que o endereço não corresponde com o cadastro

### Diagrama de Classes de Domínio
![diagrama](https://cdn.discordapp.com/attachments/751084389315903538/894314773930475550/unknown.png)

### Dicionário de Dados
* Cliente:
   * Atributos: Email, endereço, nome, senha e identidade.
   * Associação: Faz um pedido, realiza o pagamento e recebe a entrega  da transportadora.
* Pedido:
   * Atributos: Preço, número e produto.
   * Associação: Envia ao fornecedor, gera um pagamento.
* Fornecedor:
   * Atributos: Nome, email, número do estoque.
   * Associação: Recebe o pedido e fornece para a transportadora.
* Transportadora:
   * Atributos: CNPJ
   * Associação: Recebe os produtos do fornecedor e os envia para o endereço do cliente.
* Pagamento:
   * Atributos: Valor e produtos.
   * Composição: Boleto, cartão e TED.

# Diagrama de Sequência
### Caso de uso: Realiza Pedido
* Feito por Pedro Lopes de Lucena

![diagramadesequencia](https://cdn.discordapp.com/attachments/906931988890546217/912439756556746792/unknown.png)

# Diagrama de Classes de Projeto
### Caso de uso: Realiza Pedido
* Feito por Pedro Lopes de Lucena


### Caso de uso: Fornece o produto
* Feito por João Paulo Bulhões Pequeno

### Caso de uso: Envia o produto
* Feito por Cássio Luis Junqueira Mellem Filho