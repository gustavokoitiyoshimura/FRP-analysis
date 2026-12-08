# Geração de relatórios automatizados e parametrizados em PLN para usuário final e tomada de decisão.

Este projeto é um notebook interativo desenvolvido em Python para analisar focos de queimadas e dados de qualidade do ar no Brasil. A partir de filtros por estado, município e período, o `PRJ4.ipynb` gera indicadores, gráficos comparativos e um relatório em PDF.

Os dados utilizados são:

- focos de incêndio obtidos no programa Queimadas do INPE;
- dados de poluição e qualidade do ar obtidos por meio do sistema SISAM/INPE.

## Funcionalidades

- Seleção interativa de estado e município;
- Seleção de uma data inicial e uma data final;
- Validação das datas e dos arquivos de entrada;
- Cálculo do Índice de Qualidade do Ar (IQAr);
- Geração de gráficos de série temporal;
- Comparação entre risco de fogo, precipitação, potência radiativa e poluentes;
- Exportação dos resultados para `relatorio_queimadas.pdf`;
- Salvamento automático dos gráficos na pasta `figs/`.

## Dados analisados

### Focos de queimadas

Os dados de focos de queimadas são obtidos do [Programa Queimadas](https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/anual/Brasil_todos_sats/), do INPE. 
Para a geração do arquivo pelo portal, encontre o arquivo `.zip` com o respectivo ano de referência e descompacte-o.
O respectivo `CSV` deve ser salvo como `outbreak.csv`.

### Qualidade do ar

Os dados de qualidade do ar são obtidos do Portal [SISAM](https://data.inpe.br/queimadas/sisam/downloads), também do INPE. 
Para a geração do arquivo pelo portal, selecione:
- `Reanálise` em `Seleção do Tipo de Dados`,
- `Todo o Brasil` em `Seleção de Municípios`,
- o mesmo intervalo temporal (um ano) do arquivo de focos de queimadas em `Seleção de Período`, e
- selecione todas as váriáveis em `Seleção de Variáveis`. 
O respectivo `CSV` deve ser salvo como `forecast.csv`.

## Índice de Qualidade do Ar

O projeto calcula o IQAr a partir de PM10, PM2.5, ozônio, NO2, CO e SO2. Para cada poluente, os valores são convertidos para uma faixa de índice usando limites de referência. Em seguida, o maior índice calculado no dia é adotado como valor final do IQAr.

As categorias utilizadas são:

| Categoria       | Faixa aproximada |
| --------------- | ---------------: |
| N1 - Boa        |          até 40 |
| N2 - Moderada   |          41 a 80 |
| N3 - Ruim       |         81 a 120 |
| N4 - Muito ruim |        121 a 200 |
| N5 - Péssima   |     acima de 200 |

## Gráficos gerados

O relatório pode incluir os seguintes gráficos:

- risco de fogo no período;
- precipitação acumulada no período;
- potência radiativa do fogo;
- índice de qualidade do ar;
- concentração de material particulado MP2.5;
- precipitação acumulada versus potência radiativa;
- potência radiativa versus risco de fogo;
- qualidade do ar versus potência radiativa;
- concentração de MP2.5 versus potência radiativa.

Os exemplos gerados pelo projeto estarão disponíveis na pasta [`figs/`](./figs/).

## Estrutura do projeto

Com a devida instalação do ambiente do Jupyter Notebook, todos os arquivos estarão na raíz do projeto:

```text
.
├── PRJ4.ipynb
├── outbreak.csv
├── forecast.csv
├── relatorio_queimadas.pdf
├── figs/
```

## Tecnologias utilizadas

- Python 3;
- Jupyter Notebook;
- NumPy;
- Pandas;
- Matplotlib;
- IPyWidgets;
- INPE Queimadas;
- INPE SISAM.

## Como executar

1. Instale o Python 3 e o Jupyter Notebook.
2. Instale as bibliotecas necessárias:

```bash
pip install jupyter numpy pandas matplotlib ipywidgets
```

3. Coloque `PRJ4.ipynb`, `outbreak.csv` e `forecast.csv` na mesma pasta.
4. Execute o notebook:

```bash
jupyter notebook PRJ4.ipynb
```

5. Execute todas as células em ordem.
6. Escolha o estado, o município e o período nos controles interativos.
7. Clique em **Gerar Relatório**.

Ao concluir, o PDF será salvo como `relatorio_queimadas.pdf` na mesma pasta do notebook.

- Atenção: caso queira produzir mais de um relatório, renomeie o arquivo gerado para que este não seja sobrescrito pelo novo.

## Resultado resumido

Além do PDF, o projeto apresenta um resumo com:

- total de registros de focos de incêndio;
- média do risco de fogo;
- média do IQAr;
- média da concentração de MP2.5;
- pior categoria de qualidade do ar observada no período.

## Observações

- Os nomes dos arquivos `outbreak.csv` e `forecast.csv` devem ser mantidos.
- O notebook espera que os dados estejam organizados em tabelas CSV.
- Os dados devem possuir período, estado e município compatíveis para que os filtros retornem resultados.
- Execute o notebook a partir da pasta que contém os arquivos de dados, pois os caminhos são relativos.
