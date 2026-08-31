# Classificação de Uso e Cobertura do Solo em Imagens de Satélite com SVM, Random Forest e K-means

## Disciplina

**Inteligência Artificial**

---

## Aluno

**Iasmim Ferreira de Lima**

Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas - Módulo III

---

# Descrição do problema

A classificação de uso e cobertura do solo (Land Use and Land Cover - LULC) é uma tarefa importante no sensoriamento remoto, pois permite identificar diferentes tipos de ocupação da superfície terrestre, como áreas agrícolas, florestas, regiões urbanas e corpos d'água.

Este projeto apresenta uma análise experimental utilizando o dataset **EuroSAT RGB**, com o objetivo de avaliar o desempenho de algoritmos clássicos de aprendizado de máquina na classificação de imagens de satélite.

Para representar as imagens numericamente, foram utilizadas duas técnicas de extração manual de características:

- **HOG (Histogram of Oriented Gradients)**, para representar informações estruturais e geométricas;
- **Histograma de cores RGB**, para representar a distribuição cromática das imagens.

As características foram combinadas e utilizadas como entrada para os modelos **SVM**, **Random Forest** e **K-means**.

---

# Objetivo

Implementar e comparar modelos clássicos de aprendizado de máquina para a classificação de imagens do dataset EuroSAT RGB, avaliando a contribuição da extração de características por HOG e histogramas de cores.

Foram avaliadas duas configurações de SVM, utilizando os kernels **Linear** e **RBF**, além do **Random Forest** e do **K-means** como abordagem não supervisionada para comparação.

---

# Dataset utilizado

Foi utilizado o dataset público:

**EuroSAT**

Desenvolvido por Helber et al. (2019), o dataset é composto por imagens obtidas pelo satélite **Sentinel-2**, da Agência Espacial Europeia (ESA).

O conjunto original possui:

- 27.000 imagens;
- imagens RGB de 64 × 64 pixels;
- 10 classes de uso e cobertura do solo;
- classes distribuídas de forma balanceada.

Neste projeto foi utilizada uma subamostra balanceada de **200 imagens por classe**, totalizando **2.000 imagens**.

### Classes utilizadas

- AnnualCrop
- Forest
- HerbaceousVegetation
- Highway
- Industrial
- Pasture
- PermanentCrop
- Residential
- River
- SeaLake

---

# Extração de características

As imagens foram representadas por meio da combinação de duas técnicas.

## HOG - Histogram of Oriented Gradients

O HOG descreve características estruturais da imagem por meio da orientação dos gradientes de intensidade dos pixels.

Neste projeto, o HOG foi utilizado para capturar informações relacionadas a:

- bordas;
- contornos;
- formas;
- padrões estruturais.

---

## Histograma de cores RGB

O histograma de cores representa a distribuição das intensidades dos canais:

- Red (R);
- Green (G);
- Blue (B).

Essa representação permite preservar informações cromáticas importantes para diferenciar classes com assinaturas de cores distintas.

---

# Pré-processamento

Antes da extração das características, as imagens foram:

- carregadas utilizando OpenCV;
- redimensionadas para 64 × 64 pixels;
- convertidas de BGR para RGB;
- convertidas para escala de cinza para o cálculo do HOG.

Posteriormente, os vetores produzidos pelo HOG e pelo histograma RGB foram concatenados em um único vetor de características.

Os rótulos das classes foram transformados em valores numéricos utilizando **LabelEncoder**.

Também foi aplicada a padronização dos atributos utilizando **StandardScaler**, etapa que apresentou impacto importante no desempenho dos modelos.

---

# Modelos utilizados

## SVM

Foi utilizado o Support Vector Machine com duas abordagens de kernel:

- **SVM Linear**;
- **SVM RBF (Radial Basis Function)**.

A comparação entre os kernels permite analisar o comportamento de fronteiras de decisão lineares e não lineares no espaço de características.

---

## Random Forest

O Random Forest é um método de ensemble baseado na combinação de várias árvores de decisão.

No projeto, foi utilizado como alternativa ao SVM para verificar seu desempenho na classificação das características extraídas das imagens.

---

## K-means

O K-means foi utilizado como método de agrupamento não supervisionado.

Foram definidos **10 clusters**, correspondentes às 10 classes reais do EuroSAT.

Diferentemente dos classificadores supervisionados, o K-means não recebe os rótulos durante o processo de agrupamento. Os clusters obtidos posteriormente foram comparados às classes reais.

---

# Métricas de avaliação

Para os modelos supervisionados foram utilizadas:

- **Accuracy (Acurácia)**;
- **Precision (Precisão)**;
- **Recall**;
- **F1-score**;
- **Índice Kappa de Cohen**;
- **Matriz de Confusão**.

Para o K-means foram utilizadas:

- **Adjusted Rand Index (ARI)**;
- **Normalized Mutual Information (NMI)**.

---

# Resultados

Os resultados obtidos no conjunto de teste foram:

| Modelo | Accuracy | Precision | Recall | F1-score | Kappa |
|---|---:|---:|---:|---:|---:|
| SVM (Linear) | 78,50% | 0,8038 | 0,7850 | 0,7862 | 0,7612 |
| SVM (RBF) | **81,75%** | **0,8321** | **0,8175** | **0,8179** | **0,7973** |
| Random Forest | 73,00% | 0,7505 | 0,7300 | 0,7237 | 0,7000 |

Resultados do K-means:

| Modelo | ARI | NMI |
|---|---:|---:|
| K-means | 0,2625 | 0,4005 |

O **SVM com kernel RBF** apresentou o melhor desempenho entre os modelos supervisionados, alcançando 81,75% de acurácia e índice Kappa de 0,7973.

Os resultados também indicaram que a padronização das características foi importante para o desempenho dos modelos, principalmente devido à combinação de atributos provenientes do HOG e dos histogramas de cores.

No K-means, os resultados indicaram maior dificuldade para separar classes visualmente semelhantes, especialmente algumas classes agrícolas.

---

# Tecnologias e bibliotecas utilizadas

- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Scikit-image
- KaggleHub
- tqdm

---

# Como obter o dataset

O dataset foi obtido diretamente no Google Colab utilizando o KaggleHub.

O projeto utiliza:

```python
import kagglehub

path = kagglehub.dataset_download("apollo2506/eurosat-dataset")

print("Dataset baixado em:", path)
```

O dataset não é incluído neste repositório devido ao seu tamanho.

---

# Instalação

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/eurosat-land-cover-classification.git
```

Entre na pasta do projeto:

```bash
cd eurosat-land-cover-classification
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

---

# Execução

O projeto foi desenvolvido no **Google Colab**, mas o código Python pode ser utilizado em outros ambientes compatíveis com as bibliotecas necessárias.

O notebook realiza as principais etapas do projeto:

- obtenção do dataset;
- exploração dos dados;
- seleção balanceada das imagens;
- pré-processamento;
- extração de características HOG;
- extração de histogramas de cores RGB;
- combinação das características;
- codificação dos rótulos;
- padronização dos atributos;
- divisão entre treino e teste;
- treinamento do SVM Linear;
- treinamento do SVM RBF;
- treinamento do Random Forest;
- agrupamento utilizando K-means;
- cálculo das métricas;
- geração das matrizes de confusão;
- comparação dos resultados.

---

# Estrutura do repositório

```text
eurosat-land-cover-classification/

├── Artigo/
│   └── artigo_eurosat.pdf
│
├── Codigo/
│   └── projeto_eurosat.py
│
├── Notebook/
│   └── projeto_eurosat.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Artigo científico

O artigo desenvolvido para o projeto encontra-se disponível neste repositório:

```text
Artigo/
└── artigo_eurosat.pdf
```

O artigo apresenta a fundamentação teórica, metodologia, resultados e discussões do experimento.

---

# Referência principal

HELBER, Patrick; BISCHKE, Benjamin; DENGEL, Andreas; BORTH, Damian. **EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification**. IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing, v. 12, n. 7, p. 2217–2226, 2019.

