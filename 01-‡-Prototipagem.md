

## Nome/Propósito
Pizzaria ON! - Vendas de pizzas online com sistema customizado.

## Business Case
A fim de atender melhor seus clientes, uma pizzaria decide abrir um sistema online de vendas de suas pizzas. Com o advento da pandemia de COVID-19, diversos estabelecimentos do meio comercial, principalmente àqueles de vendas alimentício, passaram a investir no comércio online e nos deliveries para trazer segurança para o cliente. Um aplicativo de vendas de pizza customizado e feito para exclusivamente para a pizzaria. A Pizza poderá ser customizada da forma que o cliente quiser e ainda sairá com o preço na hora que o usuário digitar/selecionar o que ele quer.

## Processo de Negócio Principal
O usuário entra no sistema e escolhe uma pizza, separada por sabores e tamanho, que será catalogada por um administrador da pizzaria. O cliente poderá customizar sua pizza. A partir do momento em que ele escolhe a Pizza, aparecerá uma tela com onde ele poderá fazer comentários e o preço também estará ao lado. O usuário deverá confirmar a compra da Pizza e o meio de pagamento, que terá um menu de opções. Após a confirmação do pagamento, o cliente será notificado e mostrará o tempo até a pizza ficar pronta.
## Entidades

* Cliente (Matheus)
* Produto (Dayvison)
* Pizza (Nicolas)
* Ingredientes (Bernardo)
## Casos de uso

* Manter Cliente (**CRUD**)
* Manter Produto (**CRUD**)
* Manter Pizza (**CRUD**)
* Manter Ingredientes (**CRUD**)
* Manter Carrinho (**CRUD**)
* Fazer Login (**CRUD**)

## Matrix CRUD
Casos de Uso | Cliente | Administrador
--------- | ------ | ------
Criar Conta  | R  | CRUD
Manter Produto  | R | CRUD
Manter Pizza   | RU| CRUD
Manter Ingredientes |RU| CRUD
Manter Carrinho |RU | CRUD
Fazer Login | RU | CRUD
Alterar Produto de Carrinho|RU| CRUD
Alterar Ingrediente |RU| CRUD
Confirmar Carrinho |RU| CRUD
Alterar Senha |RU| CRUD
Adicionar Ingrediente na Pizza |R| CRUD
Retirar Produto de Carrinho |RU| CRUD
Criar Login |CRU| CRUD


## Matriz Funcionalidade

Casos de Uso | Cliente | Administrador
--------- | ------ | ------
Criar Conta  | X | X
Manter Produto  | |X
Manter Pizza   | | X
Manter Ingredientes |  | X
Manter Carrinho |  | X
Fazer Login | X | X
Alterar Produto de Carrinho| X | X
Alterar Ingrediente | X | X
Confirmar Carrinho || X | X
Alterar Senha | X | X
Adicionar Ingrediente na Pizza| X | X
Retirar Produto de Carrinho | X | X
Criar Login | X | X

# Priorização dos Requisitos e definição de responsáveis por entidade/funcionalidade
Usando 1 como Prioridade máximo e 6 como Prioridade mínima, foi realizado a priorização de acordo com a necessidade do sistema.


Casos de Uso | Prioridade | Administrador 
--------- | ------ | ------
Manter Carrinho | 1 | Todos
Manter Cliente     | 2 | Matheus
Manter Pizza    | 3 | Nycolas
Manter Produto    | 4 | Dayvison
Manter Ingredientes | 5 | Bernardo
Fazer Login | 6 | Todos


Criar Conta  | 1  | Matheus
Criar Produto  | 2 | Dayvison
Criar Ingredientes |3| Bernardo
Criar Pizza   | 4 | Nycolas
Criar Carrinho | 5 | Todos
Fazer Login | 6 | Matheus
Alterar Produto de Carrinho | 7| Todos
Alterar Ingrediente |8| Bernardo
Confirmar Carrinho |9| Todos
Alterar Senha |10| Matheus
Adicionar Ingrediente na Pizza |11| Bernardo
Retirar Produto de Carrinho |12| Todos
Criar Login de Administrador | 13 | Todos
Confirmar Pizza | 14 | Nycolas
