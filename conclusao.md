# Conclusão — meu agente melhorou? (Laboratório 06)

Conjunto: D3\D3-E4\gabarito-AMS\acertos.csv · 60 casos pareados · semente 20260901

Os números que a frase precisa (slide 10 do D3-E4), já medidos:

- tabela (slide 8): ambos acertam 45; só linha_de_base 2; só faixa_de_atencao 6; ambos erram 7
- pares discordantes: 8 (6 favoráveis a faixa_de_atencao, 2 favoráveis a linha_de_base)
- teste pareado: binomial_exato (p = 0.2891) — escolhido porque 8 < 25 discordantes
- diferença observada: faixa_de_atencao +6.67 pontos percentuais sobre linha_de_base
- intervalo da diferença, 95%: [-1.67; +16.67] pontos
- desfecho (slide 9): O INTERVALO INCLUI O ZERO — os dados são compatíveis com não haver diferença: não trocar de versão; decidir se vale ampliar o conjunto. (incluir o zero NÃO prova que as versões são iguais — com esta amostra, não se distingue.)

## A frase de conclusão defensável (slide 10)

As quatro peças: (1) a diferença observada, com a unidade; (2) o
intervalo, com o nível; (3) sobre quantos casos, e como obtidos;
(4) o que isso permite ou não permite decidir. O formato está no
slide 11. Escreva a SUA frase, com os números acima:

R: A variante faixa_de_atencao apresentou uma diferença observada de +6,67 pontos percentuais em relação à linha_de_base, nos 60 casos pareados do arquivo acertos.csv. O intervalo de 95% da diferença, calculado por reamostragem com semente 20260901, foi de −1,67 a +16,67 pontos percentuais. Como o intervalo inclui zero, esta amostra não permite concluir que a variante faixa_de_atencao tenha melhorado de forma consistente. Portanto, não se recomenda trocar de versão com base nesses resultados; pode-se ampliar o conjunto de casos para obter mais evidências.
