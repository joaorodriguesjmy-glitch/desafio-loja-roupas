[README.md](https://github.com/user-attachments/files/35484726/README.md)
# Análise Exploratória de Dados: Loja de Roupas Online

## Integrantes da Equipe
- João Marcos Rodrigues Coelho
- Alexandre Ferreira De Oliveira
- Marcos Do Amaral Moreira

## 1. A Base Escolhida
Utilizamos a base `loja_roupas_online.xlsx` (com 428 linhas e 8 colunas na versão original, guardada sem alterações na pasta `dados/`). A base reúne registros de pedidos de uma loja de roupas online no período de agosto a outubro de 2026, com informações de data, canal de venda, cidade, uso de cupom, quantidade de itens, valor total e avaliação do cliente.

Escolhemos essa base porque ela simula um cenário prático de e-commerce e traz problemas propositais de qualidade de dados (duplicatas, erros de codificação, formatos mistos de data, variações de escrita e valores extremos), permitindo aplicar limpeza, estatística descritiva e teste de hipótese de forma concreta.

## 2. As Perguntas Investigadas
1. **Qual canal de venda (Instagram, Site ou WhatsApp) gera maior faturamento e volume de pedidos?**
   Essa pergunta importa para orientar onde investir mais esforço de divulgação, estoque e atendimento, além de mostrar se há canais com menor volume mas maior ticket médio.
2. **Como o volume de pedidos e o valor gasto se comportam entre as cidades atendidas?**
   Essa pergunta ajuda a entender a concentração da demanda por município e a identificar regiões com maior potencial de compra, apoiando decisões de logística, frete e campanhas locais.
3. **Clientes que usam cupom de desconto gastam mais por pedido (`valor_total`) do que clientes que não usam cupom?**
   Essa pergunta é essencial para avaliar o efeito comercial dos cupons: saber se eles estimulam compras de maior valor ou se apenas concedem desconto em pedidos que já aconteceriam.

## 3. Preparação dos Dados
Na etapa de limpeza em Python, mantivemos a planilha original intacta na pasta `dados/` e aplicamos os seguintes tratamentos:
- Correção de caracteres com problema de codificação (texto UTF-8 lido como Latin-1, como acentos e cedilhas).
- Remoção de 8 linhas duplicadas, resultando em 420 pedidos únicos.
- Padronização de categorias escritas de formas diferentes em `canal` (`Instagram`, `Site`, `WhatsApp`), `cidade` (`São Luís`, `São José de Ribamar`, `Paço do Lumiar`, `Raposa`) e `usou_cupom` (`Sim`, `Não`).
- Correção de datas invertidas pelo Excel e conversão de toda a coluna `data_pedido` para o tipo data.
- Remoção de 2 valores extremos em `valor_total` (R$ 29.085,00 e R$ 4.457,00), deixando 418 pedidos válidos para a análise.
- Manutenção dos valores ausentes em `avaliacao` (40 registros sem nota na base limpa), já que nem todo cliente avalia o pedido e remover essas linhas reduziria a amostra das demais análises.

## 4. Análise e Estatística Descritiva
As análises foram feitas em Python usando `pandas` (com filtros e agrupamentos por `canal`, `cidade` e `usou_cupom`), `matplotlib` e `seaborn` para os gráficos, e `scipy.stats` para os testes estatísticos.

- **Por canal:** O **Instagram** lidera em quantidade de pedidos (180) e faturamento total (R$ 31.009,08), com ticket médio de R$ 172,27, mediana de R$ 166,34, desvio padrão de R$ 94,78 e média de 2,99 itens. O **Site** vem em seguida com 149 pedidos e faturamento de R$ 25.508,99 (ticket médio de R$ 171,20, mediana de R$ 151,81, desvio padrão de R$ 98,17 e 2,97 itens médios). O **WhatsApp** tem menor volume (89 pedidos e R$ 16.949,25 de faturamento), mas alcança o maior ticket médio (R$ 190,44), a maior mediana (R$ 192,86) e a maior média de itens por pedido (3,28), com desvio padrão de R$ 91,04.
- **Por cidade:** **São Luís** concentra a maior parte das vendas, com 257 pedidos e R$ 44.539,22 de faturamento (ticket médio de R$ 173,30, mediana de R$ 164,92, desvio padrão de R$ 92,70, mínimo de R$ 27,82 e máximo de R$ 407,27). **São José de Ribamar** soma 87 pedidos e R$ 15.609,40 (ticket médio de R$ 179,42, mediana de R$ 155,18, desvio padrão de R$ 107,13, variando de R$ 20,71 a R$ 577,03). **Paço do Lumiar** registra 55 pedidos e R$ 10.258,48, mas apresenta o maior ticket médio (R$ 186,52) e mediana (R$ 185,17), com desvio padrão de R$ 94,73 (de R$ 46,05 a R$ 389,71). **Raposa** tem 19 pedidos e R$ 3.060,22 (ticket médio de R$ 161,06, mediana de R$ 165,90, desvio padrão de R$ 75,81, de R$ 40,33 a R$ 355,48).
- **Por uso de cupom:** Pedidos com cupom (`Sim`, n = 136) tiveram média de R$ 192,29, mediana de R$ 180,21, desvio padrão de R$ 104,66 e intervalo interquartil (IQR) de R$ 162,23. Pedidos sem cupom (`Não`, n = 282) tiveram média de R$ 167,79, mediana de R$ 164,29, desvio padrão de R$ 89,57 e IQR de R$ 130,19.

Os gráficos reforçam esses padrões: o gráfico de barras de faturamento evidencia a liderança do Instagram e do Site em receita bruta, o gráfico de ticket médio por cidade mostra valores médios próximos entre os municípios com destaque para Paço do Lumiar, e o boxplot por uso de cupom aponta mediana e quartis superiores um pouco mais altos quando há cupom, com dispersão relevante nos dois grupos.

## 5. Teste de Hipótese
Comparamos o valor total do pedido (`valor_total`) entre clientes que usaram cupom (`Sim`) e os que não usaram (`Não`):
- **Hipótese nula ($H_0$):** Não há diferença no valor gasto por pedido entre os grupos com cupom e sem cupom.
- **Hipótese alternativa ($H_1$):** Há diferença no valor gasto por pedido entre os grupos com cupom e sem cupom.

Como as distribuições de `valor_total` apresentam assimetria (teste de Shapiro-Wilk com $p < 0,001$ em ambos os grupos), calculamos tanto o **teste t de Welch** (estatística $t = 2,3466$, **valor-p = 0,0198**) quanto o **teste de Mann-Whitney U** (estatística $U = 21639,0$, **valor-p = 0,0333**).

Considerando o nível de significância de $5\%$ ($\alpha = 0,05$), ambos os valores-p são menores que $0,05$. Isso significa que rejeitamos a hipótese nula: a diferença observada entre os grupos tem baixa probabilidade de ser apenas acaso amostral, indicando que pedidos com cupom tendem a ter valor total maior.

## 6. Conclusões e Limitações
Os dados mostram que o Instagram e o Site sustentam a maior parte do volume e do faturamento da loja, enquanto o WhatsApp se destaca por pedidos maiores em valor médio e quantidade de itens. Entre as cidades, São Luís domina o volume total, e Paço do Lumiar apresenta ticket médio elevado. Além disso, o uso de cupom está associado a pedidos de maior valor total.

Entre as limitações da análise estão o recorte de apenas três meses (agosto a outubro de 2026), a ausência de dados sobre o valor ou percentual exato de desconto de cada cupom e os 40 registros sem avaliação. Também vale lembrar que significância estatística não garante causalidade isolada, pois outros fatores (como categoria da peça ou perfil do cliente) podem influenciar o valor da compra.

## 7. Reflexão
Trabalhar com Python tornou muito mais rápido e seguro auditar duplicatas, padronizar textos, corrigir datas, remover valores extremos sem mexer no arquivo original e reproduzir tabelas e gráficos com um clique. Em planilhas, várias dessas etapas exigiriam trabalho manual repetitivo e ficariam mais sujeitas a erros silenciosos.

Descrição de como a equipe dividiu as tarefas:

Limpeza e tratamento dos dados, análises e gráficos: João Marcos Rodrigues Coelho
 
Teste de hipótese, redação do README: Alexandre Ferreira De Oliveira

Organização do repositório no GitHub: Marcos Do Amaral Moreira
