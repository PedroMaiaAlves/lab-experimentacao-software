# Prompt para gerar os 7 slides

Copie o texto abaixo para a IA que criará a apresentação:

> Crie uma apresentação acadêmica em português do Brasil, com exatamente 7 slides, visual
> limpo e legível, para uma fala de aproximadamente 5 minutos. Tema: “Kafka × RabbitMQ:
> throughput e latência em produção simulada”. Use fundo claro, alto contraste, poucas
> palavras, números grandes e gráficos simples. Não invente dados. Use somente os valores
> abaixo e inclua no rodapé “Lab05 — Engenharia de Software”.
>
> **Slide 1 — Título e descoberta principal.** Título, nomes Diogo, Pedro e Lorran. Destaque:
> “Kafka: 13,4× throughput em 1 KiB; RabbitMQ: menor uso de memória”. Subtítulo: experimento
> controlado com Kafka 4.4.0 e RabbitMQ 4.4.1.
>
> **Slide 2 — Por que importa e pergunta.** Mostre 3,94 bilhões de pulls do RabbitMQ, 774,3
> milhões de pulls nas imagens Kafka monitoradas e adoção do Kafka por mais de 80% da Fortune
> 100. Pergunta: com mesma durabilidade e hardware, qual entrega mais throughput e menor p99,
> e o tamanho da mensagem muda a diferença? Explique que pulls não são usuários únicos.
>
> **Slide 3 — Método.** Diagrama 2 × 2: Kafka/RabbitMQ × 1 KiB/16 KiB. E1 mede throughput na
> saturação; E2 mede p99 sob taxa fixa. Mesmo hardware, Docker, entrega durável, um produtor e
> um consumidor, ordem aleatória, semente 42. Resuma as sete categorias: aplicada,
> explicativa, quantitativa, experimental, transversal, laboratório, validade externa limitada.
>
> **Slide 4 — Coleta e qualidade.** Mostre 120 IDs válidos e 1 falha técnica preservada. E1:
> n=20/célula; E2: n=10/célula. Explique que E2-B2 foi cancelado por prazo, sem estimar,
> duplicar ou apagar observações. Cite imagens Docker congeladas, hashes verificados e correção
> do timestamp do RabbitMQ antes da coleta.
>
> **Slide 5 — Throughput.** Crie barras agrupadas com medianas. 1 KiB: Kafka 143.050,74 msg/s,
> RabbitMQ 10.506,57. 16 KiB: Kafka 9.347,88, RabbitMQ 3.194,72. Mostre razões geométricas e
> IC95%: 13,385 [12,301; 14,513] e 2,818 [2,594; 3,042]. Mensagem-chave: Kafka venceu, mas a
> vantagem caiu com mensagens maiores.
>
> **Slide 6 — Latência e recursos.** Crie barras de p99 mediano: 1 KiB, Kafka 29 ms e RabbitMQ
> 112 ms; 16 KiB, Kafka 30 ms e RabbitMQ 104,5 ms. Destaque p99 geométrica cerca de 89% e 65%
> menor no Kafka. Ao lado, mostre o compromisso: Kafka usa menos CPU por milhão na saturação,
> mas no E2 usa cerca de 5,4× a 7,0× mais GiB-h por milhão.
>
> **Slide 7 — Decisão e limites.** Recomendação: Kafka para throughput e p99 com memória
> disponível; RabbitMQ quando footprint, roteamento e simplicidade operacional pesam mais.
> Limites: nó único em Docker, uma partição/fila, carga absoluta representou só 3,7%/17,1% da
> capacidade Kafka e cerca de 50% da RabbitMQ, E2 com amostra reduzida. Termine com: “Teste a
> topologia real antes da decisão de produção”.
>
> Prefira gráficos a tabelas. Use azul para Kafka e laranja para RabbitMQ em toda a
> apresentação. Não use animações complexas. Deixe espaço para os apresentadores falarem, sem
> parágrafos longos. Inclua notas do apresentador com o roteiro correspondente a cada slide.
