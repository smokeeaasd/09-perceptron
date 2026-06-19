# machine_learn_0526

Projeto focado na implementação do algoritmo **Perceptron** (Rosenblatt), um classificador binário linear desenvolvido "from scratch" utilizando apenas **NumPy**. O projeto explora a regra de aprendizado do Perceptron para classificação de dados linearmente separáveis, com diferentes estratégias de inicialização de pesos e visualização da fronteira de decisão.

## Conteúdo

- **perceptron.ipynb**: Notebook principal contendo a implementação completa da classe `Perceptron`. O projeto abrange:

  - **Inicialização de Pesos** (`_initialize_weights`): Suporte a três estratégias — aleatória (`random`), zeros (`zeros`) e distribuição normal (`normal`), permitindo comparar o impacto da inicialização na convergência.
  
  - **Treinamento** (`fit`): Implementação da regra do Perceptron com:
    - Cálculo da saída linear: $w \cdot x + b$
    - Classificação via função sinal: $\text{sign}(w \cdot x + b)$
    - Atualização dos pesos quando há erro de classificação: $w = w + \eta \cdot y \cdot x$
    - Parada antecipada se nenhum erro ocorrer em uma época
    - Relatório de acurácia, pesos e bias ao final do treinamento
  
  - **Predição** (`predict`, `predict2`, `predict_summary`): Classificação de novos pontos e exibição de métricas (acurácia, desvio padrão dos pesos).
  
  - **Visualização da Fronteira de Decisão** (`plot_decision_boundary`): Geração do gráfico da superfície de decisão linear em 2D.
  
  - **Comparação** (`plot_comparison`): Exibição lado a lado da fronteira de decisão e da distribuição dos dados.
  
  - **Evolução do Erro** (`plot_error`): Gráfico da taxa de erro ao longo das épocas de treinamento.

- **train_dataset1.csv** a **train_dataset3.csv**: Datasets de treinamento com 2 features numéricas (X1, X2) e rótulos binários (-1, 1), com diferentes níveis de separabilidade linear.
- **test_dataset1.csv** a **test_dataset3.csv**: Datasets de teste correspondentes para avaliação da generalização do modelo.

## Tecnologias e Bibliotecas

As ferramentas essenciais deste projeto são:

- **Python 3**: Linguagem de programação.
- **NumPy**: Operações vetoriais e matriciais para implementação do algoritmo, cálculo da função sinal e atualização dos pesos.
- **Matplotlib**: Geração de gráficos da fronteira de decisão, comparação de dados e evolução do erro.
- **CSV**: Leitura dos datasets de treino e teste.
- **Jupyter Notebook**: Ambiente interativo para desenvolvimento, experimentação e visualização.

## Como começar

1. Clone este repositório:
   ```bash
   git clone https://github.com/smokeeaasd/perceptron.git
   ```

2. Instale as bibliotecas necessárias:
   ```bash
   pip install numpy matplotlib
   ```

3. Execute o notebook:
   - Abra o `perceptron.ipynb`.
   - Experimente diferentes estratégias de inicialização de pesos (`random` vs `zeros` vs `normal`).
   - Compare o desempenho entre datasets linearmente separáveis e não separáveis.
   - Observe como a taxa de aprendizado (`learning_rate`) afeta a convergência.
   - Analise os gráficos de fronteira de decisão e evolução do erro.
