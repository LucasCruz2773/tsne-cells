# t-SNE em Dados Celulares

Projeto de redução de dimensionalidade com **t-SNE** (t-Distributed Stochastic Neighbor Embedding) aplicado a dados sintéticos de expressão gênica de células.

O objetivo é visualizar como diferentes tipos celulares se agrupam em espaços 2D e 3D, e como o hiperparâmetro **perplexity** influencia a formação desses clusters.

## Dataset

O arquivo `datasets/synthetic_cell_data.csv` contém:

- **50 features** numéricas (`gene_1` … `gene_50`) — níveis de expressão gênica
- **1 target** categórico (`cell_type`) — tipo da célula (ex.: `type_0`, `type_1`, …)
- **~1.200 amostras**

## O que o notebook faz

1. **Carrega e explora** os dados (`pandas`, `info`, visualizações)
2. **Padroniza** as features numéricas com `StandardScaler`
3. **Treina t-SNE** em 2D e 3D, variando `perplexity` de 5 a 50
4. **Visualiza** a evolução dos clusters com scatter plots animados (`plotly`)

### Principais observações

- Em **2 componentes**, com `perplexity ≈ 5`, os tipos celulares ficam bem agrupáveis; valores maiores tendem a deixar os grupos menos nítidos.
- Em **3 componentes**, perplexities baixas (~5) também separam bem os grupos; após ~33, os agrupamentos voltam a ficar mais visíveis.

## Estrutura do projeto

```
tsne_cells/
├── datasets/
│   └── synthetic_cell_data.csv
├── tsne_cells.ipynb
├── Pipfile
├── Pipfile.lock
└── README.md
```

## Pré-requisitos

- Python 3.11+
- [Pipenv](https://pipenv.pypa.io/)

## Como executar

```bash
# Instalar dependências
pipenv install

# Ativar o ambiente e abrir o Jupyter
pipenv shell
jupyter notebook tsne_cells.ipynb
```

Ou, sem ativar o shell:

```bash
pipenv run jupyter notebook tsne_cells.ipynb
```

## Dependências

| Pacote         | Uso                          |
|----------------|------------------------------|
| pandas         | Manipulação de dados         |
| scikit-learn   | `StandardScaler` e `TSNE`    |
| plotly         | Gráficos 2D/3D animados      |
| seaborn        | Visualização (EDA)           |
| matplotlib     | Plots auxiliares             |
| ipykernel / ipywidgets / nbformat | Suporte ao Jupyter |

## Tecnologias

- Python 3.11
- scikit-learn (manifold learning)
- Plotly Express
- Jupyter Notebook
