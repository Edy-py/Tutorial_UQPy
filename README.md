# Guia Inicial ao UQPy: Quantificação de Incertezas em Python

Este repositório foi criado com o objetivo de ajudar estudantes, engenheiros e desenvolvedores a darem os primeiros passos no uso da biblioteca UQPy (Uncertainty Quantification in Python), facilitando a transição da modelagem determinística tradicional para as análises computacionais que consideram incertezas reais. A proposta principal do projeto é apresentar de forma didática o ecossistema e o fluxo de trabalho fundamental da ferramenta, demonstrando como modelar variações em parâmetros físicos e estruturais para responder a perguntas críticas sobre a confiabilidade e a probabilidade de falha de sistemas complexos ao longo do tempo.

## O que Você Encontrará no Repositório

O conteúdo disponibilizado aqui aborda na prática as três etapas essenciais da modelagem estocástica dentro do UQPy, começando pela definição de entradas incertas através da importação de variáveis aleatórias no módulo de distribuições probabilísticas. Na sequência, os scripts demonstram como gerar cenários realistas de amostragem utilizando métodos eficientes como o Hipercubo Latino (Latin Hypercube Sampling), finalizando com a propagação dessas amostras em modelos físicos para simular, por exemplo, cenários de degradação estrutural e decaimento mecânico. O repositório também ensina a manipular os dados gerados pelas simulações, armazenar trajetórias temporais em memória e plotar feixes de curvas para analisar a dispersão dos resultados e avaliar o momento exato em que uma estrutura colapsa ou viola um critério de estado limite.

## Como Começar e Instalar a Biblioteca

Para executar os exemplos deste repositório e iniciar seus próprios experimentos estatísticos, é necessário ter um ambiente Python configurado em sua máquina e realizar a instalação do pacote base via terminal utilizando o comando padrão `pip install uqpy`. Após a instalação, recomendamos a execução sequencial dos scripts práticos de degradação estrutural e a exploração dos gráficos interativos gerados para compreender visualmente a propagação das incertezas antes de avançar para acoplamentos com softwares de elementos finitos mais pesados.

## Documentação Oficial

O estudo por meio deste repositório serve como uma porta de entrada prática, mas a consulta regular aos manuais técnicos da ferramenta é indispensável para o aprofundamento em métodos avançados de simulação por subconjuntos e algoritmos de confiabilidade de primeira e segunda ordem. Para acessar a referência completa da API, conferir exemplos teóricos adicionais e acompanhar as atualizações arquitetônicas do projeto, visite diretamente a [Documentação Oficial do UQPy](https://uqpyproject.readthedocs.io/en/latest/index.html).