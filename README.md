# Estimadores de riqueza em inventários de licenciamento ambiental

Script de simulação do artigo **"Estimadores de riqueza em inventários de licenciamento ambiental: desempenho e margem de erro segundo a cobertura amostral"** (submetido à revista *Biodiversidade Brasileira*).

O script responde a uma pergunta prática: **com o esforço amostral disponível, qual estimador de riqueza erra menos, e quanto se pode confiar nele, sabendo apenas o que a própria amostra mostra?**

## O que o script faz

1. Simula comunidades com riqueza conhecida (10, 30 e 70 espécies) e quatro distribuições de abundância (uniforme, linear, log-normal e série geométrica).
2. Retira amostras com três níveis de esforço (1, 2 e 4 indivíduos coletados por espécie), distribuídas entre cinco unidades amostrais.
3. Calcula a riqueza observada e nove estimadores não paramétricos (Chao1, iChao1, ACE, Chao2, iChao2, ICE, Jackknife 1, Jackknife 2 e Bootstrap).
4. Compara a cobertura amostral estimada (Chao & Jost 2012) com a cobertura real.
5. Mede o erro de cada estimador por faixa de cobertura estimada e monta a tabela de decisão e o ranking final.

São 36 cenários × 200 réplicas = 7.200 amostras.

## Como rodar

Requer o R (≥ 4.3) e os pacotes:

```r
install.packages(c("tidyverse", "vegan", "fossil", "knitr", "patchwork", "rmarkdown"))
```

Depois, com o arquivo `simulacao_estimadores.Rmd` na pasta de trabalho:

```r
rmarkdown::render("simulacao_estimadores.Rmd")
```

A semente aleatória é fixa (`set.seed(123456789)`), então os resultados são reproduzidos exatamente. A simulação leva alguns minutos.

## Arquivos gerados

| Arquivo | Conteúdo |
|---|---|
| `simulacao_estimadores.html` | Relatório completo, com tabelas e figuras |
| `S3_desempenho_por_cenario.csv` | Viés, desvio-padrão e RMSE relativo de cada estimador em cada cenário |
| `S4_ic_rmse_por_quintil.csv` | RMSE relativo e intervalo de confiança de 95% (bootstrap) por quintil de cobertura |
| `figuras/` | Figuras do artigo em PDF (vetorial) e PNG (1000 dpi) |

## Como usar o resultado em um inventário

1. Calcule a cobertura amostral estimada da sua amostra (número de indivíduos, de singletons e de doubletons).
2. Localize a faixa de cobertura na Tabela 3 do artigo.
3. Relate a riqueza observada, a estimativa do Jackknife 1 e a margem de erro dessa faixa.

## Citação

Se usar este script, cite o artigo (referência completa será incluída após a publicação) e este repositório.

## Licença

Código disponibilizado sob a licença MIT (ver `LICENSE`).
