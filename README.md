# Projeto-Eleições---PLN
# Toxicidade e assuntos em grupos políticos de WhatsApp: uma análise comparativa entre 2022 e 2026

Este repositório reúne os códigos e materiais desenvolvidos no projeto de pesquisa sobre a identificação de tópicos e a análise de toxicidade em mensagens de grupos políticos do WhatsApp, considerando os períodos eleitorais de 2022 e 2026.

O estudo utiliza técnicas de **Processamento de Linguagem Natural (PLN)** para investigar os principais assuntos discutidos nos grupos, observar suas variações entre os períodos analisados e comparar a identificação de toxicidade realizada pelo modelo Detoxify e por um Modelo de Linguagem de Grande Escala (LLM).

## Objetivos

- Identificar os principais tópicos presentes nas mensagens de grupos políticos do WhatsApp.
- Analisar a distribuição e as mudanças dos assuntos entre os períodos eleitorais de 2022 e 2026.
- Investigar a relação entre os tópicos identificados e a presença de mensagens tóxicas.
- Comparar os resultados de detecção de toxicidade obtidos pelo Detoxify e por um LLM.

## Metodologia

A pesquisa utiliza técnicas de PLN, incluindo:

- Pré-processamento e limpeza textual;
- Modelagem de tópicos com BERTopic;
- Detecção de toxicidade com Detoxify;
- Avaliação de toxicidade utilizando um Modelo de Linguagem de Grande Escala (LLM);
- Análise comparativa dos resultados entre os períodos eleitorais.

## Tecnologias e ferramentas

- Python
- Google Colab
- Pandas
- BERTopic
- Detoxify
- Transformers
- Sentence-Transformers
- Matplotlib
- Seaborn

## Dados

Os dados utilizados são provenientes de mensagens de grupos públicos de WhatsApp relacionadas ao contexto político brasileiro.

Os arquivos originais não são disponibilizados neste repositório. Os identificadores dos remetentes foram anonimizados e os dados foram tratados para a realização das análises.

## Execução

Os notebooks foram desenvolvidos para execução no Google Colab.

Para reproduzir as análises, faça o download do notebook disponível na pasta `notebooks/` e abra-o no Google Colab. A execução depende da disponibilidade dos dados utilizados na pesquisa e das bibliotecas necessárias.

## Autoria

**Aymê Faustino dos Santos**

Universidade Federal de Viçosa (UFV) – Campus Florestal  
Programa de Pós-Graduação em Ciência da Computação (PPGCC)

