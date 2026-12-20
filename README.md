# Banco de Dados NoSQL

Repositório de estudos e projeto final da disciplina de Banco de Dados NoSQL.

## Projeto em destaque: Steam Games

O projeto final está em [`projeto_final/`](projeto_final/readme.md).

**Problema:** coletar dados públicos de jogos, persistir de forma documental e responder rankings rapidamente.

**Arquitetura:**
- ETL em Python extrai dados da API pública SteamSpy, transforma os campos e carrega no MongoDB.
- MongoDB guarda um documento por jogo na coleção `jogos`.
- Redis usa sorted sets para rankings (mais positivos, mais caros, mais jogadores online, entre outros).
- Menu interativo no terminal para CRUD e consulta de rankings.

**Stack:** Python, PyMongo, Redis-py, Requests, MongoDB, Redis.

**Como rodar:** veja o passo a passo em [`projeto_final/readme.md`](projeto_final/readme.md). Em resumo: suba MongoDB e Redis, instale `requests pymongo redis urllib3`, execute `python projeto_final/etl_jogos.py` e depois `python projeto_final/aplicacao_menu_games.py`.

**Aprendizados:** modelagem documental sem joins, ETL simples de API, uso de estrutura em memória para ranking/cache e testes de integração básicos em `projeto_final/tests/`.

## Outros conteúdos
Exercícios de aula, playgrounds MongoDB e notebooks ficam na raiz como registro da disciplina.

## Segurança
Credenciais não devem ser versionadas. Use variáveis de ambiente a partir de `.env.example`.
