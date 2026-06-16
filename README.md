# Dashboard Comercial — Análise Comercial com Simulador de Metas
🔗 [Acesse o dashboard ao vivo](https://app.powerbi.com/view?r=eyJrIjoiZWI2MDhiNTktNjY5Zi00MDRlLTg2N2YtODMxOWNlY2RhYzQyIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

## Páginas do dashboard

### Capa
![Capa](capa.png)

### Métricas de Faturamento
![Faturamento](Faturamento.png)

### Simulação
![Simulação](Simulacao.png)

> Business case desenvolvido para a **Karpadista**, atacadista de alimentos e bebidas de Curitiba (PR), com o objetivo de substituir planilhas Excel por um dashboard interativo em Power BI com indicadores comerciais completos e simulador de cenários de preço unitário.

---

## Contexto de negócio

A Karpadista atua desde 2017 no fornecimento de mais de 2.700 itens para panificadoras, restaurantes, cantinas, bares, supermercados e similares na região de Curitiba. O desafio proposto foi criar o primeiro Dashboard de BI da empresa, capaz de responder às principais perguntas da área comercial e eliminar a dependência de planilhas manuais para controle de metas.

**Pergunta central do negócio:** qual percentual de aumento no preço unitário dos produtos faz com que a empresa atinja 100% da meta estipulada?

---

## Stack técnica

| Ferramenta | Uso |
|---|---|
| Power BI Desktop | Modelagem, DAX e visualização |
| Power Query (M) | ETL — combinação automática de arquivos por ano |
| DAX | 16 medidas documentadas em 4 domínios |
| Star Schema | Arquitetura do modelo de dados |
| HTML + CSS em medida DAX | Card interativo com YoY e Waffle Chart |
| Parâmetro What-If | Simulador de variação de preço unitário |

---

## Modelo de dados

Arquitetura **Star Schema** com 4 dimensões e 2 tabelas fato:

```
dCalendario ──┐
dCliente    ──┤
dProduto    ──┼──► fVendas (245.848 linhas)
dVendedor   ──┤
              └──► fMetas  (264 linhas)
```

| Tabela | Tipo | Linhas | Descrição |
|---|---|---|---|
| fVendas | Fato | 245.848 | Registros de vendas 2017–2019 |
| fMetas | Fato | 264 | Metas mensais por vendedor |
| dCalendario | Dimensão | 730 | Tabela de datas 2017–2018 |
| dCliente | Dimensão | 1.411 | Cadastro de clientes com UF, cidade e categoria |
| dProduto | Dimensão | 2.736 | Catálogo de produtos com linha e grupo |
| dVendedor | Dimensão | 12 | Hierarquia Vendedor → Supervisor → Gerente |

> Os arquivos de vendas foram extraídos por ano (Vendas 2017.xlsx, 2018.xlsx, 2019.xlsx) e combinados automaticamente via Power Query — sem mescla de consultas, preservando a integridade do modelo relacional.

---

## Medidas DAX

16 medidas organizadas em 4 pastas, todas documentadas:

### Faturamento
| Medida | Lógica |
|---|---|
| Faturamento | `SUMX(fVendas, QtdItens * ValorUnitario)` — cálculo granular por item |
| Faturamento R$MM | `DIVIDE([Faturamento], 1000000)` — escala em milhões para KPI cards |
| Qtd Vendas | `DISTINCTCOUNT(fVendas[NFe])` — volume de notas fiscais |
| Ticket Médio | `DIVIDE([Faturamento], [Qtd Vendas])` |
| Cobertura | `DISTINCTCOUNT(fVendas[cdCliente])` — clientes ativos |
| Peso | `SUM(fVendas[Peso Líquido]) / 1000` — conversão kg → toneladas |
| Clientes Novos | `EXCEPT(clientes no período, clientes anteriores)` — primeira compra |
| Clientes Recorrentes | `INTERSECT(clientes no período, clientes anteriores)` |
| % Clientes Novos | `DIVIDE([Clientes Novos], [Cobertura])` |

### Metas
| Medida | Lógica |
|---|---|
| Valor Meta | `SUM(fMetas[Valor])` |
| Fat x Meta | `DIVIDE([Faturamento], [Valor Meta])` |
| Meta Projetada (ano ant.) | `CALCULATE([Valor Meta], SAMEPERIODLASTYEAR(...))` |
| Fat x Meta Projetada | `DIVIDE([Faturamento], [Meta Projetada (ano ant.)])` |

### Simulação
| Medida | Lógica |
|---|---|
| Valor VarPrecoUnit | `SELECTEDVALUE('VarPrecoUnit'[...], 0)` — parâmetro What-If |
| Faturamento Cenário | `SUMX(fVendas, QtdItens * (ValorUnitario * (1 + VarPrecoUnit)))` |
| Fat x Meta Cenário | `DIVIDE([Faturamento Cenário], [Valor Meta])` |

---

## Páginas do dashboard

### Capa
Página de entrada com filtro centralizado de período (Data e Mês/Ano) sincronizado com todas as demais páginas via Sync Slicers. Navegação direta para Métricas de Faturamento e Análise de Metas.

### Métricas de Faturamento
Visão completa dos indicadores comerciais com:
- KPI cards: Faturamento, Qtd Vendas, Ticket Médio, Peso (ton), Cobertura
- Faturamento por ano
- Vendas por produto (linha e grupo)
- Cobertura por grupo de clientes
- Matrix de drill-down: Gerente → Supervisor → Vendedor → Canal → Categoria → Razão Social
- Mapa de cobertura por UF e cidade

### Análise de Metas
Acompanhamento do atingimento de metas com:
- HTML Card interativo com Faturamento, variação YoY vs ano anterior e Waffle Chart de atingimento de meta
- Comparativo de atingimento por equipe e período

### Simulação
Simulador What-If de variação de preço unitário:
- Parâmetro deslizante de variação de preço
- Faturamento Cenário vs Meta
- Fat x Meta Cenário — impacto imediato visível

### Tooltip
Página de dica de ferramenta usada nos gráficos principais para exibir metas e atingimento sem sair da visualização atual.

---

## Principais resultados

| Indicador | 2017 | 2018 |
|---|---|---|
| Faturamento | R$ 6,6 MM | R$ 10,2 MM |
| Atingimento da meta | 56,6% | 84,5% |
| Qtd de vendas (NFs) | 17.481 | 32.065 |
| Cobertura de clientes | 599 | 1.232 |
| Clientes novos | 599 (100%) | 637 (51,7%) |
| Ticket médio | R$ 380 | R$ 318 |

### Respostas às perguntas do case

**Exploratória**
1. Faturamento total: R$ 17,9 MM (2017–2019)
2. Quantidade de vendas: 49k+ notas fiscais
3. Peso total: ~1.134 toneladas
4. Maior ticket médio: 2017 (R$ 380 vs R$ 318 em 2018)
5. Linha mais vendida: disponível no gráfico de Vendas por Produto
6. Maior faturamento por gerente: Victor Castro — 46,2% do total

**Carteira de clientes**

7. Estado com maior cobertura: Paraná (PR) — visível no mapa
8. Clientes 2019: aproximadamente metade eram novos — em 2018, 637 de 1.232 clientes (51,7%) compraram pela primeira vez

**Metas**

9. 1T2018 superou 2017: sim — atingimento crescente ao longo do ano
10. Atingimento geral: 70% no consolidado (56,6% em 2017 · 84,5% em 2018)
11. Melhor e pior equipe: comparável via matrix com filtro de ano
12. Simulador Gustavo Gomes 2018 com +20%: disponível na página Simulação
13. Melhor performance de meta por gerente: disponível na matrix de drill-down

**Análises extras**

E1. Avaliação geral: crescimento de faturamento de 53,6% de 2017 para 2018, com expansão real da base de clientes (+633) e atingimento de meta evoluindo de 56,6% para 84,5% — tendência positiva consistente.

E2. Meta projetada 2019 = metas de 2018: atingimento seria de 86,9% — a Karpadista **não** atingiria as metas repetidas do ano anterior com o faturamento de 2019.

---

## Decisões técnicas

**Por que SUMX e não SUM?**
O faturamento é calculado como `QtdItens × ValorUnitario` em nível de item de venda. Usar SUM em uma coluna pré-calculada dependeria de uma coluna calculada na tabela fato, o que aumenta o consumo de memória. O SUMX garante o cálculo correto na granularidade da linha sem custo adicional de armazenamento.

**Por que Star Schema e não mesclar consultas?**
Mesclar consultas no Power Query desnormaliza o modelo, aumenta o tamanho do arquivo e impede o uso eficiente do motor VertiPaq. O Star Schema com relacionamentos mantém cada dimensão normalizada e permite que o motor de compressão do Power BI trabalhe com máxima eficiência.

**Por que DISTINCTCOUNT(NFe) para Qtd Vendas e não COUNTROWS?**
Uma nota fiscal pode ter múltiplos itens (múltiplas linhas em fVendas). COUNTROWS contaria linhas de produtos, não transações. DISTINCTCOUNT(NFe) conta pedidos únicos — métrica correta para volume comercial.

**HTML Card com DAX**
O card de Faturamento na página de Análise de Metas foi construído inteiramente em DAX como string HTML, incluindo Waffle Chart de atingimento de meta e badge de variação YoY vs ano anterior com `SAMEPERIODLASTYEAR`. Toda a lógica visual (cores, escala, formatação) é parametrizada via variáveis no topo da medida.

---

## Como executar

1. Faça o download do arquivo `Dashboard Comercial Análise Comercial com Simulador de Metas.pbix`
2. Abra no Power BI Desktop (versão maio/2024 ou superior recomendada)
3. Os dados já estão embutidos no arquivo — não é necessária conexão externa
4. Para interagir com o simulador, acesse a página **Simulação** e ajuste o slider de variação de preço

---

## Autor

**Sérgio Alves Luz Júnior**

[LinkedIn](https://www.linkedin.com/in/sergioaluzjr)

---

## Referência

Business case original: **Mestre Power BI — Leonardo Karpinski**
*Desafio: Análise Comercial com Simulador de Metas — Karpadista*
