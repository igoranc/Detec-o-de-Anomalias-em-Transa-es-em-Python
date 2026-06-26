# Detecção de Anomalias em Transações em Python

> Projeto desenvolvido como desafio prático da DIO com foco em leitura de dados, tratamento de exceções, limpeza, automação de análises, visualização e detecção de anomalias em transações usando Python.

---

## Sumário

- [Introdução](#introducao)
- [Objetivo](#objetivo)
- [Competências aplicadas](#competências-aplicadas)
- [Tecnologias e bibliotecas](#tecnologias-e-bibliotecas)
- [Etapas do projeto](#etapas-do-projeto)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Resultados esperados](#resultados-esperados)
- [Boas práticas adotadas](#boas-práticas-adotadas)
- [Como executar](#como-executar)
- [Observações](#observacoes)

---

## Introdução

A detecção de anomalias em transações é uma etapa importante em processos de monitoramento, prevenção de riscos e apoio à auditoria de dados. Em vez de assumir que um registro anômalo representa automaticamente uma fraude, a proposta deste projeto é identificar transações com comportamento atípico com base em padrões observados na base de dados.

---

## Objetivo

Desenvolver um pipeline em Python para leitura, limpeza, tratamento, análise e identificação de transações potencialmente anômalas, utilizando bibliotecas de ciência de dados e boas práticas de programação.

### Objetivos específicos

- Ler dados de arquivos externos.
- Tratar inconsistências, valores ausentes e tipos inadequados.
- Aplicar tratamento de exceções e depuração de código.
- Automatizar etapas do fluxo analítico.
- Explorar e visualizar padrões nos dados.
- Detectar anomalias com técnicas apropriadas.
- Estruturar o código com boas práticas, testes e organização modular.

---

## Competências aplicadas

Este projeto foi construído com base nos conteúdos estudados no curso:

- Trabalhando com arquivos e dados externos em Python.
- Tratamento de exceções e depuração de código em Python.
- Bibliotecas essenciais de Python para análise de dados.
- Processamento e limpeza de dados em Python.
- Automação de processos e análises com Python.
- Visualização avançada de dados com Python.
- Boas práticas, teste e otimização de código em Python.

---

## Tecnologias e bibliotecas

As principais ferramentas utilizadas neste projeto são:

- **Python**
- **pandas** para manipulação e transformação de dados
- **matplotlib** para visualizações base
- **seaborn** para gráficos estatísticos e exploração visual
- **scikit-learn** para modelagem de detecção de anomalias
- **unittest** para testes básicos do pipeline

O algoritmo **IsolationForest** foi considerado como abordagem principal para detecção de anomalias, já que a documentação do scikit-learn o descreve como um método de isolamento de observações para cálculo de score anômalo. Para testes automatizados, o módulo `unittest` oferece uma estrutura padrão da biblioteca do Python para construção e execução de testes unitários.

---

## Etapas do projeto

### 1. Leitura de dados
Importação de dados externos em formatos como CSV ou XLSX, com validação inicial de colunas, tipos e estrutura.

### 2. Limpeza e pré-processamento
Tratamento de valores ausentes, remoção de duplicidades, padronização de nomes de colunas e ajuste de tipos de dados.

### 3. Tratamento de exceções
Implementação de blocos `try`/`except` para lidar com falhas de leitura, colunas inexistentes, tipos incompatíveis e problemas durante o processamento.

### 4. Análise exploratória
Investigação de distribuições, faixas de valores, padrões de dispersão e possíveis comportamentos fora do padrão.

### 5. Detecção de anomalias
Aplicação de técnica de anomaly detection para sinalizar transações com comportamento atípico.

### 6. Visualização dos resultados
Geração de gráficos para apoiar interpretação, comunicação e inspeção dos registros sinalizados.

### 7. Testes e organização do código
Separação do projeto em módulos, criação de testes e uso de boas práticas para facilitar manutenção e reprodutibilidade.

---

## Resultados esperados

Ao final do pipeline, espera-se obter:

- base tratada e padronizada;
- identificação de transações potencialmente anômalas;
- visualizações para apoio à interpretação;
- fluxo automatizado e reaproveitável;
- código mais robusto, legível e organizado.

### Exemplos de saídas analíticas

- histograma de valores de transação;
- boxplot para identificar dispersão e outliers;
- scatter plot entre variáveis relevantes;
- mapa de calor de correlação;
- tabela final com score de anomalia e classificação dos registros.

---

## Boas práticas adotadas

- Separação do projeto por módulos.
- Uso de funções reutilizáveis.
- Tratamento de exceções.
- Validação de entradas.
- Testes básicos com `unittest`.
- Organização dos arquivos por etapa do fluxo.
- Documentação clara do processo.

---

## Observação

A classificação de uma transação como anômala não implica, por si só, em fraude confirmada, exigindo sempre validação adicional de contexto e regra de negócio.
