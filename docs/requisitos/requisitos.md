# GameStore — Requisitos do Sistema

## 1. Requisitos Funcionais (RF)

| Código | Requisito |
|---|---|
| RF01 | O sistema deve permitir o cadastro de usuários. |
| RF02 | O sistema deve permitir o login e logout. |
| RF03 | O sistema deve permitir a recuperação de senha. |
| RF04 | O sistema deve exibir um catálogo de jogos. |
| RF05 | O sistema deve permitir pesquisar jogos pelo nome. |
| RF06 | O sistema deve permitir filtrar jogos por plataforma, categoria e preço. |
| RF07 | O sistema deve exibir detalhes de cada jogo. |
| RF08 | O sistema deve permitir adicionar jogos ao carrinho. |
| RF09 | O sistema deve permitir remover jogos do carrinho. |
| RF10 | O sistema deve permitir finalizar pedidos. |
| RF11 | O sistema deve registrar os pedidos dos usuários. |
| RF12 | O sistema deve permitir gerenciar chaves digitais. |
| RF13 | O sistema deve disponibilizar uma biblioteca de jogos comprados. |
| RF14 | O sistema deve permitir avaliações de jogos. |
| RF15 | O sistema deve permitir que administradores gerenciem o catálogo. |
| RF16 | O sistema deve permitir que administradores gerenciem usuários e pedidos. |

## 2. Requisitos Não Funcionais (RNF)

| Código | Requisito |
|---|---|
| RNF01 | A interface deve ser responsiva. |
| RNF02 | As senhas devem ser armazenadas de forma segura, utilizando hash. |
| RNF03 | O sistema deve validar os dados enviados pelos usuários. |
| RNF04 | O sistema deve apresentar mensagens claras de erro e sucesso. |
| RNF05 | O código deve ser organizado em módulos. |
| RNF06 | O sistema deve possuir testes automatizados. |
| RNF07 | O sistema deve utilizar SQLite como banco de dados inicial. |
| RNF08 | O sistema deve proteger rotas administrativas contra acesso não autorizado. |
| RNF09 | O sistema deve manter consistência nos registros de pedidos e compras. |
| RNF10 | O sistema deve ser compatível com navegadores modernos. |

## 3. Observações

Os requisitos representam o escopo planejado do produto. A implementação será organizada em incrementos e priorizada no Product Backlog.

Alguns requisitos poderão ser classificados como melhorias futuras, dependendo do planejamento e da viabilidade do MVP.
