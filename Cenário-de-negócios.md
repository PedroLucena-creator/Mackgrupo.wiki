## Cenário:
Nosso objetivo é tornar o consumo de eletrônicos mais prático, realizando-o de forma 100% online. Devido a pandemia, surgiu-se a necessidade de trabalhar de forma totalmente remota, ou seja, o consumo de eletrônicos aumentou muito nesses últimos dois anos, o que torna esse mercado muito lucrativo. Outro fator que a pandemia proporcionou, foi a compra pela internet. Muitos clientes optam por comprar online do que saírem de suas casas para adquirir algum produto. Portanto, o mercado de eletrônicos online é um dos ramos mais lucrativos que alguma empresa pode investir.

## Quem e o quê pode ter interação com o negócio:
* Cliente
* Fornecedor
* Transportadora

## Atividades do Negócio:
1. Cliente entra no site.
2. Cliente faz o cadastro no site.
3. Cliente escolhe os produtos.
4. Fornecedor verifica se há no estoque.
5. Cliente realiza o pagamento.
6. Fornecedor recebe o pedido.
7. Fornecedor separa os produtos.
8. Fornecedor leva os produtos para a transportadora.
9. Transportadora envia os produtos para o cliente.

## Fluxograma do Negócio:
![fluxograma](https://cdn.discordapp.com/attachments/750814033527046204/912446922999074816/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3639363535333839373535363138313131352f3838313637323239363430343736323637352f756e6b6e6f776e2e706e67.png)

## Fluxograma de Casos de Uso:
![fluxograma](https://cdn.discordapp.com/attachments/906931988890546217/912435136400883712/unknown.png)

## Dicionário de Dados: 
* Cliente:
    * Escolhe o produto: Dentro do site, cliente escolhe o produto que deseja.
    * Realiza o pagamento: Cliente compra o produto.
* Fornecedor:
    * Recebe o pedido: Após cliente realizar a compra, fornecedor recebe os dados.
    * Envia os produtos para a transportadora: O fornecedor separa os produtos e leva para a transportadora.
* Transportadora:
    * Entrega os produtos: Ao receber os produtos, a transportadora os entrega no endereço do comprador.

## Especificação de casos de uso:
### Realiza Pedido:
* Feito por: Pedro Lopes de Lucena
* Ator: Cliente
* Pré-condição: Cliente deve estar cadastrado no site
* Pós-condição: Produto entregue na casa do cliente
### Fluxo Principal:
![f_principal](https://cdn.discordapp.com/attachments/750814033527046204/912449013192720384/unknown.png)

### Fluxo Alternativo:
* Falha no cadastro:

![f_alternativo](https://media.discordapp.net/attachments/750814033527046204/912450410944532500/unknown.png)

* Falha na compra: 

![f__alternativo](https://cdn.discordapp.com/attachments/750814033527046204/912450768890634321/unknown.png)

### Fornece o Produto:
* Feito por: João Paulo Bulhões Pequeno
* Ator: Fornecedor
* Pré-condição: Ter o produto no estoque.
* Pós-condição: Levar o produto para transportadora.
### Fluxo Principal:
![f_principal](https://cdn.discordapp.com/attachments/750814033527046204/912451576340307988/unknown.png)

### Fluxo Alternativo:
* Sem produto no estoque:

![f_alternativo](https://cdn.discordapp.com/attachments/750814033527046204/912451685513834526/unknown.png)

### Envia o Produto:
* Feito por: Cássio Luis Junqueira Mellem Filho
* Ator: Transportadora
* Pré-condição: Ter o produto.
* Pós-condição: Produto chega na casa do cliente.
### Fluxo Principal:
![f_principal](https://cdn.discordapp.com/attachments/750814033527046204/912452059029209128/unknown.png)

### Fluxo Alternativo:
* Endereço não corresponde com o cadastro do cliente:

![f_alternativo](https://cdn.discordapp.com/attachments/750814033527046204/912452328655835136/unknown.png)

## Diagrama de classe de Domínio:
![diagrama](https://media.discordapp.net/attachments/750814033527046204/912452376575746168/68747470733a2f2f63646e2e646973636f72646170702e636f6d2f6174746163686d656e74732f3735313038343338393331353930333533382f3839343331343737333933303437353535302f756e6b6e6f776e2e706e67.png?width=732&height=433)

## Dicionário de Dados:
* Cliente:
    * Atributos: Email, endereço, nome, senha e identidade.
    * Associação: Faz um pedido, realiza o pagamento e recebe a entrega da transportadora.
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

## Diagrama de Sequência:
### Caso de uso: Realiza Pedido
* Feito por Pedro Lopes de Lucena

![diagrama](https://cdn.discordapp.com/attachments/906931988890546217/912439756556746792/unknown.png)

## Caso de uso: Fornece o produto
* Feito por Feito por João Paulo Bulhões Pequeno

![diagrama](https://cdn.discordapp.com/attachments/906931988890546217/912444808830791720/unknown.png)

## Caso de uso: Envia o produto:
* Feito por Cássio Luis Junqueira Mellem Filho

![diagrama](https://cdn.discordapp.com/attachments/534542243701456896/915778431466229760/diagrama_sequencia.png)

## Diagrama de Classes de Projeto:
### Caso de uso: Realiza Pedido
* Feito por Pedro Lopes de Lucena

![diagrama](https://cdn.discordapp.com/attachments/906931988890546217/912460820242382858/unknown.png)

### Caso de uso: Fornece o Produto
* Feito por João Paulo Bulhões Pequeno

![diagrama](https://cdn.discordapp.com/attachments/906931988890546217/912460691510812743/unknown.png)

### Caso de uso: Envia o Produto
* Feito por Cássio Luis Junqueira Mellem Filho

![diagrama](https://cdn.discordapp.com/attachments/534542243701456896/915778431667540028/diagrama_sequencia_completo.png)
![diagrama](https://cdn.discordapp.com/attachments/534542243701456896/915785194492026900/dasojdas.png)