# Benchmark Report 202611281108

**Profile:** server · **Ramp:** 10s · **Warmup:** 10s · **Sleep between tests:** 30s · **Tests:** 141

All throughput values are requests/s. 🥇🥈🥉 mark the top three per column.

## Data Type Serialization (perf-test)

### Throughput matrix

| Framework | 1vu/1rec | 1vu/10rec | 1vu/100rec | 1vu/500rec | 50vu/1rec | 50vu/10rec | 50vu/100rec | 50vu/500rec | 100vu/1rec | 100vu/10rec | 100vu/100rec | 100vu/500rec | 200vu/1rec | 200vu/10rec | 200vu/100rec | 200vu/500rec |
|-----------|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥈 509 | 🥈 279 | 🥈 96.41 | 🥈 24.99 | 🥇 19,436 | 🥇 13,619 | 🥈 2,017 | 🥈 459 | 🥇 20,407 | 🥇 15,235 | 🥈 2,104 | 🥈 471 | 🥇 21,140 | 🥇 15,823 | 🥈 2,144 | 🥈 476 |
| Swoole PHP 6.2.6 | 🥇 777 | 🥇 288 | 🥇 103 | 🥇 27.12 | 🥈 17,269 | 🥈 13,308 | 🥇 2,806 | 🥇 616 | 🥈 18,582 | 🥈 13,913 | 🥇 2,920 | 🥇 644 | 🥈 19,161 | 🥈 13,718 | 🥇 2,958 | 🥇 670 |
| PostgREST 16.6 | 🥉 392 | 🥉 194 | 🥉 68.07 | 🥉 18.75 | 🥉 4,420 | 🥉 4,213 | 🥉 1,997 | 🥉 449 | 🥉 4,294 | 4,027 | 🥉 2,102 | 🥉 464 | 🥉 4,285 | 🥉 3,986 | 🥉 2,143 | 🥉 475 |
| Go 1.27 | — | — | — | — | — | — | — | — | — | 🥉 13,763 | — | — | — | — | — | — |

### Scaling behavior

Scaling at 1 record(s): requests/s per VU level.

Scaling = the best level divided by the 1 VU level.

| Framework | 1 VU | 50 VU | 100 VU | 200 VU | Scaling |
|-----------|---:|---:|---:|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 509 | 19,436 | 20,407 | 21,140 | **41.5x** |
| Swoole PHP 6.2.6 | 777 | 17,269 | 18,582 | 19,161 | **24.7x** |
| PostgREST 16.6 | 392 | 4,420 | 4,294 | 4,285 | **11.3x** |

### Latency under heaviest load

Latency distribution at 200vu/500rec (ms).

| Framework | avg | med | p90 | p95 | p99 | max |
|-----------|----:|----:|----:|----:|----:|----:|
| Swoole PHP 6.2.6 | 95.9 | 35.7 | 291.1 | 390.0 | 678.8 | 1,671.7 |
| NpgsqlRest Routine AOT 3.21.0 | 118.0 | 47.2 | 346.0 | 480.0 | 818.4 | 1,882.2 |
| PostgREST 16.6 | 124.8 | 49.9 | 353.7 | 494.8 | 830.5 | 2,332.1 |

## Cross-Scenario Summary

| Framework | Minimal | Post | Nested | Large | Params | Table-get | Table-list | Table-insert |
|-----------|---:|---:|---:|---:|---:|---:|---:|---:|
| Go 1.27 | 🥇 62,258 | 🥇 40,183 | 🥇 20,571 | 🥇 8,229 | 🥇 52,239 | 🥇 56,223 | 🥈 30,492 | 🥇 33,206 |
| NpgsqlRest Routine AOT 3.21.0 | 🥈 50,760 | 🥈 30,596 | 🥉 16,069 | 2,092 | 🥈 36,969 | 🥈 45,567 | 🥇 30,757 | 🥈 30,475 |
| Swoole PHP 6.2.6 | 🥉 26,918 | 🥉 22,415 | 🥈 16,160 | 🥈 6,419 | 🥉 21,563 | 🥉 24,855 | 🥉 19,391 | 🥉 22,859 |
| PostgREST 16.6 | 7,655 | 6,730 | 6,267 | 🥉 4,211 | 4,143 | 7,202 | 6,290 | 6,400 |

Reference combos: Minimal = 100vu, Post = 50vu/10rec, Nested = 50vu/100rec/d1, Large = 25vu/100kb, Params = 50vu, Table-get = 50vu, Table-list = 50vu, Table-insert = 50vu.

## Minimal Baseline (minimal)

| Framework | 100vu | 200vu | 500vu |
|-----------|---:|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥈 50,760 | 🥇 53,975 | 🥇 50,382 |
| Swoole PHP 6.2.6 | 🥉 26,918 | 🥈 27,390 | 🥈 27,246 |
| PostgREST 16.6 | 7,655 | 🥉 7,261 | 🥉 6,807 |
| Go 1.27 | 🥇 62,258 | — | — |

## POST Body Parsing (post)

| Framework | 50vu/10rec | 50vu/100rec | 100vu/10rec | 100vu/100rec | 200vu/10rec | 200vu/100rec |
|-----------|---:|---:|---:|---:|---:|---:|
| Swoole PHP 6.2.6 | 🥉 22,415 | 🥇 11,978 | 🥈 22,699 | 🥇 12,693 | 🥈 22,661 | 🥇 12,486 |
| NpgsqlRest Routine AOT 3.21.0 | 🥈 30,596 | 🥈 5,942 | 🥇 31,963 | 🥈 5,893 | 🥇 31,031 | 🥈 5,866 |
| PostgREST 16.6 | 6,730 | 🥉 5,624 | 🥉 6,657 | 🥉 5,558 | 🥉 5,991 | 🥉 5,207 |
| Go 1.27 | 🥇 40,183 | — | — | — | — | — |

## Nested JSON (nested)

| Framework | 50vu/100rec/d1 | 50vu/100rec/d2 | 50vu/100rec/d3 | 100vu/100rec/d1 | 100vu/100rec/d2 | 100vu/100rec/d3 |
|-----------|---:|---:|---:|---:|---:|---:|
| Swoole PHP 6.2.6 | 🥈 16,160 | 🥇 15,582 | 🥇 14,826 | 🥇 16,687 | 🥇 16,324 | 🥇 15,542 |
| NpgsqlRest Routine AOT 3.21.0 | 🥉 16,069 | 🥈 12,126 | 🥈 9,245 | 🥈 15,542 | 🥈 11,659 | 🥈 8,844 |
| PostgREST 16.6 | 6,267 | 🥉 6,170 | 🥉 6,044 | 🥉 6,186 | 🥉 6,213 | 🥉 6,178 |
| Go 1.27 | 🥇 20,571 | — | — | — | — | — |

## Large Payload (large)

| Framework | 25vu/100kb | 25vu/500kb | 50vu/100kb | 50vu/500kb |
|-----------|---:|---:|---:|---:|
| Swoole PHP 6.2.6 | 🥈 6,419 | 🥇 1,840 | 🥇 8,525 | 🥇 2,256 |
| PostgREST 16.6 | 🥉 4,211 | 🥈 1,227 | 🥈 4,700 | 🥈 1,316 |
| NpgsqlRest Routine AOT 3.21.0 | 2,092 | 🥉 808 | 🥉 3,240 | 🥉 1,112 |
| Go 1.27 | 🥇 8,229 | — | — | — |

## Many Parameters (params)

| Framework | 50vu | 100vu | 200vu |
|-----------|---:|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥈 36,969 | 🥇 37,977 | 🥇 38,639 |
| Swoole PHP 6.2.6 | 🥉 21,563 | 🥈 21,640 | 🥈 21,835 |
| PostgREST 16.6 | 4,143 | 🥉 4,126 | 🥉 4,066 |
| Go 1.27 | 🥇 52,239 | — | — |

## Table: One Row by Primary Key (table-get)

| Framework | 50vu | 200vu |
|-----------|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥈 45,567 | 🥇 48,117 |
| Swoole PHP 6.2.6 | 🥉 24,855 | 🥈 25,354 |
| PostgREST 16.6 | 7,202 | 🥉 6,531 |
| Go 1.27 | 🥇 56,223 | — |

## Table: One Page of a List (table-list)

| Framework | 50vu | 200vu |
|-----------|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥇 30,757 | 🥇 32,426 |
| Swoole PHP 6.2.6 | 🥉 19,391 | 🥈 19,600 |
| PostgREST 16.6 | 6,290 | 🥉 5,659 |
| Go 1.27 | 🥈 30,492 | — |

## Table: Insert Returning the Row (table-insert)

| Framework | 50vu | 200vu |
|-----------|---:|---:|
| NpgsqlRest Routine AOT 3.21.0 | 🥈 30,475 | 🥇 39,889 |
| Swoole PHP 6.2.6 | 🥉 22,859 | 🥈 24,308 |
| PostgREST 16.6 | 6,400 | 🥉 5,789 |
| Go 1.27 | 🥇 33,206 | — |

## Resource Usage (during test windows only)

| Service | Peak Memory (MB) | Avg Memory (MB) | Avg CPU (%) |
|---------|----------------:|----------------:|------------:|
| Axum 0.8.9 | 1.5 | 1.1 | 0.00 |
| Actix-web 1.100.0 | 2.1 | 1.6 | 0.00 |
| Gin 1.12.0 | 4.6 | 3.7 | 0.00 |
| NpgsqlRest SQL Files AOT 3.21.0 | 20.2 | 20.1 | 0.00 |
| NpgsqlRest SQL Files AOT 4.1.0 | 22.1 | 21.6 | 0.00 |
| NpgsqlRest Routine AOT 4.1.0 | 22.6 | 22.3 | 0.00 |
| .NET 11 Npgsql | 38.4 | 37.6 | 0.00 |
| .NET 10 Npgsql | 38.6 | 38.3 | 0.00 |
| .NET 10 Dapper | 39.6 | 39.1 | 0.00 |
| .NET 11 Dapper | 40.4 | 39.0 | 0.00 |
| Bun 1.4.5 | 42.8 | 41.5 | 0.00 |
| NpgsqlRest Routine JIT 4.1.0 | 43.1 | 40.2 | 0.00 |
| NpgsqlRest SQL Files JIT 4.1.0 | 44.0 | 40.9 | 0.00 |
| Go 1.27 | 45.1 | 30.0 | 322.61 |
| NpgsqlRest Routine JIT 3.21.0 | 48.1 | 47.8 | 0.00 |
| NpgsqlRest SQL Files JIT 3.21.0 | 48.4 | 47.9 | 0.00 |
| .NET 10 EF | 52.8 | 52.4 | 0.00 |
| .NET 11 EF | 56.2 | 55.8 | 0.00 |
| Deno 2.9.8 | 80.5 | 80.0 | 0.00 |
| Express 5.3.0 | 108.9 | 108.6 | 0.00 |
| Fastify 5.12.8 | 126.4 | 125.9 | 0.00 |
| PostgREST 16.6 | 142.0 | 82.7 | 228.11 |
| Swoole PHP 6.2.6 | 146.0 | 82.1 | 310.96 |
| Hasura 2.50.10 | 160.9 | 159.0 | 0.00 |
| Django 6.1.3 | 168.1 | 167.9 | 0.00 |
| FastAPI 0.165.0 | 190.0 | 189.5 | 0.00 |
| Spring Boot 4.2.0 | 201.0 | 194.3 | 0.00 |
| NestJS 12.6.0 | 218.0 | 217.3 | 0.00 |
| PostGraphile 5.2.1 | 318.2 | 316.8 | 0.00 |
| NpgsqlRest Routine AOT 3.21.0 | 347.3 | 119.9 | 277.15 |
| Laravel Octane 13.43.0 | 453.2 | 452.3 | 0.00 |

## What Was at Its Limit

A component is "at its limit" in a test when its average CPU over the test was at least 85% of the cores it may use. Of 141 tests with resource samples:

| At its limit | Tests | Share |
|--------------|------:|------:|
| nothing (latency or the concurrency level set the pace) | 60 | 43% |
| the service under test | 42 | 30% |
| the load generator | 27 | 19% |
| PostgreSQL | 5 | 4% |
| the service under test and PostgreSQL | 4 | 3% |
| the service under test and the load generator | 3 | 2% |

| Scenario | Tests | Service | PostgreSQL | Load generator | Nothing |
|----------|------:|--------:|-----------:|---------------:|--------:|
| large | 13 | 1 | 1 | 0 | 11 |
| minimal | 10 | 6 | 0 | 0 | 4 |
| nested | 19 | 6 | 0 | 6 | 7 |
| params | 10 | 6 | 0 | 0 | 4 |
| perf-test | 49 | 8 | 8 | 19 | 19 |
| post | 19 | 10 | 0 | 5 | 6 |
| table-get | 7 | 4 | 0 | 0 | 3 |
| table-insert | 7 | 3 | 0 | 0 | 4 |
| table-list | 7 | 5 | 0 | 0 | 2 |

Read a throughput number as a statement about a service only in tests where the service was at its limit and neither PostgreSQL nor the load generator was. `results_extended.csv` has the column `atLimit` for every test.

## Time in PostgreSQL

For each scenario at its reference test: milliseconds PostgreSQL spent executing one statement of the
service (pg_stat_statements: total execution time / calls), and in brackets that time as a share of the
average request latency k6 measured. The rest of a request's time is the service, the driver, the
network between the containers and waiting for a connection. Planning time is not included.

| Framework | minimal | post | nested | large | params | table-get | table-list | table-insert | Connections |
|-----------|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Go 1.27 | 0.002 (0%) | 0.011 (1%) | 0.178 (10%) | 1.022 (44%) | 0.030 (4%) | 0.027 (4%) | 0.085 (6%) | 0.043 (3%) | 100 |
| NpgsqlRest Routine AOT 3.21.0 | 0.003 (0%) | 0.021 (2%) | 0.205 (10%) | 2.974 (31%) | 0.002 (0%) | 0.027 (3%) | 0.056 (4%) | 0.037 (3%) | 100 |
| PostgREST 16.6 | 0.018 (0%) | 0.084 (1%) | 0.190 (3%) | 1.111 (24%) | 0.065 (1%) | 0.047 (1%) | 0.113 (2%) | 0.074 (1%) | 101 |
| Swoole PHP 6.2.6 | 0.003 (0%) | 0.017 (1%) | 0.093 (4%) | 0.243 (8%) | 0.002 (0%) | 0.028 (2%) | 0.056 (3%) | 0.037 (2%) | 100 |

Connections: the most connections the service held open at the end of any of these tests.

## Memory by Scenario

Peak memory in MB of the service container during the tests of each scenario (the highest of all its
concurrency levels and sizes), sampled once a second. Memory is what `docker stats` reports: the
container's memory without the file cache the kernel can drop. Lowest first; medals for the three lowest.

| Framework | perf-test | minimal | post | nested | large | params | table-get | table-list | table-insert | Highest |
|-----------|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Go 1.27 | 🥇 45 | 🥇 41 | 🥇 37 | 🥇 30 | 🥇 32 | 🥇 30 | 🥇 25 | 🥇 27 | 🥇 28 | 45 |
| PostgREST 16.6 | 🥉 142 | 🥉 125 | 🥉 101 | 🥈 80 | 🥈 137 | 🥈 86 | 🥈 88 | 🥈 88 | 🥈 96 | 142 |
| Swoole PHP 6.2.6 | 🥈 78 | 🥈 89 | 🥈 86 | 🥉 84 | 🥉 146 | 🥉 142 | 🥉 142 | 🥉 142 | 🥉 145 | 146 |
| NpgsqlRest Routine AOT 3.21.0 | 173 | 128 | 104 | 105 | 330 | 347 | 180 | 176 | 150 | 347 |

## Throughput per CPU Core

perf-test at 100 VU, 1 record(s). CPU cores used = average CPU of the service during the test / 100.

| Framework | Requests/s | CPU cores used | Requests/s per core | Peak memory (MB) |
|-----------|-----------:|---------------:|--------------------:|-----------------:|
| NpgsqlRest Routine AOT 3.21.0 | 20,407 | 3.13 | 🥇 6,530 | 88 |
| Swoole PHP 6.2.6 | 18,582 | 3.41 | 🥈 5,455 | 31 |
| PostgREST 16.6 | 4,294 | 2.54 | 🥉 1,690 | 72 |

## Test Completion

Every test ended with exit code 0: no threshold was crossed, nothing was aborted.

## Lines of Code

| Framework | Lines of Code |
|-----------|--------------:|
| PostgREST 16.6 | 16 (config only) |
| NpgsqlRest Routine AOT 3.21.0 | 21 (config only) |
| Swoole PHP 6.2.6 | 295 |
| Go 1.27 | 408 |

## Run Environment

- Started: 2026-11-28T11:08:39Z (UTC), commit `0454094e0183`
- Host: AMD EPYC-Milan Processor, 48 CPUs, 188669 MB, Ubuntu 26.04.1 LTS, kernel Linux 7.0.0-44-generic x86_64
- Docker 29.1.3, Compose 2.40.3+ds1-0ubuntu1, PostgreSQL 19.0, k6 v2.4.0 (commit/dd9395906d, go1.27.3, linux/amd64)

| Container | Image | CPU set |
|-----------|-------|---------|
| axum-app-v0.8.9 | `src-axum-app-v0.8.9` (7ddd0bcffc2c) | 28-31 |
| bun-app-v1.4.5 | `src-bun-app-v1.4.5` (f080f60be123) | 28-31 |
| deno-app-v2.9.8 | `src-deno-app-v2.9.8` (86e79ddad6a1) | 28-31 |
| django-app-v6.1.3 | `src-django-app-v6.1.3` (0cf2ce8d58a8) | 28-31 |
| express-app-v5.3.0 | `src-express-app-v5.3.0` (61f94dbbefde) | 28-31 |
| fastapi-app-v0.165.0 | `src-fastapi-app-v0.165.0` (f18a30e4917d) | 28-31 |
| fastify-app-v5.12.8 | `src-fastify-app-v5.12.8` (4c697647423d) | 28-31 |
| gin-app-v1.12.0 | `src-gin-app-v1.12.0` (c10107e50272) | 28-31 |
| go-app-v1.27 | `src-go-app-v1.27` (efc45d02bf33) | 28-31 |
| hasura-v2.50.10 | `hasura/graphql-engine:v2.50.10.cli-migrations-v3` (2821e7d65901) | 28-31 |
| java25-spring-boot-v4.2.0 | `src-java25-spring-boot-v4.2.0` (e09856554a1f) | 28-31 |
| laravel-v13.43.0-octane-app | `src-laravel-v13.43.0-octane-app` (3aaac94fc9dc) | 28-31 |
| nestjs-app-v12.6.0 | `src-nestjs-app-v12.6.0` (d8ac8139ce34) | 28-31 |
| net10-minapi-dapper-jit | `src-net10-minapi-dapper-jit` (40f3e8c4d73c) | 28-31 |
| net10-minapi-ef-jit | `src-net10-minapi-ef-jit` (7a63f3f8581c) | 28-31 |
| net10-minapi-npgsql-jit | `src-net10-minapi-npgsql-jit` (1daf1cb747b7) | 28-31 |
| net11-minapi-dapper-jit | `src-net11-minapi-dapper-jit` (de0a42758637) | 28-31 |
| net11-minapi-ef-jit | `src-net11-minapi-ef-jit` (ead73c7a8707) | 28-31 |
| net11-minapi-npgsql-jit | `src-net11-minapi-npgsql-jit` (133308390789) | 28-31 |
| npgsqlrest-file-aot-v3.21.0 | `vbilopav/npgsqlrest:v3.21.0` (f07577ba1c94) | 28-31 |
| npgsqlrest-file-aot-v4.1.0 | `vbilopav/npgsqlrest:v4.1.0` (2a76ed8a526a) | 28-31 |
| npgsqlrest-file-jit-v3.21.0 | `vbilopav/npgsqlrest:v3.21.0-jit` (eca629de3500) | 28-31 |
| npgsqlrest-file-jit-v4.1.0 | `vbilopav/npgsqlrest:v4.1.0-jit` (b22cce8310a0) | 28-31 |
| npgsqlrest-routine-aot-v3.21.0 | `vbilopav/npgsqlrest:v3.21.0` (f07577ba1c94) | 28-31 |
| npgsqlrest-routine-aot-v4.1.0 | `vbilopav/npgsqlrest:v4.1.0` (2a76ed8a526a) | 28-31 |
| npgsqlrest-routine-jit-v3.21.0 | `vbilopav/npgsqlrest:v3.21.0-jit` (eca629de3500) | 28-31 |
| npgsqlrest-routine-jit-v4.1.0 | `vbilopav/npgsqlrest:v4.1.0-jit` (b22cce8310a0) | 28-31 |
| postgraphile-v5.2.1 | `src-postgraphile-v5.2.1` (fbd0221b4223) | 28-31 |
| postgres | `postgres:19.0-alpine` (cac45fb483ca) | 0-15 |
| postgrest-v16.6 | `postgrest/postgrest:v16.6` (5ce030c15350) | 28-31 |
| rust-app-v1.100.0 | `src-rust-app-v1.100.0` (fff8ac0e8886) | 28-31 |
| swoole-php-app-v6.2.6 | `src-swoole-php-app-v6.2.6` (e038888e02d4) | 28-31 |
| test | `src-test` (5dec0b28f1bb) | 16-27 |
