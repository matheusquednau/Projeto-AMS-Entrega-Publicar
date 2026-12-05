# Correlação e causalidade — AMS

**Conjunto analisado:** `data/casos/casos-ams-60.csv` (C01–C60)  
**Variáveis examinadas:** `temperatura_c` e `vibracao_mm_s`  
**Método:** correlação de Spearman, adequada para avaliar associação monotônica sem exigir relação linear.

## Associação observada

Na amostra de 60 casos, a correlação entre temperatura e vibração foi positiva:

- **Spearman ρ = 0,617**;
- **n = 60**;
- **p-valor descritivo = 1,49 × 10⁻⁷**.

Isso indica que, neste conjunto, casos com temperaturas mais altas tendem também a apresentar vibrações mais altas. A análise por família de máquina não é uniforme: a associação foi positiva em PRENSA (ρ = 0,666), ROBOT (ρ = 0,527) e TORNO (ρ = 0,774), mas negativa e fraca em COMPRESSOR (ρ = −0,232). Os subgrupos são pequenos (14 a 16 casos), portanto esses coeficientes por família devem ser lidos como exploratórios.

## Duas explicações não causais plausíveis

1. **Confundimento pela família de máquina e pelo regime de operação.** Tipos de equipamento e níveis de carga podem influenciar simultaneamente a temperatura e a vibração. Assim, as duas variáveis podem subir juntas porque respondem a uma condição operacional comum, sem que o aumento de temperatura seja necessariamente a causa do aumento de vibração. A variação dos coeficientes entre famílias reforça a necessidade de considerar esse possível confundidor.

2. **Construção e seleção didática da amostra.** A fonte `D3/D3-E2/gabarito-AMS/FONTE-AMPLIACAO.md` informa que o conjunto foi montado para fins didáticos: C01–C30 vêm da reserva da D2 e C31–C60 foram criados pela coordenação para reproduzir padrões escolhidos. Portanto, a associação pode refletir como os cenários foram construídos e selecionados, e não uma relação causal estável observada em uma fábrica.

## O que não se pode concluir

A correlação não demonstra que temperatura cause vibração, nem que uma variável possa substituir a outra na decisão operacional. Também não é legítimo generalizar o coeficiente para máquinas reais: a própria fonte classifica os casos como inventados para fins didáticos, e não como registros de uma empresa. Para investigar causalidade seriam necessários dados reais, desenho de coleta adequado, controle de confundidores e conhecimento do processo físico. Nesta entrega, a conclusão é apenas descritiva: **temperatura e vibração apresentam associação positiva no conjunto didático C01–C60**.
