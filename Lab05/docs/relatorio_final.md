# Relatório final — Kafka × RabbitMQ em operação controlada

## Resumo executivo

Este estudo comparou Apache Kafka 4.4.0 e RabbitMQ 4.4.1 sob a mesma máquina, a mesma
ferramenta de carga e garantias de durabilidade equivalentes. O Kafka sustentou mais
mensagens por segundo e teve menor latência p99 nas quatro comparações principais. O
RabbitMQ usou muito menos memória. A decisão prática depende, portanto, do que limita o
sistema: capacidade e latência favorecem Kafka neste cenário; footprint de memória e
recursos próprios de roteamento podem favorecer RabbitMQ.

## 1. Software real e impacto

Os dois brokers são usados em produção em larga escala. Em 03/12/2026, as imagens
monitoradas de Kafka somavam 774.344.155 pulls no Docker Hub; a imagem oficial do RabbitMQ
registrava 3.937.938.568 pulls. O site do Apache Kafka informa adoção por mais de 80% das
empresas Fortune 100. Esses números não representam usuários únicos, mas demonstram a
escala e a relevância da escolha. O snapshot reproduzível está em
`data/evidencias/impacto_2026-12-03.json`.

## 2. Pergunta e caminho de pesquisa

**Pergunta:** com durabilidade equivalente e o mesmo hardware, Kafka e RabbitMQ diferem em
throughput máximo e latência de cauda p99? A diferença muda com o tamanho da mensagem?

Executamos os brokers localmente em containers Docker. Não houve carga sobre serviços de
terceiros nem coleta de dados pessoais. O objeto de pesquisa foi o software funcionando,
sob carga, e não seus repositórios de código.

## 3. Classificação nas sete categorias

| Categoria | Classificação | Justificativa |
| --- | --- | --- |
| Natureza | Aplicada | Apoia uma decisão de arquitetura de mensageria |
| Objetivo | Explicativa | Manipula broker e tamanho para explicar o efeito no desempenho |
| Abordagem | Quantitativa | Usa métricas numéricas em escala de razão |
| Procedimento | Experimental | Aplica tratamentos em ambiente controlado e ordem aleatória |
| Tempo | Transversal | Mede uma janela definida, sem acompanhar evolução histórica |
| Controle | Laboratório, in vitro | Fixa hardware, versões, carga, durabilidade e topologia |
| Evidência | Interna forte, externa limitada | Sustenta causalidade neste ambiente, sem representar todo cluster de produção |

## 4. Método e conceitos aplicados

O desenho fatorial 2 × 2 cruzou broker (Kafka/RabbitMQ) e mensagem (1 KiB/16 KiB). O E1
mediu throughput na saturação; o E2 mediu latência ponta a ponta p99 sob uma taxa fixa igual
a 50% da menor mediana do E1. Cada execução recriou containers e volumes, descartou o
aquecimento e seguiu ordem aleatória com semente 42.

O plano aplicou GQM, hipóteses bicaudais com alfa 0,05, correção de Holm, Welch no log das
métricas, Mann–Whitney como análise complementar, razão de médias geométricas, intervalo de
95% por bootstrap e delta de Cliff. Efeitos de ordem, bloco, repetições e valores extremos
também foram verificados.

A coleta executada teve E1 com n=20 por célula e E2 com n=10 por célula: 120 IDs válidos e
uma falha técnica preservada. O E2-B2 foi cancelado por prazo. Essa decisão foi registrada
antes da análise final em `desvio_protocolo.json`; nenhum valor foi inventado, duplicado ou
descartado por parecer extremo.

## 5. Reaproveitamento dos laboratórios anteriores

- **Lab01:** automação e snapshot datado das evidências públicas.
- **Lab02:** tratamentos, blocos, randomização e desenho fatorial.
- **Lab03:** throughput e latência como indicadores operacionais e discussão de SLO.
- **Lab04:** escolha pré-definida de testes, poder estatístico, semente fixa, bootstrap e
  dashboard Streamlit.

O trabalho novo foi a instrumentação real dos brokers, o protocolo com imagens Docker
congeladas, a correção do timestamp do RabbitMQ, a coleta oficial e a conversão dos
resultados em custo computacional.

## 6. Resultados

| Resultado | 1 KiB | 16 KiB |
| --- | ---: | ---: |
| Mediana de throughput Kafka | 143.050,74 msg/s | 9.347,88 msg/s |
| Mediana de throughput RabbitMQ | 10.506,57 msg/s | 3.194,72 msg/s |
| Razão geométrica de throughput K/R | 13,385 [12,301; 14,513] | 2,818 [2,594; 3,042] |
| Mediana do p99 Kafka | 29 ms | 30 ms |
| Mediana do p99 RabbitMQ | 112 ms | 104,5 ms |
| Razão geométrica do p99 K/R | 0,107 [0,043; 0,248] | 0,354 [0,154; 0,858] |

As quatro comparações permaneceram significativas após Holm. Os efeitos de throughput
foram grandes nos dois tamanhos; os efeitos de p99 foram grande em 1 KiB e médio em 16 KiB.
O tamanho da mensagem alterou significativamente a vantagem de throughput do Kafka. Para a
latência, a interação não alcançou significância no E2 reduzido (permutação p=0,0794), o que
é evidência insuficiente para concluir se ela existe, e não prova de igualdade.

## 7. Ameaças à validade

- **Conclusão:** o E2 tem n=10 por célula e um bloco. Seus intervalos são mais largos e não
  há estimativa de efeito de bloco. Valores extremos válidos foram preservados.
- **Interna:** houve uma falha técnica, repetida com o mesmo ID e mantida no histórico. O
  efeito de bloco no E1 não mudou a razão ajustada; alguns efeitos de ordem pedem cautela.
- **Construto:** o piloto revelou dois defeitos: controle adaptativo no E1 e timestamp do
  RabbitMQ em segundos. Ambos foram corrigidos e verificados antes da coleta oficial.
- **Externa:** um nó único em Docker, um produtor, um consumidor e uma partição ou fila não
  representam clusters multinó, rede entre máquinas, tuning ou toda semântica dos brokers.

## 8. Impacto e resposta final

Na saturação com mensagens de 1 KiB, a mediana estimada foi 0,0030 vCPU-h por milhão de
mensagens no Kafka e 0,0650 no RabbitMQ. Em 16 KiB, foi 0,0434 contra 0,1631. O Kafka,
porém, apresentou footprint de memória muito maior: no E2, cerca de 5,4× mais GiB-h por
milhão em 1 KiB e 7,0× mais em 16 KiB.

**O que o estudo mostrou?** Neste ambiente e com estas configurações, Kafka teve maior
throughput e menor p99, especialmente com mensagens pequenas. RabbitMQ consumiu muito menos
memória. A vantagem de throughput do Kafka diminuiu quando a mensagem cresceu.

**O que isso significa para quem usa o software?** Uma equipe limitada por volume ou
latência de cauda deve priorizar Kafka e dimensionar memória. Uma equipe limitada por
memória, ou que dependa de roteamento e operação próprios do RabbitMQ, pode aceitar menor
capacidade máxima em troca dessas características. Os valores absolutos servem para este
ambiente controlado; uma decisão de produção ainda exige benchmark da topologia real.

## Reproduzir

```powershell
python Lab05/validar.py Lab05/data/oficial/20261203T034145.863062Z --fase reduzida
python Lab05/analisar.py --oficial --coleta Lab05/data/oficial/20261203T034145.863062Z
python -m pytest Lab05/tests -q
streamlit run Lab05/app.py
```
