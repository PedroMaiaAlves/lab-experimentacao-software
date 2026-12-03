# Impacto e recomendação — Kafka × RabbitMQ

## 1. Escala dos softwares estudados

As evidências foram atualizadas em 03/12/2026 por `python Lab05/evidencias.py` e preservadas
em `data/evidencias/impacto_2026-12-03.json`.

| Software | Evidência pública | Valor observado | Fonte |
| --- | --- | ---: | --- |
| RabbitMQ | Pulls da imagem oficial | 3.937.938.568 | [Docker Hub API](https://hub.docker.com/v2/repositories/library/rabbitmq/) |
| Apache Kafka | Pulls somados de `apache/kafka`, `confluentinc/cp-kafka` e `bitnami/kafka` | 774.344.155 | [Docker Hub](https://hub.docker.com/r/apache/kafka) |
| Apache Kafka | Adoção corporativa | mais de 80% da Fortune 100 | [Apache Kafka](https://kafka.apache.org/) |

Os números não medem usuários únicos, mas demonstram que ambos estão em operação em larga
escala e que a escolha afeta sistemas que processam grandes volumes de eventos.

## 2. Conversão para custo computacional

Para cada execução válida, o consumo do container foi convertido para um milhão de mensagens:

`vCPU-h/1M = (CPU% / 100) × (1.000.000 / throughput) / 3.600`

`GiB-h/1M = (RAM MiB / 1.024) × (1.000.000 / throughput) / 3.600`

Isso evita avaliar apenas velocidade: CPU representa custo de processamento e GiB-h evidencia
o footprint de memória, especialmente relevante para a JVM do Kafka.

## 3. Resultado oficial

Coleta `20261203T034145.863062Z`: E1 com n=20 por célula e E2 com n=10 por célula.

| Exp | Tamanho | Broker | vCPU-h/1M | GiB-h/1M |
| --- | ---: | --- | ---: | ---: |
| E1 | 1 KiB | Kafka | 0,0030 | 0,0066 |
| E1 | 1 KiB | RabbitMQ | 0,0650 | 0,0049 |
| E1 | 16 KiB | Kafka | 0,0434 | 0,1011 |
| E1 | 16 KiB | RabbitMQ | 0,1631 | 0,0188 |
| E2 | 1 KiB | Kafka | 0,1139 | 0,0504 |
| E2 | 1 KiB | RabbitMQ | 0,1343 | 0,0093 |
| E2 | 16 KiB | Kafka | 0,3836 | 0,2230 |
| E2 | 16 KiB | RabbitMQ | 0,3378 | 0,0319 |

- **Throughput:** Kafka entregou 13,385× o throughput geométrico do RabbitMQ em 1 KiB e
  2,818× em 16 KiB. Os ICs de 95% foram [12,301; 14,513] e [2,594; 3,042].
- **Latência:** sob a mesma carga absoluta, a razão geométrica Kafka/RabbitMQ da p99 foi
  0,107 em 1 KiB e 0,354 em 16 KiB. Isso corresponde a p99 geométrica aproximadamente 89%
  e 65% menor no Kafka.
- **CPU:** em saturação, Kafka gastou cerca de 21× menos vCPU-h/1M em 1 KiB e 3,8× menos em
  16 KiB. No E2, a diferença foi pequena em 1 KiB e o RabbitMQ foi cerca de 12% melhor em
  16 KiB.
- **Memória:** RabbitMQ foi consistentemente mais econômico. No E2, Kafka consumiu cerca de
  5,4× mais GiB-h/1M em 1 KiB e 7,0× mais em 16 KiB.

## 4. Recomendação prática

- Priorize **Kafka** quando throughput e latência de cauda neste padrão de carga forem os
  critérios dominantes e houver memória disponível.
- Considere **RabbitMQ** quando footprint de memória, roteamento e simplicidade operacional
  forem mais importantes do que throughput máximo.
- Não trate os números como capacidade de produção: eles descrevem um nó único em Docker,
  com um produtor, um consumidor e uma partição ou fila.

O E2 usou a mesma taxa absoluta para ambos. Essa taxa representou apenas 3,7% e 17,1% da
capacidade mediana do Kafka, contra cerca de 50% do RabbitMQ. Portanto, a vantagem de latência
do Kafka também reflete sua maior folga de capacidade neste ambiente.

## 5. Limitações

1. O `E2-B2` foi cancelado por prazo; H2 e H3 têm n=10 por célula e não permitem medir efeito
   de bloco no E2.
2. A coleta não representa clusters multinó, replicação por rede, discos dedicados nem tuning.
3. CPU do cliente OMB, disco, rede e custo operacional da equipe não entram na conversão.
4. A interação de tamanho na latência do E2 não foi significativa; isso não prova ausência de
   interação, sobretudo com a amostra reduzida.
