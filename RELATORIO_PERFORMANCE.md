# Relatorio de Performance - GET /pokemon

## Cenario de teste

- API: `node-api-boilerplate`
- Teste: `locust-performance-test`
- Endpoint testado: `GET /pokemon`
- Massa usada: 500 Pokemons cadastrados
- Carga Locust: 50 usuarios, spawn rate 10 usuarios/s, duracao 30s

## Problemas identificados

1. O endpoint `GET /pokemon` usava `findAndCount()` em toda requisicao.
   - Isso executa consulta de listagem e consulta de contagem a cada chamada.
   - Em carga alta, varias requisicoes iguais disputam banco desnecessariamente.

2. O repository era instanciado novamente a cada requisicao.
   - O custo e menor que o acesso ao banco, mas e trabalho repetido no caminho quente.

3. O TypeORM estava com `logging: true`.
   - Cada consulta SQL era impressa no console, aumentando I/O e ruido durante teste de carga.

## Melhorias implementadas

1. Cache em memoria para a resposta de `GET /pokemon`.
   - TTL configuravel por `POKEMON_LIST_CACHE_TTL_MS`.
   - Valor usado no teste: `30000` ms.
   - O cache e invalidado em `POST /pokemon` e `DELETE /pokemon`.

2. Reuso do `PokemonRepository`.
   - O repository passou a ser criado sob demanda e reaproveitado.

3. Log SQL controlado por variavel de ambiente.
   - `logging` agora so liga quando `DB_LOGGING=true`.

## Resultados comparativos

| Cenario | Requisicoes | Falhas | Req/s | Media | Mediana | p95 | Max |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Antes - cache desligado | 4517 | 0 | 160.83 | 297.36 ms | 300 ms | 430 ms | 808.91 ms |
| Depois - cache 30s | 10137 | 0 | 364.76 | 133.27 ms | 130 ms | 190 ms | 425.68 ms |

## Ganhos observados

- Throughput: de 160.83 req/s para 364.76 req/s, aumento de aproximadamente 127%.
- Tempo medio: de 297.36 ms para 133.27 ms, reducao de aproximadamente 55%.
- p95: de 430 ms para 190 ms, reducao de aproximadamente 56%.
- Falhas: 0 antes e 0 depois.

## Grafico do teste

![Grafico de performance do Locust](./assets/locust-performance.png)

## Arquivos alterados

- `node-api-boilerplate/src/endpoints/pokemon/PokemonController.ts`
- `node-api-boilerplate/src/config/database.ts`
- `node-api-boilerplate/docker-compose.yml`

## Arquivos de resultado do Locust

- `locust-performance-test/results_before_stats.csv`
- `locust-performance-test/results_before_failures.csv`
- `locust-performance-test/results_after_stats.csv`
- `locust-performance-test/results_after_failures.csv`
