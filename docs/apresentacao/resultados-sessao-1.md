## Resultados dos ensaios

Arquivos: 2 · sessões: 1, 2 · tentativas: 20 · descartadas: 0 · válidas: 20

### Visa

| Tentativas válidas | Sucesso | Recuperado | Falha | Expirado | Cancelado | Taxa de sucesso (IC 95%) | Taxa 1ª leitura (IC 95%) |
|---|---|---|---|---|---|---|---|
| 10 | 8 | 2 | 0 | 0 | 0 | 100,0% (72,2–100,0%) | 80,0% (49,0–94,3%) |

**Falhas por categoria:** nenhuma

| Tempo (ms, leituras com sucesso) | n | Mediana | p90 | Média | Desvio-padrão |
|---|---|---|---|---|---|
| t_ciclo | 10 | 195,7 | 249,1 | 203,5 | 39,2 |
| t_ppse | 10 | 27,1 | 29,7 | 27,6 | 2,9 |
| t_aid | 10 | 26,0 | 31,2 | 26,6 | 3,6 |
| t_gpo | 10 | 94,4 | 130,6 | 100,4 | 27,0 |
| t_read | 10 | 0,0 | 0,0 | 0,0 | 0,0 |
| overhead † | 10 | 55,5 | 60,6 | 48,9 | 13,5 |
| t_deteccao * | 10 | 1903,8 | 4295,5 | 2397,7 | 1585,8 |
| t_total * | 10 | 2111,0 | 4540,8 | 2612,0 | 1613,3 |

† `t_ciclo` − (t_ppse + t_aid + t_gpo + t_read): ponte nativa, extração e runner.
\* depende do tempo de reação do operador; não entra na comparação entre bandeiras.

### Mastercard

| Tentativas válidas | Sucesso | Recuperado | Falha | Expirado | Cancelado | Taxa de sucesso (IC 95%) | Taxa 1ª leitura (IC 95%) |
|---|---|---|---|---|---|---|---|
| 10 | 9 | 0 | 1 | 0 | 0 | 90,0% (59,6–98,2%) | 90,0% (59,6–98,2%) |

**Falhas por categoria:** READ_FAILED_MAX_RETRIES (1)

| Tempo (ms, leituras com sucesso) | n | Mediana | p90 | Média | Desvio-padrão |
|---|---|---|---|---|---|
| t_ciclo | 9 | 231,2 | 283,7 | 250,8 | 44,7 |
| t_ppse | 9 | 18,8 | 23,2 | 20,5 | 5,2 |
| t_aid | 9 | 16,1 | 20,0 | 17,4 | 3,3 |
| t_gpo | 9 | 23,2 | 35,4 | 27,0 | 14,8 |
| t_read | 9 | 123,0 | 143,6 | 125,5 | 22,3 |
| overhead † | 9 | 59,7 | 65,3 | 60,5 | 4,0 |
| t_deteccao * | 9 | 1192,4 | 2515,5 | 1669,8 | 1138,6 |
| t_total * | 9 | 1456,4 | 2816,9 | 1936,1 | 1140,5 |

† `t_ciclo` − (t_ppse + t_aid + t_gpo + t_read): ponte nativa, extração e runner.
\* depende do tempo de reação do operador; não entra na comparação entre bandeiras.

### Total

| Tentativas válidas | Sucesso | Recuperado | Falha | Expirado | Cancelado | Taxa de sucesso (IC 95%) | Taxa 1ª leitura (IC 95%) |
|---|---|---|---|---|---|---|---|
| 20 | 17 | 2 | 1 | 0 | 0 | 95,0% (76,4–99,1%) | 85,0% (64,0–94,8%) |

**Falhas por categoria:** READ_FAILED_MAX_RETRIES (1)

| Tempo (ms, leituras com sucesso) | n | Mediana | p90 | Média | Desvio-padrão |
|---|---|---|---|---|---|
| t_ciclo | 19 | 226,4 | 266,0 | 225,9 | 47,4 |
| t_ppse | 19 | 25,7 | 30,0 | 24,3 | 5,4 |
| t_aid | 19 | 23,1 | 30,6 | 22,2 | 5,8 |
| t_gpo | 19 | 73,8 | 123,8 | 65,6 | 43,4 |
| t_read | 19 | 0,0 | 125,9 | 59,4 | 66,1 |
| overhead † | 19 | 58,3 | 64,5 | 54,4 | 11,5 |
| t_deteccao * | 19 | 1214,9 | 4201,3 | 2052,9 | 1404,7 |
| t_total * | 19 | 1456,4 | 4449,5 | 2291,8 | 1414,1 |

† `t_ciclo` − (t_ppse + t_aid + t_gpo + t_read): ponte nativa, extração e runner.
\* depende do tempo de reação do operador; não entra na comparação entre bandeiras.

