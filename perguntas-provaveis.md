# Perguntas prováveis e sugestões de resposta

Apresentação de Maggauer e Fina (2025), *Monte Carlo simulation-based economic risk assessment in energy communities*. Avaliação Financeira de Projetos, Prof. Cleiton Martins Duarte Silva, 11/11/2026.

## 1. Se o VPL médio é positivo nos quatro casos, por que se preocupar com risco?

Porque a média esconde a dispersão. No investimento direto no local 1, o VPL médio é de 20.800 €, mas em 32,4% dos cenários simulados o projeto dá prejuízo, e nos 10% piores a perda média é de 34.500 € (cVaR 90%). Para uma comunidade de habitação social, que não tem folga de caixa, uma chance em três de perder dinheiro pesa na decisão tanto quanto o retorno médio. É exatamente o ponto do artigo: o cálculo determinístico acerta o centro da distribuição, mas não mostra a cauda.

## 2. A contratação é sempre a melhor opção?

Não. Segundo as autoras, ela só é melhor se a margem do contratado for baixa. Como não há dado público sobre essas margens, elas supuseram 5% e depois variaram o valor (seção 4.3 e Tabela 8). Pela probabilidade de prejuízo, a contratação continua menos arriscada até 6,7% no local 1 e 5,3% no local 2. Pelo VPL médio, continua mais rentável até 7,6% e 7,7%. Pelo VaR, até 5,6% nos dois locais. Juntando os critérios, a margem deve ficar em até 5,6% no local 1 e 5,3% no local 2, e por isso a recomendação delas é negociar a margem.

## 3. Por que o local 2 tem mais lucro e menos risco?

Porque gera mais energia solar por quilowatt-pico e tem maior autossuficiência. A comunidade compra menos energia da rede e vende mais excedente, o que aumenta a receita. As autoras concluem que, em locais com mais irradiação, as duas formas de financiar ficam mais rentáveis e menos arriscadas.

## 4. Qual a diferença entre VaR e cVaR?

O VaR a 90% é o valor que separa os 10% piores cenários; ele diz onde a cauda começa, mas não quão ruim ela é. O cVaR a 90% é a média desses 10% piores cenários, ou seja, quanto se perde em média quando as coisas dão errado. No artigo, o UC 1.2 tem VaR positivo (30.100 €), mas cVaR negativo (−22.800 €): olhando só o VaR, pareceria não haver perda na cauda.

## Se perguntarem algo mais técnico

- **Por que 100 mil rodadas?** As autoras dizem que o modelo é simples e o custo computacional é baixo.
- **Os parâmetros são independentes?** Sim, por suposição, porque não havia dados sobre dependência e os casos são pequenos. As autoras reconhecem a limitação e sugerem cópulas ou distribuições multivariadas para trabalhos futuros.
- **Por que não comparar só com a análise de sensibilidade?** Segundo as autoras, ela mostra que o VPL pode ficar negativo, mas não com que probabilidade, nem o efeito conjunto dos parâmetros.
