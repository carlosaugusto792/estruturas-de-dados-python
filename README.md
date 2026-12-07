# Estruturas de Dados em Python

Trabalho de revisão da disciplina de Estruturas de Dados do curso Ciência de Dados – **Faculdade SENAI-FIEMG**.

O notebook implementa e compara algoritmos clássicos, com medição de desempenho e análise conceitual de complexidade.

## Conteúdo

### Parte 1 – Ordenação, Busca e Hashing
- Insertion Sort (O(n²)) vs. `sorted()` do Python (O(n log n))
- Busca Sequencial (O(n)), Busca Binária (O(log n)) e busca em `set` (O(1))
- Medição de tempo com `time.perf_counter()` em uma lista de 3.000 IDs

### Parte 2 – Árvores
- Árvore Binária de Busca (ABB) com inserção e busca
- Caminhamentos: pré-ordem, em-ordem, pós-ordem e em largura (BFS)
- Discussão sobre balanceamento (AVL) e Árvores de Decisão

### Parte 3 – Grafos
- Grafo ponderado de rotas entre cidades de Minas Gerais
- Busca em Largura (BFS), Busca em Profundidade (DFS) e Algoritmo de Dijkstra com `heapq`

## Resultados

| Comparação | Resultado |
|---|---|
| `sorted()` vs. Insertion Sort | centenas de vezes mais rápido |
| Busca em `set` vs. Busca Sequencial | dezenas de vezes mais rápida |
| Menor rota BH → Ipatinga (Dijkstra) | 280 km |

## Tecnologias
- Python 3
- Google Colab / Jupyter Notebook
- Bibliotecas padrão: `random`, `time`, `collections.deque`, `heapq`

## Como executar
1. Abra o arquivo `revisao_ed_CarlosChaves.ipynb` no Google Colab ou Jupyter.
2. Execute todas as células em ordem.

## Autor
**Carlos Augusto**
