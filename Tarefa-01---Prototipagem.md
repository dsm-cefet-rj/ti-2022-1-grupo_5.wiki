# 1 Informações sobre o projeto


## 1.1 Nome/Propósito

Esfiháiéié é uma plataforma de entregas delivery de esfihas. Sua proposta é que utilizando um aparelho móvel, o consumidor consiga encomendar suas esfihas com seu determinado sabor, do conforto de casa recebendo-as por entregadores na sua residência.


## 1.2 Business Case

No mundo atual, a praticidade e conforto são requisitos bastante relevantes para os consumidores, o intuito desse software é facilitar o processo de pedido e entrega dos clientes podendo fazer esses pedidos de esfihas sem precisar sair do seu lugar através de um computador ou aparelho móvel, evitando ter que se encaminhar até o estabelecimento. Além disso, o cliente recebe os seus produtos em casa com um frete adaptado e compreensível ao consumidor.



## 1.3 Processo de Negócio Principal

Inicialmente o cliente tem duas opções para acessar a variedade das esfihas (salgadas ou doces), pela tela principal e pelo menu entrando na opção “Ver mais”. Ao escolher as esfihas desejadas, esses produtos irão para o carrinho de compra onde o cliente poderá aumentar ou diminuir a quantidade de esfihas que irá comprar. Caso o cliente esteja logado no sistema, o CEP que foi colocado no cadastro será preenchido automaticamente no campo denominado frete para ser calculado. Em seguida, o sistema mostrará ao cliente o resumo dos pedidos, com o preço a ser pago junto com o frete de uma determinada região. Ciente dessas informações, o cliente escolhe a forma de pagamento e consegue finalizar o pedido. Contudo, ao finalizar o pedido caso o cliente não esteja logado/cadastrado, o sistema pede para que o usuário realize o login para concretizar o pedido.



## 1.4 Entidades de Domínio

* Administrador
* Cliente
* Produto
* Pedido


## 1.5 Casos de uso

* Manutenção de compras (4 casos de uso - CRUD - Create, Read, Delete e Update)
* Manutenção de produtos (4 casos de uso CRUD)
* Manutenção de clientes (4 casos de uso - CRUD)
* Histórico de pedidos (1 caso de uso - R)
* Manutenção de administradores (4 casos de uso - CRUD)
* Relatório de pedidos e renda gerada (1 caso de uso - R)


# 2 Prototipagem do fluxo principal
## 2.1 Layout Figma


![Screenshot_414](https://user-images.githubusercontent.com/92063559/166612786-4825118a-a2b8-4f46-a97c-42fd2829315e.jpg)


## 2.2 Layout HTML