# Checklist final de revisão da análise

Revisor: Diogo. Objetivo: garantir que a análise segue o que foi **pré-registrado**
(`proposta.md`, `metodo.md`, `plano_analise.md` e o protocolo final da #207), sem análises
escolhidas depois de ver os dados.

## Dados de entrada
- [x] Lê só a coleta em `data/oficial/` aprovada por `validar.py --fase reduzida`; nenhum dado de `data/piloto/` ou `data/piloto_g1/` entra no resultado oficial.
- [x] Imagem do OMB no manifesto = `lab05/openmessaging-benchmark:5b1fa709-ts-ms` (latência do RabbitMQ em ms).
- [x] Todas as execuções oficiais vieram da mesma máquina (manifesto).
- [x] Falhas excluídas só por status técnico registrado; nenhuma exclusão por "valor estranho"; repetições conforme a regra da #207.
- [x] O desvio do plano está versionado: E1 n=20/célula, E2 n=10/célula e ausência de E2-B2. Não se declara o G3 completo de 160 IDs.

## Hipóteses pré-registradas
- [x] H1 (throughput, E1) e H2 (latência p99, E2) testadas **em cada tamanho**, bicaudais, α = 0,05.
- [x] A escolha entre Welch sobre log e Mann-Whitney segue a regra do `plano_analise.md` (decidida pela normalidade, não pelo p-valor).
- [x] Correção de Holm sobre as 4 comparações principais (H1 e H2 × 2 tamanhos).
- [x] H3 (interação broker × tamanho) com ANOVA sobre log e permutação, como pré-registrado.
- [x] Nenhuma hipótese nova é apresentada como confirmatória; análises complementares estão identificadas.

## Efeito e incerteza
- [x] Razão geométrica Kafka/RabbitMQ com IC de 95% por bootstrap (semente 42) e δ de Cliff, por célula.
- [x] Interpretação pelo tamanho do efeito, não só pelo p-valor; não rejeitar H0 não significa "iguais".

## Checagens de validade (alimentam a seção 4.2 do `metodo.md`)
- [x] Efeito de ordem testado; efeito de bloco testado no E1 e marcado como indisponível no E2 reduzido.
- [x] Sensibilidade com e sem as execuções repetidas.
- [x] Carga relativa do E2 (taxa ÷ capacidade do E1) reportada por broker.
- [x] CV observado por célula comparado ao usado no cálculo de n (#207).

## Reprodutibilidade
- [x] `python -m pytest Lab05/tests -q` passa na entrega final.
- [x] Resultado regenerado do zero com comando documentado; JSON de saída versionado.
