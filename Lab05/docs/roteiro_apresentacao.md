# Roteiro de apresentação — aproximadamente 5 minutos

Todos devem conhecer o método, os resultados e as limitações, pois qualquer integrante pode
ser questionado sobre qualquer parte.

## Diogo — slides 1 a 3 — 1 min 35 s

**Slide 1 — 20 s**

“Nós comparamos Kafka 4.4.0 e RabbitMQ 4.4.1 funcionando sob a mesma carga. O resultado
principal foi que o Kafka teve até 13,4 vezes o throughput, enquanto o RabbitMQ usou muito
menos memória. Então não existe uma escolha universal: há um compromisso mensurável.”

**Slide 2 — 30 s**

“Essa decisão tem impacto real. As imagens monitoradas acumulam centenas de milhões ou
bilhões de pulls, e o Kafka informa adoção por mais de 80% da Fortune 100. Nossa pergunta foi:
com a mesma durabilidade e o mesmo hardware, qual broker entrega mais mensagens por segundo,
qual tem menor p99, e o tamanho da mensagem muda essa diferença?”

**Slide 3 — 45 s**

“Fizemos um experimento quantitativo e controlado. Cruzamos dois brokers com mensagens de 1 e
16 KiB. No E1 medimos throughput na saturação; no E2 medimos latência p99 sob uma taxa fixa.
Fixamos hardware, Docker, durabilidade, produtores e consumidores, e aleatorizamos a ordem.
Aplicamos GQM, hipóteses, correção de Holm, intervalos por bootstrap e tamanho de efeito. É
uma pesquisa aplicada e explicativa, forte para este ambiente de laboratório, mas limitada
para generalizar a clusters reais.”

## Pedro — slide 4 — 55 s

“A coleta terminou com 120 IDs válidos: 80 no E1 e 40 no E2. Uma tentativa falhou por timeout
técnico, foi preservada e repetida com sucesso. O E1 teve 20 medições por célula; o E2 teve
10. Como o tempo de execução se tornou inviável, cancelamos o segundo bloco do E2 e registramos
o desvio. Não copiamos resultados do E1, porque throughput e p99 medem coisas diferentes, e
não estimamos medições ausentes. Também congelamos as imagens por hash, usamos uma única
máquina e corrigimos antes da coleta o timestamp do RabbitMQ, que no piloto tinha resolução
de segundos. O validador conferiu IDs, hashes e integridade do desenho executado.”

## Lorran — slides 5 e 6 — 1 min 35 s

**Slide 5 — 45 s**

“No throughput, o Kafka teve mediana de 143 mil mensagens por segundo em 1 KiB, contra 10,5
mil do RabbitMQ. Em 16 KiB foram 9,3 mil contra 3,2 mil. As razões geométricas foram 13,385 e
2,818, com intervalos que não incluem 1 e efeitos grandes. Portanto, o Kafka venceu nos dois
tamanhos, mas sua vantagem caiu quando as mensagens ficaram maiores.”

**Slide 6 — 50 s**

“Na latência p99, as medianas foram 29 contra 112 milissegundos em 1 KiB e 30 contra 104,5 em
16 KiB. A p99 geométrica do Kafka foi aproximadamente 89% e 65% menor. Em recursos aparece o
compromisso: na saturação o Kafka precisou de menos CPU por milhão de mensagens, mas seu uso
de memória foi muito maior. No E2, consumiu entre 5,4 e 7 vezes mais GiB-h por milhão.”

## Fechamento compartilhado — slide 7 — 55 s

**Diogo — 20 s:** “Para sistemas limitados por volume ou p99, nossos dados favorecem Kafka,
desde que haja memória. RabbitMQ continua relevante quando footprint, roteamento e operação
pesam mais.”

**Pedro — 20 s:** “Os números são de um nó único em Docker, com um produtor, um consumidor e
uma partição ou fila. O E2 reduzido também impede estimar efeito de bloco, então não devemos
transformar esses valores em capacidade de produção.”

**Lorran — 15 s:** “O estudo mostrou uma direção clara neste ambiente, mas a recomendação
final é executar o mesmo benchmark na topologia real da empresa antes de decidir.”

## Respostas curtas para perguntas prováveis

- **Por que não usar E1 para completar E2?** E1 mede throughput na saturação; E2 mede p99 sob
  taxa fixa. Copiar ou estimar confundiria construtos e criaria dados fictícios.
- **O resultado é estatisticamente significativo?** Sim nas quatro comparações principais
  após Holm. A interação de tamanho no E2 ficou inconclusiva, p=0,0794.
- **Por que o Kafka teve menor p99?** A mesma carga absoluta representou 3,7% e 17,1% da
  capacidade Kafka, contra cerca de 50% da RabbitMQ; o Kafka tinha mais folga.
- **Qual escolher?** Kafka para capacidade e p99 neste padrão; RabbitMQ quando memória e suas
  funções de roteamento ou operação forem prioritárias. Sempre validar na topologia real.
