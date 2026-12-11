# GameStore — Regras de Negócio

## 1. Usuários

- RN01 — O usuário deve possuir uma conta para realizar compras.
- RN02 — Cada conta deve possuir um endereço de e-mail único.
- RN03 — Senhas devem ser armazenadas utilizando hash seguro.
- RN04 — Usuários comuns não podem acessar funcionalidades administrativas.

## 2. Catálogo de jogos

- RN05 — Todo jogo cadastrado deve possuir nome, descrição, preço e plataforma.
- RN06 — Cada jogo deve estar associado a pelo menos uma categoria.
- RN07 — Jogos indisponíveis não devem permitir compras.
- RN08 — Os preços devem ser apresentados em reais (BRL).

## 3. Carrinho de compras

- RN09 — Um usuário pode adicionar diferentes jogos ao carrinho.
- RN10 — O sistema não deve permitir adicionar jogos indisponíveis.
- RN11 — O valor total deve ser calculado automaticamente.
- RN12 — Remover um jogo do carrinho deve atualizar o valor total.

## 4. Pedidos e pagamentos

- RN13 — Um pedido deve estar associado a um usuário.
- RN14 — Um pedido deve registrar os jogos comprados e seus respectivos valores.
- RN15 — Um pedido somente será considerado pago após a confirmação do pagamento.
- RN16 — O sistema deve manter o histórico de pedidos do usuário.

## 5. Chaves digitais

- RN17 — Cada chave digital deve ser vinculada a um jogo.
- RN18 — Uma chave não pode ser entregue a mais de um usuário.
- RN19 — Somente pedidos com pagamento confirmado podem liberar chaves digitais.
- RN20 — Chaves utilizadas não podem voltar ao estoque disponível.

## 6. Biblioteca do usuário

- RN21 — Jogos adquiridos devem ser registrados na biblioteca do usuário após a confirmação da compra.
- RN22 — O usuário deve visualizar somente os jogos associados à sua conta.

## 7. Avaliações

- RN23 — Somente usuários que adquiriram determinado jogo podem avaliá-lo.
- RN24 — Cada usuário pode cadastrar apenas uma avaliação por jogo.
- RN25 — A avaliação deve possuir uma nota dentro do intervalo definido pelo sistema.

## 8. Administração

- RN26 — Somente administradores podem cadastrar, editar e remover jogos.
- RN27 — Somente administradores podem gerenciar chaves digitais.
- RN28 — Administradores podem consultar pedidos e gerenciar informações do catálogo.

## 9. Considerações

As regras de negócio serão utilizadas como referência durante a implementação e a criação dos testes.

Caso alguma regra precise ser modificada, a documentação deverá ser atualizada.
