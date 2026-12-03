# Resultados Estatísticos — Lab05 (Papel C: Lorran)

- **Coleta:** `20261203T034145.863062Z` (`data/oficial/20261203T034145.863062Z/resultados.csv`)
- **Validação de integridade:** aprovada (`reduzida`)
- **Desenho executado:** E1 n=20/célula e E2 n=10/célula; E2-B2 cancelado por prazo
- **Imagem OMB (timestamp ms):** `sha256:b8475ccc9922bc4f60049271e2d1de9b3bccbb3622f13aaac593e12339999fd6` (válida)
- **Máquina única:** sim (`AMD64 Family 25 Model 33 Stepping 2, AuthenticAMD`)
- **Contagens por status:** `{'sucesso': 120, 'falha': 1}`
- **IDs com repetição técnica:** 1 (`E1-kafka-1k-r01`)

## 1. Estatística descritiva por célula

| Exp | Métrica | Broker | Tam | n | Mediana | IQR | Média geom. | CV obs. | CV ref. (#207) |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| E1 | `throughput_msg_s` | kafka | 1 KiB | 20 | 143050,74 | 25143,40 | 140343,99 | 15,2% | 20,1% |
| E1 | `throughput_msg_s` | rabbitmq | 1 KiB | 20 | 10506,57 | 1724,35 | 10485,28 | 11,0% | 3,7% |
| E1 | `throughput_msg_s` | kafka | 16 KiB | 20 | 9347,88 | 1523,78 | 8980,19 | 14,2% | 30,3% |
| E1 | `throughput_msg_s` | rabbitmq | 16 KiB | 20 | 3194,72 | 313,34 | 3186,64 | 11,0% | 11,2% |
| E2 | `latencia_p99_ms` | kafka | 1 KiB | 10 | 29,00 | 26,25 | 20,24 | 70,7% | — |
| E2 | `latencia_p99_ms` | rabbitmq | 1 KiB | 10 | 112,00 | 613,50 | 189,07 | 114,9% | — |
| E2 | `latencia_p99_ms` | kafka | 16 KiB | 10 | 30,00 | 95,50 | 44,65 | 120,9% | — |
| E2 | `latencia_p99_ms` | rabbitmq | 16 KiB | 10 | 104,50 | 111,50 | 126,18 | 73,0% | — |

### Métricas complementares (`throughput_consumo_msg_s` e recursos M4)

| Exp | Métrica | Broker | Tam | n | Mediana | IQR | CV obs. |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| E1 | `throughput_consumo_msg_s` | kafka | 1 KiB | 20 | 132504,77 | 28578,55 | 18,5% |
| E1 | `cpu_percent_medio` | kafka | 1 KiB | 20 | 157,55 | 23,50 | 17,2% |
| E1 | `memoria_mib_media` | kafka | 1 KiB | 20 | 3425,24 | 114,91 | 2,7% |
| E1 | `throughput_consumo_msg_s` | kafka | 16 KiB | 20 | 9331,72 | 1659,85 | 20,6% |
| E1 | `cpu_percent_medio` | kafka | 16 KiB | 20 | 138,16 | 19,08 | 16,6% |
| E1 | `memoria_mib_media` | kafka | 16 KiB | 20 | 3468,00 | 43,35 | 1,9% |
| E1 | `throughput_consumo_msg_s` | rabbitmq | 1 KiB | 20 | 10507,07 | 1724,80 | 11,0% |
| E1 | `cpu_percent_medio` | rabbitmq | 1 KiB | 20 | 253,39 | 32,47 | 9,5% |
| E1 | `memoria_mib_media` | rabbitmq | 1 KiB | 20 | 189,96 | 5,08 | 4,0% |
| E1 | `throughput_consumo_msg_s` | rabbitmq | 16 KiB | 20 | 3197,92 | 313,56 | 11,0% |
| E1 | `cpu_percent_medio` | rabbitmq | 16 KiB | 20 | 186,37 | 28,24 | 9,2% |
| E1 | `memoria_mib_media` | rabbitmq | 16 KiB | 20 | 219,80 | 14,55 | 6,2% |
| E2 | `throughput_consumo_msg_s` | kafka | 1 KiB | 10 | 5294,22 | 16,63 | 0,3% |
| E2 | `cpu_percent_medio` | kafka | 1 KiB | 10 | 216,93 | 44,65 | 13,3% |
| E2 | `memoria_mib_media` | kafka | 1 KiB | 10 | 983,58 | 12,25 | 1,4% |
| E2 | `throughput_consumo_msg_s` | kafka | 16 KiB | 10 | 1611,28 | 10,20 | 0,5% |
| E2 | `cpu_percent_medio` | kafka | 16 KiB | 10 | 222,74 | 46,46 | 12,8% |
| E2 | `memoria_mib_media` | kafka | 16 KiB | 10 | 1326,43 | 252,12 | 12,6% |
| E2 | `throughput_consumo_msg_s` | rabbitmq | 1 KiB | 10 | 5304,49 | 35,18 | 0,8% |
| E2 | `cpu_percent_medio` | rabbitmq | 1 KiB | 10 | 255,97 | 18,17 | 5,6% |
| E2 | `memoria_mib_media` | rabbitmq | 1 KiB | 10 | 181,05 | 9,51 | 3,3% |
| E2 | `throughput_consumo_msg_s` | rabbitmq | 16 KiB | 10 | 1619,53 | 13,96 | 0,6% |
| E2 | `cpu_percent_medio` | rabbitmq | 16 KiB | 10 | 197,38 | 18,87 | 7,7% |
| E2 | `memoria_mib_media` | rabbitmq | 16 KiB | 10 | 190,97 | 5,81 | 3,0% |

## 2. Testes confirmatórios (H1 e H2, correção de Holm)

| Comparação | Shapiro log (K / R) | Teste recomendado | Welch p | MW p | p Holm (rec.) |
| --- | :---: | --- | ---: | ---: | ---: |
| E1 · Throughput (msg/s) · 1 KiB (H1) | 0,9659 / 0,7415 | `welch_log` | 1,98e-36 | 1,45e-11 | 7,90e-36 |
| E1 · Throughput (msg/s) · 16 KiB (H1) | 0,2461 / 0,5863 | `welch_log` | 8,33e-24 | 1,45e-11 | 2,50e-23 |
| E2 · Latência p99 (ms) · 1 KiB (H2) | 0,0910 / 0,0842 | `welch_log` | 0,0002 | 0,0004 | 0,0005 |
| E2 · Latência p99 (ms) · 16 KiB (H2) | 0,3748 / 0,6957 | `welch_log` | 0,0408 | 0,1033 | 0,0408 |

## 3. Interação broker × tamanho (H3)

| Experimento | Contraste log | Razão das razões | ANOVA F | ANOVA p | Permutação p |
| --- | ---: | ---: | ---: | ---: | ---: |
| `E1_throughput_msg_s` | -1,5581 | 0,211 | 685,689 | 8,82e-40 | 0,0002 |
| `E2_latencia_p99_ms` | 1,1957 | 3,306 | 3,290 | 0,0780 | 0,0794 |

## 4. Tamanho do efeito e incerteza (Kafka / RabbitMQ)

> **Nota:** os efeitos são interpretados pela magnitude e pelo intervalo de confiança; não rejeitar H₀ não significa igualdade entre os brokers.

| Comparação | Razão geométrica | IC 95% (bootstrap, semente 42) | δ de Cliff | Magnitude (Romano) |
| --- | ---: | :---: | ---: | --- |
| E1 · Throughput (msg/s) · 1 KiB (H1) | 13,385 | [12,301; 14,513] | +1,000 | grande |
| E1 · Throughput (msg/s) · 16 KiB (H1) | 2,818 | [2,594; 3,042] | +1,000 | grande |
| E2 · Latência p99 (ms) · 1 KiB (H2) | 0,107 | [0,043; 0,248] | -0,940 | grande |
| E2 · Latência p99 (ms) · 16 KiB (H2) | 0,354 | [0,154; 0,858] | -0,440 | médio |

## 5. Checagens de validade (alimentam `metodo.md` §4.2)

### 5.1 Efeito de ordem (regressão do log na posição)

| Exp | Métrica | Broker | Tam | n | Inclinação log | IC 95% contém 0? | p-valor |
| --- | --- | --- | ---: | ---: | ---: | :---: | ---: |
| E1 | `throughput_msg_s` | kafka | 1 KiB | 20 | -0,00184 | sim | 0,2425 |
| E1 | `throughput_msg_s` | rabbitmq | 1 KiB | 20 | -0,00197 | não | 0,0453 |
| E1 | `throughput_msg_s` | kafka | 16 KiB | 20 | 0,00068 | sim | 0,6920 |
| E1 | `throughput_msg_s` | rabbitmq | 16 KiB | 20 | -0,00263 | não | 0,0048 |
| E2 | `latencia_p99_ms` | kafka | 1 KiB | 10 | -0,05362 | não | 0,0463 |
| E2 | `latencia_p99_ms` | rabbitmq | 1 KiB | 10 | -0,04920 | sim | 0,1414 |
| E2 | `latencia_p99_ms` | kafka | 16 KiB | 10 | -0,05143 | sim | 0,0789 |
| E2 | `latencia_p99_ms` | rabbitmq | 16 KiB | 10 | 0,00259 | sim | 0,9184 |

### 5.2 Efeito de bloco

| Exp | Métrica | Tam | Razão broker ajustada | IC 95% ajustado | p bloco | Significativo? |
| --- | --- | ---: | ---: | :---: | ---: | :---: |
| E1 | `throughput_msg_s` | 1 KiB | 13,385 | [12,472; 14,364] | 8,92e-05 | sim |
| E1 | `throughput_msg_s` | 16 KiB | 2,818 | [2,598; 3,057] | 0,0553 | não |
| E2 | `latencia_p99_ms` | 1 KiB | — | — | — | indisponível |
| E2 | `latencia_p99_ms` | 16 KiB | — | — | — | indisponível |

### 5.3 Carga relativa no E2 (taxa ÷ capacidade mediana no E1)

| Broker | Tam | Taxa alvo E2 (msg/s) | Mediana E1 (msg/s) | Carga relativa (alvo / efetiva) |
| --- | ---: | ---: | ---: | :---: |
| kafka | 1 KiB | 5253 | 143050,7 | 3,7% / 3,7% |
| rabbitmq | 1 KiB | 5253 | 10506,6 | 50,0% / 50,5% |
| kafka | 16 KiB | 1597 | 9347,9 | 17,1% / 17,2% |
| rabbitmq | 16 KiB | 1597 | 3194,7 | 50,0% / 50,7% |

### 5.4 Sensibilidade às repetições e outliers preservados

- **Sensibilidade às repetições:** 1 ID(s) repetido(s); altera conclusão (significância ou direção)? **não**.
- **Outliers extremos (1,5 × IQR, nunca removidos):** 4 ocorrência(s) registrada(s).
  - `E1-rabbitmq-16k-r03` (E1 rabbitmq 16 KiB): `throughput_msg_s = 4015,01` (alto, preservado na amostra).
  - `E1-rabbitmq-16k-r13` (E1 rabbitmq 16 KiB): `throughput_msg_s = 2539,43` (baixo, preservado na amostra).
  - `E2-kafka-16k-r02` (E2 kafka 16 KiB): `latencia_p99_ms = 332,00` (alto, preservado na amostra).
  - `E2-rabbitmq-16k-r03` (E2 rabbitmq 16 KiB): `latencia_p99_ms = 419,00` (alto, preservado na amostra).

## 6. Reprodutibilidade

```powershell
python Lab05/analisar.py --oficial
python -m pytest Lab05/tests -q
```
