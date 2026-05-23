# Otimizacao de Performance em API Node.js com Locust

Projeto academico para testar e otimizar a performance do endpoint `GET /pokemon` de uma API Node.js usando Locust.

## Estrutura

- `node-api-boilerplate`: API Node.js com endpoint de Pokemons.
- `locust-performance-test`: projeto Locust usado para teste de carga.
- `RELATORIO_PERFORMANCE.md`: resumo dos problemas encontrados, melhorias implementadas e resultados antes/depois.

## Resultado

Com 50 usuarios por 30 segundos e 500 Pokemons cadastrados:

- Antes: 160.83 req/s, media de 297.36 ms, p95 de 430 ms.
- Depois: 364.76 req/s, media de 133.27 ms, p95 de 190 ms.

