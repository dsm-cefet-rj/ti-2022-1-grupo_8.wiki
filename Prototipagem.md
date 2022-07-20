

## Nome/Propósito
Pizzaria ON! - Vendas de pizzas online com sistema customizado.

## Business Case
A fim de atender melhor seus clientes, uma pizzaria decide abrir um sistema online de vendas de suas pizzas. Com o advento da pandemia de COVID-19, diversos estabelecimentos do meio comercial, principalmente àqueles de vendas alimentício, passaram a investir no comércio online e nos deliveries para trazer segurança para o cliente. Um aplicativo de vendas de pizza customizado e feito para exclusivamente para a pizzaria. A Pizza poderá ser customizada da forma que o cliente quiser e ainda sairá com o preço na hora que o usuário digitar/selecionar o que ele quer.

## Processo de Negócio Principal
O usuário entra no sistema e escolhe uma pizza, separada por sabores e tamanho, que será catalogada por um administrador da pizzaria. O cliente poderá customizar sua pizza. A partir do momento em que ele escolhe a Pizza, aparecerá uma tela com onde ele poderá fazer comentários e o preço também estará ao lado. O usuário deverá confirmar a compra da Pizza e o meio de pagamento, que terá um menu de opções. Após a confirmação do pagamento, o cliente será notificado e mostrará o tempo até a pizza ficar pronta. O Administrador confirmará se a Pizza está pronta ou não. 
## Entidades

* Cliente (Matheus)
* Produto (Dayvison)
* Pizza (Nicolas)
* Ingredientes (Bernardo)
* Carrinho (Todos)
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
Criar Login  | CR  | CRUD
Manter Produto  | R | CRUD
Manter Pizza   | R| CRUD
Manter Ingredientes |RU| CRUD
Manter Carrinho |RU | CRUD
Fazer Login | RU | CRUD
Alterar Produto de Carrinho|RU| CRUD
Alterar Ingrediente |RU| CRUD
Confirmar Carrinho |RU| CRUD
Alterar Senha |RU| CRUD
Adicionar Ingrediente na Pizza |R| CRUD
Retirar Produto de Carrinho |UD| CRUD
Criar Login de Administrador | R  | CRUD
Confirmar Pizza | R | CRUD

## Matriz Funcionalidade

Casos de Uso | Cliente | Administrador
--------- | ------ | ------
Criar Conta  | X | x
Manter Produto  |  |X
Manter Pizza   | | X
Manter Ingredientes |  | X
Manter Carrinho |  | X
Fazer Login | X | X
Alterar Produto de Carrinho| X |  
Alterar Ingrediente na Pizza | X |  
Confirmar Carrinho | X | 
Alterar Senha | X | 
Adicionar Ingrediente na Pizza| X | 
Retirar Produto de Carrinho | X | 
Criar Login de Administrador |  | X
Confirmar Pizza |  | X

# Priorização dos Requisitos e definição de responsáveis por entidade/funcionalidade
Usando 1 como Prioridade máxima e 14 como Prioridade mínima, foi realizado a priorização de acordo com a necessidade do sistema e de funcionamento base.



Casos de Uso | Prioridade | Administrador 
--------- | ------ | ------
Criar Login  | 1  | Matheus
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
