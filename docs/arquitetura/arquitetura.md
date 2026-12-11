# GameStore — Arquitetura do Sistema

## 1. Visão geral

O GameStore utilizará uma arquitetura em camadas, organizada para separar as responsabilidades da aplicação e facilitar sua manutenção e evolução.

## 2. Tecnologias

- Python: linguagem principal.
- Flask: framework web.
- SQLite: banco de dados.
- SQLAlchemy: ORM para comunicação com o banco.
- HTML: estrutura das páginas.
- CSS: estilização.
- JavaScript: interatividade.
- Jinja2: renderização dinâmica dos templates.
- pytest: testes automatizados.

## 3. Organização da aplicação

### app/models

Responsável pelas entidades e modelos de dados, como:

- Usuário
- Jogo
- Categoria
- Carrinho
- Pedido
- Chave digital
- Avaliação

### app/routes

Responsável pelas rotas e comunicação entre o usuário e a aplicação.

### app/services

Responsável pelas regras de negócio e operações do sistema.

### app/templates

Responsável pelas páginas HTML renderizadas com Jinja2.

### app/static

Armazena arquivos CSS, JavaScript e imagens.

## 4. Banco de dados

O SQLite será utilizado inicialmente para armazenar:

- Usuários
- Jogos
- Categorias
- Pedidos
- Itens dos pedidos
- Chaves digitais
- Avaliações

O SQLAlchemy será utilizado para facilitar o acesso e a manipulação dos dados.

## 5. Fluxo básico

1. O usuário acessa uma página.
2. O Flask recebe a requisição.
3. A rota correspondente processa a solicitação.
4. A camada de serviços executa as operações necessárias.
5. Os modelos acessam ou modificam os dados.
6. A resposta é apresentada ao usuário utilizando Jinja2.

## 6. Testes

Os testes serão organizados em:

- Testes unitários.
- Testes de integração.

Será utilizado pytest para automatizar a verificação do comportamento do sistema.

## 7. Organização arquitetural

A arquitetura poderá evoluir durante o desenvolvimento incremental, desde que as responsabilidades e a organização do projeto sejam preservadas.
