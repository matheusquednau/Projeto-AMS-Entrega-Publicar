# agent-spec.md — Agente de apoio à decisão para monitoramento de máquinas industriais

**Domínio:** Monitoramento de condição e apoio à decisão operacional de máquinas industriais (com aplicação prevista a secadores).  
**Autor:** Matheus Kruger Quednau · **Última revisão:** 12/11/2026

## 1. PEAS

**Performance:** indicar corretamente se a máquina pode continuar operando, precisa de inspeção ou deve ser encaminhada para manutenção. A métrica primária é o acerto da decisão: decisões iguais ao rótulo de referência / total de casos. Meta inicial: acima de 80%. Na amostra de reserva do D06, o baseline obteve 25/30 = 83,33%; esse resultado é uma linha de base experimental, não uma garantia de desempenho em produção.

**Environment:** chão de fábrica, máquinas industriais, sensores, operadores, equipes de manutenção, supervisores de segurança, ordens de serviço, histórico de falhas e manutenção e normas técnicas/regulamentares aplicáveis.

**Actuators:** consultar dados; classificar risco em baixo, médio ou alto; recomendar continuar, inspecionar ou encaminhar para manutenção; registrar classificação e recomendação em painel; emitir alerta e encaminhar casos ao profissional responsável.

**Sensors:** temperatura, rotação do motor, torque, vibração quando disponível, desgaste, identificação e características da máquina, ordens de serviço e histórico de falhas/manutenção. A disponibilidade das medições pode variar entre máquinas.

**O que mudou e por quê:** a métrica foi operacionalizada como igualdade entre decisão e rótulo em 30 casos, permitindo comparar o resultado do baseline; também foram explicitadas as ações de registro e comunicação.

## 2. O ambiente em sete dimensões

- **Observabilidade parcial:** algumas condições relevantes não são medidas por falta de sensores ou equipamentos; portanto, o agente não dispõe de todas as informações que podem alterar a decisão.
- **Multiagente:** operadores, manutenção e supervisores também atuam sobre a máquina e podem aceitar, rejeitar ou complementar a recomendação.
- **Estocástico:** uma mesma condição observada não garante o mesmo resultado futuro; desgaste, falhas e condições de operação introduzem incerteza.
- **Sequencial:** falhas e manutenções observadas anteriormente influenciam avaliações posteriores.
- **Dinâmico:** temperatura, vibração, desgaste e condição operacional podem mudar enquanto o agente analisa os dados.
- **Contínuo:** temperatura, rotação, torque, vibração e desgaste são variáveis numéricas contínuas, embora as decisões finais sejam categorias discretas.
- **Conhecido:** regras operacionais e normas aplicáveis são conhecidas e podem ser representadas; isso não elimina a incerteza sobre o estado real da máquina.

**O que mudou e por quê:** a classificação foi ajustada para refletir o comportamento físico da máquina. Em especial, o problema é sequencial (o histórico afeta decisões futuras), dinâmico (a máquina muda durante a análise) e contínuo (as leituras são grandezas numéricas).

## 3. Tipo de agente pretendido

Agente baseado em modelo, com estado interno. A observabilidade parcial impede depender apenas da leitura instantânea; o estado interno mantém o histórico recente de falhas e manutenção. A camada de decisão combina regras reativas para condições críticas com consulta ao histórico. Para o subproblema de planejamento da ordem das checagens de conformidade, pode ser utilizado um agente baseado em objetivos com busca.

**O que mudou e por quê:** foi escolhido o agente baseado em modelo porque as condições relevantes não estão integralmente observáveis e o histórico altera a decisão. A busca fica restrita ao planejamento da sequência de checagens, não à monitoração inteira.

## 4. Medida de desempenho

- **Primária — acerto da decisão:** número de decisões iguais ao rótulo de referência dividido pelo total de casos. Conjunto D06: 30 casos de reserva, com 16 `seguir_operando`, 7 `parar_para_manutencao` e 7 `inspecionar_antes_de_operar`. Meta: acima de 80%. Resultado do baseline: 25/30 = 83,33%.
- **Secundária 1 — falso negativo crítico:** quantidade de casos rotulados como `parar_para_manutencao` em que o agente não recomendou parada. Deve ser acompanhado separadamente, pois pode permitir operação em condição perigosa. Valor específico deve ser extraído da matriz de confusão na próxima avaliação.
- **Secundária 2 — excesso de intervenção:** quantidade de casos em que o agente recomenda parar ou inspecionar quando o rótulo indica `seguir_operando`. Deve ser acompanhado para evitar paradas e inspeções desnecessárias. Valor específico deve ser extraído da matriz de confusão na próxima avaliação.

**O que mudou e por quê:** a métrica primária passou a ter fórmula, conjunto e resultado observável. Foram acrescentadas duas métricas secundárias alinhadas aos riscos de falso negativo e excesso de intervenção; seus valores ainda precisam ser calculados em relatório próprio.

## 5. Restrições

- **Latência:** a recomendação deve chegar antes da próxima decisão operacional do operador; o limite numérico em segundos precisa ser validado com a operação.
- **Custo:** deve ser compatível com a consulta recorrente dos dados e com a infraestrutura disponível; o teto financeiro por análise ainda precisa ser definido pelo projeto.
- **Ação proibida:** o agente jamais desliga, interrompe ou bloqueia automaticamente a máquina, mesmo em risco alto. Ele registra a classificação, recomenda e alerta; a decisão e a execução cabem ao profissional qualificado.
- **Qualidade × custo:** priorizar a segurança e evitar falsos negativos críticos. A meta inicial de acerto é superior a 80%, mas nenhuma redução de custo ou latência justifica retirar a confirmação humana de ações operacionais irreversíveis.

**O que mudou e por quê:** foi registrada explicitamente a restrição de não executar parada ou bloqueio autônomo. Os limites numéricos de latência e custo ficaram identificados como pendências de validação, pois não constam dos dados fornecidos.

## 6. Catálogo de ações

| Ação | Entrada | Saída | É reversível? | Risco se errar |
|---|---|---|---|---|
| Consultar sensores | Identificação da máquina e fonte de dados | Temperatura, rotação, torque, vibração e desgaste disponíveis | Sim; somente leitura | Leitura incorreta ou desatualizada pode ocultar condição perigosa |
| Consultar cadastro da máquina | Identificador da máquina | Tipo, modelo, idade e parâmetros de referência | Sim; somente leitura | Cadastro errado pode aplicar limites inadequados |
| Consultar histórico de falhas | Identificador/família da máquina e período | Falhas anteriores registradas | Sim; somente leitura | Histórico incompleto pode gerar classificação incorreta |
| Consultar histórico de manutenção | Identificador da máquina | Serviços, datas e pendências | Sim; somente leitura | Manutenção omitida pode distorcer a avaliação de risco |
| Consultar ordem de serviço | Identificador da máquina/ordem | Serviço solicitado, status e observações | Sim; somente leitura | Ordem incorreta pode associar intervenção à máquina errada |
| Classificar risco | Leituras, cadastro e históricos disponíveis | Nível baixo, médio ou alto e justificativa | Sim; classificação pode ser refeita | Falso negativo pode permitir operação insegura |
| Registrar recomendação | Identificação, classificação, evidências e recomendação | Registro auditável em painel | Parcialmente; correção mantém histórico | Registro errado pode orientar decisões futuras e prejudicar auditoria |
| Emitir alerta/escalar | Máquina, nível de risco, destinatário e evidências | Notificação ao operador/supervisor | Não totalmente; alerta enviado não pode ser recolhido | Alerta omitido atrasa resposta; alerta indevido gera fadiga e interrupções |

**Execução:** consultas, classificação, registro e emissão de alertas podem ser executados pelo agente. A avaliação da recomendação e qualquer intervenção física são humanas.

**O que mudou e por quê:** o catálogo passou a incluir leitura, escrita e comunicação, com riscos concretos e reversibilidade. A execução de ações físicas foi excluída do alcance autônomo.

## 7. Formulação por busca

**Subproblema:** planejar a sequência de checagens de conformidade e resolução das pendências técnicas.

1. **Estado inicial:** tupla `(itens_verificados, pendencias_abertas) = ((), ())`, isto é, nenhum item verificado e nenhuma pendência aberta.
2. **Ações:** `verificar:<item>` para cada item ainda não verificado; `resolver:<pendência>` para cada pendência aberta.
3. **Modelo de transição:** verificar um item o adiciona ao conjunto de verificados e abre as pendências associadas a esse item; resolver uma pendência a remove da lista de pendências abertas.
4. **Teste de objetivo:** todos os itens do roteiro foram verificados e não existe pendência aberta.
5. **Custo de caminho:** esforço de cada verificação ou resolução. Quando há pendências abertas, verificar outro item tem custo multiplicado pelo fator de retrabalho (padrão 2,0).

**O que mudou e por quê:** a formulação descreve o subproblema de conformidade presente no código do laboratório: estado representa a situação atual, ações verificam ou resolvem, objetivo exige roteiro completo e pendências zeradas, e custo representa esforço/retrabalho.
