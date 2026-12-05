# Protocolo de avaliação do projeto — AMS

**Projeto:** AMS — Assistente de Manutenção Segura · **Autor:** Matheus Kruger Quednau

Este documento define como o projeto será avaliado. Os resultados quantitativos aqui registrados referem-se ao experimento D3/AO1 com as variantes de regra A e B no conjunto oficial didático C01–C60; não representam validação em produção.

## 1. Métrica primária

A métrica primária é o **acerto da decisão (acurácia)**. Para cada caso, compara-se a decisão emitida pela variante com o rótulo `acao_correta`. A métrica é:

`acurácia = número de decisões iguais ao rótulo / total de casos avaliados`.

O conjunto atual contém 60 casos (`data/casos/casos-ams-60.csv`), em ordem cronológica. A meta inicial declarada no `agent-spec.md` da D2 é superior a 80%. No experimento atual, a variante A acertou 47/60 (78,33%) e a variante B acertou 51/60 (85,00%). O resultado de B supera a meta pontual, mas a comparação pareada não demonstra uma melhoria estatisticamente consistente.

## 2. Métricas secundárias

- **Custo por caso:** na comparação D3 entre A e B, as funções são regras Python locais e não fazem chamadas ao Gemini ou a ferramentas pagas. Portanto, o custo de API/modelo dessa avaliação é **US$ 0,00 por caso**; esse valor não inclui energia, hardware ou custo de desenvolvimento. Para o cliente Gemini integrado (`src/ams/llm.py`), a definição operacional é `custo_usd` registrado por ordem a partir dos tokens de entrada e saída reportados pelo provedor; o custo médio por caso é a soma de `custo_usd` dividida pelo número de ordens avaliadas com resposta válida. O código guarda tokens, custo e tentativas em `data/logs/ams.jsonl`. Esse log não estava presente no pacote analisado, portanto o custo empírico do fluxo Gemini online ainda não foi apurado nesta entrega. A fórmula e os preços de referência usados pelo código estão documentados no próprio `src/ams/llm.py` e devem ser revistos antes de uso financeiro real.
- **Latência p50/p95:** para a comparação D3, mede-se o tempo de execução de cada chamada às funções locais `variante_a` e `variante_b`, usando `time.perf_counter_ns`, em 100 passagens pelo conjunto cronológico (6.000 invocações por variante). No ambiente de execução usado para gerar o notebook (Linux x86_64, Python 3.13.5), foram obtidos: A — p50 = 0,000767 ms e p95 = 0,001174 ms; B — p50 = 0,000814 ms e p95 = 0,001233 ms. São tempos do núcleo local de decisão, não da chamada Gemini ponta a ponta, e variam conforme máquina e ambiente. Para o fluxo Gemini online, a latência por ordem é a propriedade `latencia_ms` registrada em `data/logs/ams.jsonl`; sem esse log não se declara um p50/p95 online. A média pode ser enganosa porque pausas, retentativas e caudas longas elevam a média; p50 descreve o caso típico e p95 descreve a parcela lenta.
- **Qualidade específica do domínio — falso negativo crítico:** quantidade de casos cujo rótulo é `parar_para_manutencao`, mas a variante não recomenda parada, dividida pelo total de casos rotulados como parada. No conjunto atual, A teve 0/14 e B teve 2/14. Como indicadores complementares, ambas liberaram 4/20 casos em que `falhou_depois = 1`; A recomendou 20 paradas, das quais 6 foram desnecessárias (6/20), enquanto B recomendou 12 paradas e nenhuma foi desnecessária (0/12). Esses resultados mostram a troca entre reduzir paradas desnecessárias e não perder casos que exigem parada.

## 3. Unidade experimental e não determinismo — SEÇÃO OBRIGATÓRIA

- **Unidade experimental:** uma ordem/situação de manutenção identificada por `id_caso`, com data, família de máquina, idade, temperatura, vibração, horas desde a manutenção, ação correta e desfecho posterior. O caso de teste é a unidade contada no teste estatístico.
- **Repetições e não determinismo:** cada variante é executada uma vez por caso, na mesma ordem cronológica. As regras A/B são determinísticas e não chamam o LLM; não há temperatura de geração aplicável. Se futuramente houver múltiplas execuções estocásticas por caso, as decisões serão combinadas por maioria (empate contado como erro, regra conservadora) antes do teste. A semente `20260901` é usada no bootstrap, não na decisão determinística.
- **Prevenção de pseudorreplicação:** o conjunto contém 60 unidades experimentais, não 6.000. As 6.000 invocações usadas para medir latência são repetições de temporização e não aumentam o n da comparação de acurácia. Não serão contadas como observações independentes.

A execução das regras usa o estado interno da frota, que acumula falhas por família em uma janela de sete dias. Consequentemente, casos da mesma família próximos no tempo podem depender do histórico anterior; a ordem cronológica é preservada e essa dependência limita a interpretação de independência estrita. O cliente Gemini separado configura temperatura 0, mas suas respostas não são o objeto da comparação A/B aqui.

## 4. Conjunto de avaliação

O conjunto atual é `data/casos/casos-ams-60.csv`, com 60 registros C01–C60, de 02/03/2026 a 10/04/2026. A procedência está descrita em `D3/D3-E2/gabarito-AMS/FONTE-AMPLIACAO.md`: C01–C30 são cópia sem alteração da reserva da D2; C31–C60 foram criados pela coordenação do curso para a ampliação didática. A fonte informa que a reserva também é inventada para fins didáticos e que nenhuma linha veio de base pública ou de dado real de empresa. Os rótulos de decisão estão na coluna `acao_correta`; o desfecho posterior está em `falhou_depois`. `acertos.csv` tem as duas variantes sobre os mesmos 60 casos, uma linha por caso e valores 0/1.

**Conjunto de espera:** não há um arquivo de espera independente neste pacote. Não será feita uma divisão retrospectiva de C01–C60, pois todos esses casos já foram usados na comparação. Na D7, deve ser criado um conjunto novo e congelado (`data/casos/espera-d7.csv`), de casos não utilizados para ajustar regras ou prompts, idealmente de período posterior e/ou dados reais autorizados. A escolha da variante deve ser registrada antes de abrir esse conjunto. Até essa criação, os resultados atuais não devem ser apresentados como validação fora da amostra.

## 5. Procedimento de comparação

A comparação é **pareada**: A e B são executadas sobre os mesmos casos, na mesma ordem. Para a tabela 2×2 de acertos, usa-se o teste binomial exato sobre os pares discordantes quando há menos de 25; acima desse limite, o kit seleciona a aproximação qui-quadrado de McNemar. O nível de significância é 5%, bilateral. O tamanho de efeito é a diferença de acurácia B − A, em pontos percentuais. O intervalo de confiança de 95% da diferença é calculado por bootstrap com 10.000 reamostragens e semente `20260901`.

No conjunto atual, 45 casos foram acertados por ambas, 2 apenas por A, 6 apenas por B e 7 errados por ambas. Houve 8 pares discordantes; o teste selecionado foi `binomial_exato`, com p = 0,2891. A diferença observada foi +6,67 pontos percentuais e o IC 95% da diferença foi [−1,67; +16,67] pontos percentuais.

## 6. Tamanho de amostra necessário

A melhoria mínima de interesse adotada para o cálculo é +5 pontos percentuais sobre a taxa-base da variante A, 47/60 = 78,33%. Usando `comum/amostra.py`, poder de 80%, significância bilateral de 5% e correlação pareada assumida de 0,70, são necessários **300 casos pareados**. No desenho independente, são necessários **972 casos por versão**, totalizando 1.944 avaliações. Com os 60 casos atuais, o poder estimado para detectar +5 pontos no desenho pareado é 23,56%.

A correlação 0,70 é uma premissa do dimensionamento do kit, não uma estimativa empírica definitiva. A implicação é que a amostra atual tem pouco poder para confirmar ganhos pequenos; não rejeitar a hipótese nula não demonstra que A e B sejam iguais.

## 7. Critério de decisão

Uma variante nova só substitui a atual quando: (a) a diferença pareada favorece a nova versão; (b) o IC 95% da diferença fica inteiramente acima de zero e o teste bilateral tem p < 0,05; e (c) as métricas de segurança não se deterioram, especialmente o falso negativo crítico. Custo e latência também precisam permanecer dentro dos limites operacionais que forem validados com a equipe.

**Conclusão da comparação atual:** a variante `faixa_de_atencao` teve 4 acertos a mais que `linha_de_base` (51/60 contra 47/60), diferença de +6,67 pontos percentuais, com IC 95% [−1,67; +16,67] por bootstrap, sobre 60 casos didáticos pareados C01–C60; o teste binomial exato teve p = 0,2891. O intervalo inclui zero e B teve 2 falsos negativos críticos em 14 casos, contra 0 de A. Portanto, esta amostra não permite afirmar melhoria consistente e **não se recomenda substituir A por B** com a evidência atual.

## 8. Riscos de medição conhecidos

- **Amostra didática e construída:** a fonte do conjunto declara que os casos são inventados para fins de ensino. As estimativas não representam prevalência ou desempenho real de uma fábrica.
- **Calibração da variante no conjunto:** a própria fonte da ampliação declara que os casos novos foram calibrados para reproduzir padrões em que a faixa de atenção ganha e perde. Isso pode tornar a comparação favorável a características conhecidas do conjunto; a D7 deve usar casos novos congelados.
- **Tamanho/poder:** 60 casos têm poder estimado de apenas 23,56% para +5 pontos; não interpretar p > 0,05 como igualdade.
- **Dependência temporal:** o estado interno acumula falhas recentes por família, portanto a ordem e a proximidade temporal dos casos afetam decisões seguintes. A ordem cronológica é mantida e a possível dependência deve ser considerada ao ampliar o conjunto.
- **Pseudorreplicação:** repetições de temporização não entram como novos casos no teste de qualidade; n da comparação continua 60.
- **Métricas de segurança:** acurácia agrega erros com gravidades diferentes. Falsos negativos críticos e falhas liberadas devem permanecer explícitos, mesmo quando a acurácia aumenta.
- **Latência/custo do LLM:** o ZIP não continha `data/logs/ams.jsonl`; por isso não há medição online do Gemini nesta auditoria. O código calcula `custo_usd` e `latencia_ms`, mas o log precisa ser preservado para análise. O registro atual de custo usa metadados da resposta final; tentativas anteriores podem não estar integralmente refletidas no token total, devendo isso ser verificado antes de auditoria financeira.
- **Latência por média:** p50/p95 são reportados; valores raros e longos (por exemplo, retentativas de rede) podem ser mascarados pela média.
- **Rótulo e generalização:** o arquivo apresenta rótulos fornecidos no material didático; não há evidência no pacote de uma segunda avaliação independente por especialista de fábrica. Uma validação de campo deve prever revisão dos rótulos.
