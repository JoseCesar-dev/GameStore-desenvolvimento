# Guia de Contribuição — GameStore

## 1. Objetivo

Este documento define os padrões de desenvolvimento e colaboração utilizados no projeto GameStore.

## 2. Organização das branches

O projeto utilizará as seguintes branches principais:

- `main`: versão estável do projeto.
- `develop`: integração das funcionalidades em desenvolvimento.

Para desenvolver uma funcionalidade, deverá ser criada uma branch específica a partir de `develop`.

Padrão de nomenclatura:

- `feature/nome-da-funcionalidade`
- `bugfix/nome-do-problema`
- `docs/nome-da-documentacao`
- `test/nome-do-teste`

## 3. Padrão de commits

Os commits deverão seguir o padrão Conventional Commits.

Tipos principais:

- `feat`: nova funcionalidade.
- `fix`: correção de erro.
- `docs`: documentação.
- `test`: testes.
- `refactor`: reorganização do código.
- `chore`: manutenção e configuração.

Exemplos:

- `feat: implementa cadastro de usuários`
- `fix: corrige validação de login`
- `docs: atualiza documentação do projeto`
- `test: adiciona testes de autenticação`

## 4. Pull Requests

Toda funcionalidade desenvolvida em uma branch deverá ser enviada por Pull Request para `develop`.

Antes de abrir um Pull Request:

- Verificar se o código funciona.
- Executar os testes relacionados.
- Conferir se não existem conflitos.
- Relacionar a Issue correspondente.

## 5. Organização das tarefas

As tarefas serão gerenciadas pelo GitHub Projects e deverão estar associadas a um épico e a uma Sprint quando forem planejadas.

As áreas de desenvolvimento serão:

- Front-end
- Back-end
- Testing
- Documentation

## 6. Qualidade

O código deverá seguir uma organização modular, possuir nomes claros e ser acompanhado de testes quando necessário.

## 7. Fluxo de desenvolvimento

1. Selecionar uma tarefa do GitHub Projects.
2. Criar uma branch a partir de `develop`.
3. Implementar a tarefa.
4. Executar os testes.
5. Realizar os commits.
6. Abrir um Pull Request para `develop`.
7. Revisar e integrar as alterações.
