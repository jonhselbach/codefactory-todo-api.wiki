# Arquitetura da API

A CodeFactory To-Do API é uma API REST desenvolvida em Python (Flask), com persistência em SQLite, containerizada via Docker.

## Endpoints
- CRUD de tarefas (criar, listar, atualizar, remover)
- `/health` para verificação de status

## Fluxo de branches
- `main`: versão estável e publicada
- `desenvolvimento`: integração das features antes de ir pra main
- `feature/testes`: implementação dos testes automatizados
- `feature/docker`: containerização da aplicação
- `feature/ci-pipeline`: pipeline de integração contínua

Cada feature é desenvolvida isoladamente e integrada via merge para `desenvolvimento`, e depois promovida para `main`.
