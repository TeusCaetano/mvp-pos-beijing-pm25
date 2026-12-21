# MVP — Qualidade do ar em Pequim: análise exploratória e pré-processamento do PM2.5

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TeusCaetano/mvp-pos-beijing-pm25/blob/main/notebook/MVP_beijing_pm25.ipynb)

Trabalho de MVP (PUC-Rio, pós-graduação): notebook em Python com análise exploratória e pré-processamento de dados. **Não há treinamento de modelos.**

## Resumo

Análise de 43.824 medições horárias de PM2.5 em Pequim (2010–2014), combinadas a dados meteorológicos. O notebook diagnostica a qualidade dos dados (ausências, valores extremos, assimetrias), testa cinco hipóteses e documenta três decisões de pré-processamento com comparação efetiva de alternativas.

## Problema e objetivo

O PM2.5 é um dos principais indicadores de qualidade do ar e está associado a efeitos adversos à saúde. Entender quando e sob quais condições meteorológicas ele se acumula interessa a órgãos de saúde, ao planejamento urbano e a quem for construir modelos de previsão. **Unidade de observação:** uma linha é uma hora de medição em Pequim. **Objetivo:** analítico e descritivo (diagnóstico e preparação dos dados), com possível uso preditivo futuro (regressão de `pm2.5`), por isso o notebook trata da prevenção de vazamento.

## Hipóteses (bilaterais)

- **H1a:** a distribuição de `pm2.5` difere entre inverno (dez–fev) e verão (jun–ago).
- **H1b:** a distribuição de `pm2.5` difere entre o período de aquecimento (15/nov–15/mar) e o restante do ano. H1a e H1b se sobrepõem.
- **H2a:** as medianas de `pm2.5` diferem entre os grupos de direção do vento (`cbwd`).
- **H2b:** há associação monotônica entre `pm2.5` e a velocidade acumulada do vento (`Iws`).
- **H3:** as ausências de `pm2.5` não são aleatórias (dependem do ano ou da estação).

## Fonte dos dados

*Beijing PM2.5 Data*, UCI Machine Learning Repository (id 381): <https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data>. Medições horárias de PM2.5 da Embaixada dos EUA em Pequim e meteorologia do Aeroporto Internacional de Pequim, de 01/01/2010 a 31/12/2014. O arquivo `data/beijing_pm25.csv` é o original (`PRSA_data_2010.1.1-2014.12.31.csv`) apenas renomeado, sem filtros.

**Licença:** CC BY 4.0 (uso e republicação permitidos com atribuição).

**Citação do conjunto:** Chen, S. (2015). *Beijing PM2.5* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5JS49>

**Artigo associado:** Liang, X.; Zou, T.; Guo, B.; Li, S.; Zhang, H.; Zhang, S.; Huang, H.; Chen, S. X. (2015). Assessing Beijing's PM2.5 pollution: severity, weather impact, APEC and winter heating. *Proceedings of the Royal Society A*, 471(2182), 20150257.

## Como executar

1. **No Colab:** clique no botão "Open in Colab" acima e use *Ambiente de execução > Executar tudo*. Os dados são lidos da URL raw deste repositório (variável `DATA_URL` no notebook), sem upload nem credenciais.
2. **Localmente:** `pip install -r requirements.txt` e abra `notebook/MVP_beijing_pm25.ipynb` no Jupyter. O ambiente de teste foi Python 3.14 com pandas 3.0.1, numpy 2.4.3, scipy 1.18.1, matplotlib 3.10.8 e seaborn 0.13.2; o notebook também foi executado com pandas 2.3.3, com resultados idênticos.

## Estrutura do repositório

```
notebook/MVP_beijing_pm25.ipynb   notebook executado, com saídas
data/beijing_pm25.csv             dados originais (2 MB)
requirements.txt                  dependências
README.md
```

## Principais resultados

- A série é uma grade horária completa (43.824 linhas, sem duplicatas). `pm2.5` tem 2.067 ausências (4,72%), das quais 91,2% estão em 2010–2012 (H3: qui-quadrado com ano, V de Cramér = 0,15).
- **H1a:** as distribuições de inverno e verão diferem (Mann-Whitney, p = 3,6e-04), mas a mediana é menor no inverno (70 contra 77 µg/m³), enquanto a média (112,8 contra 90,4) e o percentil 90 (288 contra 181) são maiores. **H1b:** não sustentada pelo teste (p = 0,073; medianas de 72 e 73).
- **H2a:** medianas de `pm2.5` por vento: cv 98, SE 91, NE 55 e NW 31 µg/m³; NW é claramente o menor. **H2b:** Spearman entre `pm2.5` e `Iws` = -0,36, com IC de 95% por *bootstrap* em blocos de 1 dia de [-0,383; -0,337].
- Decisões: manter extremos legítimos e tratar 2 zeros isolados como ausência (D1); interpolar lacunas de até 6 horas e sinalizar as demais com `pm25_ausente` (D2); criar índice temporal, estação e colunas `log1p`, sem codificação nem escalonamento (D3). Divisão temporal (treino 2010–2013, teste 2014) demonstrada para evitar vazamento em uso preditivo.
- Os p-valores supõem independência entre horas, o que uma série horária não satisfaz; as conclusões se apoiam também nas medidas de magnitude.

## Declaração de uso de IA

Foi utilizada uma ferramenta de IA generativa como apoio na escrita e revisão de código, na formatação de gráficos e na correção de erros. A escolha da base, as hipóteses, a análise exploratória, as interpretações, as decisões de pré-processamento e as conclusões são do autor, que conferiu os números do texto contra as saídas e responde por todo o conteúdo entregue.

## Referências

- Chen, S. (2015). *Beijing PM2.5* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5JS49>
- Liang, X. et al. (2015). Assessing Beijing's PM2.5 pollution: severity, weather impact, APEC and winter heating. *Proceedings of the Royal Society A*, 471(2182), 20150257.
- Harris, C. R. et al. (2020). Array programming with NumPy. *Nature*, 585, 357-362.
- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*.
- Virtanen, P. et al. (2020). SciPy 1.0. *Nature Methods*, 17, 261-272.
- Hunter, J. D. (2007). Matplotlib: a 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90-95. Waskom, M. L. (2021). seaborn: statistical data visualization. *Journal of Open Source Software*, 6(60), 3021.
