# Lab05 — Kafka × RabbitMQ: throughput e latência em produção simulada

Experimento controlado que compara dois *message brokers* em operação real, ambos
nas versões mantidas e rodando no ambiente do grupo (Docker, nó único):

- **Apache Kafka 4.4.0**, em modo KRaft;
- **RabbitMQ 4.4.1**, com *quorum queue*.

**Pergunta de pesquisa:** com a mesma garantia de durabilidade e o mesmo hardware, qual
broker entrega mais mensagens por segundo e qual tem menor latência de cauda (p99)? Essa
diferença depende do tamanho da mensagem?

| Documento | Conteúdo | Responsável |
| --- | --- | --- |
| [docs/proposta.md](docs/proposta.md) | Critérios do software, GQM, 7 categorias, hipóteses, design, ameaças e plano de análise | Diogo |
| [docs/metodo.md](docs/metodo.md), `planejar.py`, `experimento/`, `data/plano/` | 7 categorias, design 2×2 randomizado, poder a priori e ameaças (#197) | Diogo |
| [docs/issues_s01.md](docs/issues_s01.md) | Divisão de tarefas e issues da S01 | Diogo |
| `docs/protocolo_coleta.md`, `coletar.py`, `validar.py`, `data/piloto/` | Ambiente, piloto e coleta oficial validada | Pedro |
| `analisar.py`, `docs/plano_analise.md`, `docs/impacto.md` | Descritiva, testes, efeito e impacto | Lorran |

## Resultado final

A coleta oficial `20261203T034145.863062Z` contém **120 IDs válidos** e uma tentativa técnica
falha preservada. O desenho executado tem E1 com n=20 por célula e E2 com n=10 por célula.
O segundo bloco do E2 foi cancelado por prazo e está registrado em
`data/oficial/20261203T034145.863062Z/desvio_protocolo.json`; nenhuma observação foi estimada,
duplicada ou removida por ser extrema.

- No E1, a razão geométrica de throughput Kafka/RabbitMQ foi **13,385×** em 1 KiB e
  **2,818×** em 16 KiB.
- No E2, a razão geométrica do p99 Kafka/RabbitMQ foi **0,107** em 1 KiB e **0,354** em
  16 KiB, equivalente a aproximadamente 89% e 65% menos latência de cauda.
- O Kafka exigiu muito mais memória; o RabbitMQ manteve o menor footprint. A recomendação
  depende desse compromisso e não deve ser extrapolada para clusters multinó.

Os detalhes estão em [docs/resultados.md](docs/resultados.md),
[docs/impacto.md](docs/impacto.md) e [docs/relatorio_final.md](docs/relatorio_final.md).

## Reproduzir a entrega

```powershell
python Lab05/validar.py Lab05/data/oficial/20261203T034145.863062Z --fase reduzida
python Lab05/analisar.py --oficial --coleta Lab05/data/oficial/20261203T034145.863062Z
python -m pytest Lab05/tests -q
streamlit run Lab05/app.py
```

O validador completo continua disponível para uma futura coleta de 160 IDs, mas não é usado
para descrever o desenho reduzido efetivamente executado.

## Divisão (papéis da seção 6 do enunciado)

| Papel | Integrante | GitHub |
| --- | --- | --- |
| A — Planejamento e Método | Diogo | `DiogoBrunoro` |
| B — Instrumentação e Operação | Pedro Maia | `PedroMaiaAlves` |
| C — Análise e Impacto | Lorran | `LorranX` |

Ética: toda a carga roda localmente, em containers do próprio grupo. Não há teste de carga
em sistema de terceiros nem coleta de dados pessoais.
