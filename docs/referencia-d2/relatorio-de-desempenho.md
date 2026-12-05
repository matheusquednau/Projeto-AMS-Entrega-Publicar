# Relatório de desempenho da linha de base

**Projeto:** Agente de apoio à decisão para monitoramento de máquinas industriais (secador como domínio de aplicação)  
**Data da medição:** 12/11/2026  
**Conjunto:** `casos-de-reserva.csv`, fornecido no pacote D2-06.

## 1. A métrica primária

A métrica primária é o **acerto da decisão (acurácia)**: número de casos em que a decisão produzida pelo agente é igual à ação correta rotulada, dividido pelo total de casos avaliados.

Fórmula: `acertos / total de casos`.

## 2. O valor

**25/30 = 0,8333 = 83,33% de acerto.**

Saída da execução de `python medir.py`:

```text
Métrica primária: acerto da decisão (casos com decisão igual à rotulada, sobre o total)
Valor: 25/30 = 0.8333
Conjunto: casos-de-reserva.csv — 30 casos rotulados
Distribuição: seguir_operando=16; parar_para_manutencao=7; inspecionar_antes_de_operar=7
Onde erra:
  C07: decidiu seguir_operando, correto era inspecionar_antes_de_operar
  C08: decidiu seguir_operando, correto era inspecionar_antes_de_operar
  C10: decidiu inspecionar_antes_de_operar, correto era seguir_operando
  C11: decidiu parar_para_manutencao, correto era inspecionar_antes_de_operar
  C22: decidiu parar_para_manutencao, correto era inspecionar_antes_de_operar
```

## 3. O conjunto

Foi utilizado o conjunto de reserva do Laboratório D2-06, com 30 casos rotulados, datados de 02/03/2026 a 20/03/2026. A distribuição é: 16 casos `seguir_operando`, 7 casos `parar_para_manutencao` e 7 casos `inspecionar_antes_de_operar`. O uso da reserva está declarado explicitamente.

## 4. Onde o agente erra

Os cinco erros são C07, C08, C10, C11 e C22. Nos casos C07 e C08, o agente não recomenda inspeção, embora o rótulo indique essa necessidade. No C10, ocorre o excesso de cautela: o agente recomenda inspeção quando a decisão rotulada é continuar operando. Já nos casos C11 e C22, o agente recomenda parar a máquina, enquanto o rótulo indica inspeção antes de operar.

O padrão mostra os limites de regras fixas baseadas em leituras instantâneas e contagem de falhas recentes por família. A regra reativa pode não captar falhas intermitentes que não aparecem nos valores de vibração e temperatura disponíveis; por outro lado, o histórico agregado pode levar a uma recomendação excessivamente cautelosa. A linha de base é útil porque torna esses erros explícitos e mensuráveis, mas não substitui a avaliação técnica humana.

## 5. Tabela comparativa de busca (D04 e D05)

| Busca | Custo | Ações | Nós expandidos | Nós gerados | Prof. máx. | Segundos |
|---|---:|---:|---:|---:|---:|---:|
| largura | 44 | 14 | 20729 | 20736 | 14 | 0,0946 |
| custo_uniforme | 30 | 14 | 20723 | 20736 | 14 | 0,1295 |
| profundidade_limitada(limite=32) | 44 | 14 | 15 | 14 | 14 | 0,0001 |
| aprofundamento_interativo(limite=32) | 44 | 14 | 27231 | 134798 | 14 | 0,4262 |
| gulosa[admissivel] | 45 | 19 | 20 | 120 | 19 | 0,0008 |
| a_estrela[admissivel] | 45 | 19 | 592641 | 779520 | 19 | 8,2902 |
| gulosa[inadmissivel] | 45 | 19 | 20 | 120 | 19 | 0,0009 |
| a_estrela[inadmissivel] | 45 | 19 | 542 | 1233 | 19 | 0,0084 |

**Resposta à pergunta do item 4:** com os resultados registrados, não é possível afirmar que o A* admissível manteve o custo ótimo e expandiu menos nós que a busca de custo uniforme. Os resultados do D04 e do D05 não representam a mesma instância: no D04 foram registradas 14 ações, enquanto no D05 foram 19 ações; os custos encontrados também foram diferentes (30 no custo uniforme e 45 no A* admissível). Portanto, a comparação direta não permite concluir perda de otimalidade nem superioridade em expansão de nós. Para responder experimentalmente, seria necessário executar custo uniforme e A* admissível sobre a mesma formulação, com os mesmos estados, ações e custos.

No D05, o A* admissível expandiu 592.641 nós e levou 8,2902 s, enquanto o A* com heurística inadmissível expandiu 542 nós e levou 0,0084 s. Ambos encontraram custo 45 nesta execução. Isso mostra que a heurística inadmissível foi muito mais econômica neste caso específico, mas não oferece a mesma garantia geral de otimalidade. A busca em profundidade limitada também deve ser lida com ressalva: seu número baixo de nós expandidos decorre da estratégia e do limite, não significa necessariamente que seja a melhor solução em custo.
