# Tutorial de UQPy: Quantificação de Incertezas em Python

Tutorial introdutório, em português, à biblioteca UQPy. Destina-se a estudantes e desenvolvedores que querem passar de um modelo com valores fixos para uma análise com incertezas.

## O que aborda

- O que é o UQPy e para que servem seus módulos principais.
- As três etapas de um problema: entradas incertas, amostragem e propagação no modelo.
- Distribuições Normal e Uniforme combinadas de forma independente.
- Amostragem por Hipercubo Latino com 300 cenários.
- Estimativa da probabilidade de falha e gráfico das trajetórias.

## Como funciona

O exemplo simula a perda de resistência de uma estrutura ao longo de 50 anos:

$$R(t) = R_0 - d \cdot t^{1.2}$$

A resistência inicial $R_0$ segue uma Normal (média 100 MPa, desvio 5 MPa) e a taxa de degradação $d$ segue uma Uniforme entre 0,5 e 1,5. Há falha quando a resistência fica abaixo de 60 MPa. Na execução salva no notebook, a probabilidade de falha aos 30 anos foi de 84,0%. O valor varia um pouco a cada execução, porque a amostra é aleatória.

## Tecnologias

Python, UQPy, NumPy, Matplotlib, Jupyter Notebook

## Como executar

Use Python 3.11, a versão do notebook. O UQPy 4.2.1 depende do `pkg_resources`, por isso o `setuptools` precisa ser anterior à versão 81.

```bash
git clone https://github.com/Edy-py/Tutorial_UQPy.git
cd Tutorial_UQPy
python3.11 -m venv venv
source venv/bin/activate   # no Windows: venv\Scripts\activate
pip install uqpy "setuptools<81" matplotlib notebook
jupyter notebook tutorial.ipynb
```

Referência completa da biblioteca: [documentação oficial do UQPy](https://uqpyproject.readthedocs.io/en/latest/index.html).

## Estrutura

| Arquivo ou pasta | Conteúdo |
|---|---|
| `tutorial.ipynb` | Explicação teórica e exemplo prático |

## Autor

**Edílson Alves da Silva**, Ciência da Computação, Universidade Federal de Catalão (UFCAT).
