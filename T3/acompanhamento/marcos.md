# Acompanhamento dos Marcos

# Marco 1 — Formulação

## 1. Enunciado

Existem `n` cidades e `m` conexões de voo. Cada voo sai de uma cidade `a`, chega a uma cidade `b` e tem um comprimento `c`. Os voos são só de ida.

O problema pede a **menor distância** da cidade `1` (Syrjälä) até cada uma das `n` cidades. É garantido que todas as cidades podem ser alcançadas a partir da cidade `1`.

## 2. Entrada

A primeira linha contém dois inteiros:

* `n` — quantidade de cidades, numeradas `1, 2, …, n`;
* `m` — quantidade de conexões de voo.

Em seguida, são fornecidas `m` linhas com três inteiros `a`, `b` e `c`:

| Valor | Significado |
|-------|-------------|
| `a` | cidade de origem do voo |
| `b` | cidade de destino do voo |
| `c` | comprimento (custo) do voo |

## 3. Saída

Uma única linha com `n` inteiros: a menor distância da cidade `1` até as cidades `1, 2, …, n`, nessa ordem.

A distância da cidade `1` até ela mesma é sempre `0`.

## 4. Objetivo

Para cada cidade `v`, encontrar o menor valor possível da soma dos comprimentos dos voos de uma rota que sai de `1` e chega em `v`.

## 5. Restrições

* `1 ≤ n ≤ 10⁵`;
* `1 ≤ m ≤ 2 · 10⁵`;
* `1 ≤ a, b ≤ n`;
* `1 ≤ c ≤ 10⁹`;
* limite de tempo: 1 s; limite de memória: 512 MB.

Como `c` pode chegar a `10⁹` e uma rota pode ter muitos voos, as distâncias podem passar do limite de um inteiro de 32 bits. Por isso, as distâncias precisam ser guardadas em inteiros de 64 bits (`long`).

## 6. Modelagem como Grafo

* **Vértices:** as cidades;
* **Arestas:** os voos, dirigidos de `a` para `b`;
* **Peso:** o comprimento `c` do voo;
* **Origem:** a cidade `1` (Syrjälä);
* **Tipo:** grafo dirigido e ponderado, com pesos positivos.

O grafo é dirigido porque existir o voo `a → b` não garante o voo `b → a`. O enunciado não proíbe voos repetidos entre as mesmas cidades, então podem existir **várias arestas** entre o mesmo par, com pesos diferentes. O grafo não é necessariamente simples.

## 7. Resultado de Aprendizagem

O problema afere o conceito de **caminho mínimo de origem única** em grafos ponderados. Diferente do T1 e do T2, não basta saber *se* uma cidade é alcançável, nem contar quantos passos são dados: o que importa é a **soma dos pesos** do caminho.

Um caminho com mais voos pode ser mais curto que um voo direto, se a soma dos seus pesos for menor. O algoritmo usado para encontrar essas distâncias é definido no marco 2.

**Família do problema (preliminar):** caminho mínimo. Não é árvore geradora mínima nem fluxo. A classificação é detalhada no marco 2, seção 6.

## 8. Instância Pequena (criada pelo grupo)

Instância com 4 cidades e 6 voos, montada para ter os casos que importam no problema: um voo repetido e caminhos com mais voos que são mais baratos que o voo direto.

Entrada:

```text
4 6
1 2 4
1 3 1
1 3 3
3 2 2
2 4 5
3 4 8
```

| Voo | Origem | Destino | Comprimento |
|-----|--------|---------|-------------|
| 1 | 1 | 2 | 4 |
| 2 | 1 | 3 | 1 |
| 3 | 1 | 3 | 3 |
| 4 | 3 | 2 | 2 |
| 5 | 2 | 4 | 5 |
| 6 | 3 | 4 | 8 |

```mermaid
graph LR
    1((1)) -- 4 --> 2((2))
    1 -- 1 --> 3((3))
    1 -- 3 --> 3
    3 -- 2 --> 2
    2 -- 5 --> 4((4))
    3 -- 8 --> 4
```

Saída esperada:

```text
0 3 1 8
```

* Cidade `1`: distância `0`, pois é a origem;
* Cidade `3`: entre os dois voos `1 → 3`, o de peso `1` é o melhor;
* Cidade `2`: o voo direto custa `4`, mas `1 → 3 → 2` custa `1 + 2 = 3`;
* Cidade `4`: o melhor caminho usa **três** voos, `1 → 3 → 2 → 4`, com custo `1 + 2 + 5 = 8`.

## 9. Exemplo do Enunciado

```text
3 4
1 2 6
1 3 2
3 2 3
1 3 4
```

```mermaid
graph LR
    1((1)) -- 6 --> 2((2))
    1 -- 2 --> 3((3))
    1 -- 4 --> 3
    3 -- 3 --> 2
```

Saída esperada:

```text
0 5 2
```

* Cidade `1`: distância `0`, pois é a origem;
* Cidade `2`: o voo direto custa `6`, mas a rota `1 → 3 → 2` custa `2 + 3 = 5`;
* Cidade `3`: existem dois voos `1 → 3`, com pesos `2` e `4`; o melhor é `2`.

---

# Marco 2 — Escolha do Algoritmo

## 1. Representação escolhida

Foi escolhida a **lista de adjacência**: cada cidade guarda a lista dos voos que **saem** dela.

Os motivos são:

* o grafo é **esparso**: `m ≤ 2 · 10⁵` é muito menor que `n² = 10¹⁰`. Uma matriz de adjacência `n × n` não caberia na memória;
* a lista ocupa `O(n + m)`, proporcional ao tamanho da entrada;
* para encontrar caminhos mínimos, a operação mais usada é "percorrer os voos que saem de `v`", e a lista entrega exatamente isso;
* a lista aceita **arestas paralelas** naturalmente. Uma matriz guardaria só um peso por par `(a, b)` e perderia informação.

## 2. Estrutura dos dados

Diferente do T2, a aresta agora carrega um **peso**. Por isso, cada item da lista de uma cidade guarda dois valores:

| Campo | Significado |
|-------|-------------|
| `destino` | cidade `b` onde o voo chega |
| `peso` | comprimento `c` do voo |

Ao ler a linha `a b c`, o par `(b, c)` é adicionado **apenas** à lista de `a`. Ele não é adicionado à lista de `b`, porque o voo é só de ida.

## 3. Representação da instância pequena

Lista de adjacência no formato `destino (peso)`:

```text
1: 2 (4), 3 (1), 3 (3)
2: 4 (5)
3: 2 (2), 4 (8)
4:
```

* A cidade `1` tem três voos de saída, incluindo os dois voos para `3`;
* A cidade `4` não tem voos de saída.

Total de itens nas listas: `3 + 1 + 2 + 0 = 6 = m`. Cada voo aparece exatamente uma vez, com sua direção e seu peso.

## 4. Validação da instância pequena

Como a instância é pequena, é possível listar todas as rotas que saem da cidade `1` e comparar os custos.

### Cidade 1

```text
dist(1) = 0
```

### Cidade 3

| Rota | Custo |
|------|-------|
| `1 → 3` (voo de peso 1) | 1 |
| `1 → 3` (voo de peso 3) | 3 |

```text
dist(3) = min{1, 3} = 1
```

### Cidade 2

| Rota | Custo |
|------|-------|
| `1 → 2` | 4 |
| `1 → 3 → 2` (voo de peso 1) | 1 + 2 = 3 |
| `1 → 3 → 2` (voo de peso 3) | 3 + 2 = 5 |

```text
dist(2) = min{4, 3, 5} = 3
```

### Cidade 4

| Rota | Custo |
|------|-------|
| `1 → 2 → 4` | 4 + 5 = 9 |
| `1 → 3 → 2 → 4` (voo de peso 1) | 1 + 2 + 5 = 8 |
| `1 → 3 → 2 → 4` (voo de peso 3) | 3 + 2 + 5 = 10 |
| `1 → 3 → 4` (voo de peso 1) | 1 + 8 = 9 |
| `1 → 3 → 4` (voo de peso 3) | 3 + 8 = 11 |

```text
dist(4) = min{9, 8, 10, 9, 11} = 8
```

Não existem outras rotas: o grafo não tem ciclos e a cidade `4` não tem voos de saída.

Saída esperada:

```text
dist(1..4) = [0, 3, 1, 8]
```

```text
0 3 1 8
```

## 5. Validação do exemplo do enunciado

Lista de adjacência:

```text
1: 2 (6), 3 (2), 3 (4)
2:
3: 2 (3)
```

| Cidade | Rotas possíveis | Menor custo |
|--------|-----------------|-------------|
| 1 | — | 0 |
| 2 | `1 → 2` = 6; `1 → 3 → 2` = 2 + 3 = 5 ou 4 + 3 = 7 | 5 |
| 3 | `1 → 3` = 2 ou 4 | 2 |

Saída esperada:

```text
0 5 2
```

As duas instâncias mostram dois pontos importantes do problema:

* um caminho com **mais voos** pode ser **mais curto** que o voo direto;
* entre arestas paralelas, só a de **menor peso** pode fazer parte de um caminho mínimo.

## 6. Classificação do problema

O problema é um **problema de caminhos mínimos de origem única** (*single-source shortest paths*) em um grafo:

* **dirigido** — os voos só vão de `a` para `b`;
* **ponderado** — cada voo tem um comprimento;
* com **pesos positivos** — `c ≥ 1`;
* com **origem fixa** — a cidade `1`;
* em que **todos os vértices são alcançáveis** a partir da origem.

Não é um problema de árvore geradora mínima, pois não se quer ligar todas as cidades com o menor custo total, e sim a menor distância de `1` até cada uma. Também não é um problema de fluxo, pois os pesos são comprimentos, não capacidades.

Por ser ponderado, uma busca em largura (BFS) não resolve o problema: ela minimiza a **quantidade** de voos, e não a **soma dos pesos**. Na instância do grupo, a BFS escolheria `1 → 2` (1 voo, custo 4) em vez de `1 → 3 → 2` (2 voos, custo 3).

## 7. Algoritmo escolhido: Dijkstra

Entre as famílias da unidade (Kruskal/Prim, Dijkstra e Ford-Fulkerson/Edmonds-Karp), a que corresponde ao problema é a de caminhos mínimos, então o algoritmo escolhido é o **Dijkstra**.

Ideia: manter uma estimativa `distTo[v]` para cada cidade e, a cada passo, retirar a cidade **ainda não processada com a menor estimativa**. Os voos que saem dela são usados para tentar melhorar as estimativas dos destinos (**relaxamento**).

Por que ele serve aqui:

* **pesos positivos** (`c ≥ 1`): quando uma cidade é retirada com a menor estimativa, nenhum caminho por outra cidade pode ficar mais barato depois, porque qualquer desvio só soma pesos positivos. Essa é a condição exigida pelo Dijkstra;
* **origem única**: o Dijkstra calcula, numa única execução, a distância da origem até **todas** as cidades, exatamente o que a saída pede;
* **arestas paralelas**: cada voo é relaxado separadamente, e o de menor peso vence naturalmente.

Alternativas descartadas:

| Algoritmo | Motivo do descarte |
|-----------|--------------------|
| BFS | minimiza o número de voos, não a soma dos pesos |
| Bellman-Ford | correto, mas custa `O(V · E)`, cerca de `2 · 10¹⁰` operações no pior caso; só é necessário com pesos negativos, que não existem aqui |
| Kruskal / Prim | constroem uma árvore geradora mínima, que não preserva as menores distâncias a partir de `1` |
| Ford-Fulkerson / Edmonds-Karp | resolvem fluxo máximo; os pesos aqui são comprimentos, não capacidades |

Implementação de referência: `algs4.DijkstraSP`, que usa uma fila de prioridade indexada (`IndexMinPQ`) para retirar a cidade de menor `distTo`.

## 8. Complexidade de pior caso

Considerando `V = n` cidades e `E = m` voos, com a `IndexMinPQ` (heap binário):

| Item | Quantidade | Custo de cada | Total |
|------|------------|---------------|-------|
| Inicialização de `distTo[]` e `edgeTo[]` | `V` | `O(1)` | `O(V)` |
| `delMin` (cada cidade sai da fila uma vez) | `V` | `O(log V)` | `O(V log V)` |
| Relaxamento (cada voo é examinado uma vez) | `E` | `O(1)` | `O(E)` |
| `insert` / `decreaseKey` (no máximo um por relaxamento) | `E` | `O(log V)` | `O(E log V)` |

* **Tempo:** `O((V + E) log V)`, que se escreve `O(E log V)` porque todas as cidades são alcançáveis a partir de `1`, então `E ≥ V − 1`;
* **Memória:** `O(V + E)`: a lista de adjacência ocupa `O(V + E)`, e `distTo[]`, `edgeTo[]` e a `IndexMinPQ` ocupam `O(V)`.

Com `V = 10⁵` e `E = 2 · 10⁵`, são cerca de `2 · 10⁵ · 17 ≈ 3,4 · 10⁶` operações de heap, folgado para o limite de 1 s.

---

# Marco 3 — Rastreamento Manual

Instância usada: a do grupo (marco 1, seção 8).

```text
4 6
1 2 4
1 3 1
1 3 3
3 2 2
2 4 5
3 4 8
```

Para facilitar a leitura, o rastreamento usa a numeração das cidades (`1..4`). No `algs4` os vértices começam em `0`, então a cidade `k` é o vértice `k − 1`. Essa conversão é feita no marco 4.

## 1. Estruturas de dados (algs4)

| Classe / campo | Papel |
|----------------|-------|
| `DirectedEdge` | um voo: `from()`, `to()` e `weight()` |
| `EdgeWeightedDigraph` | o grafo; `adj(v)` devolve os voos que saem de `v` |
| `Bag<DirectedEdge>` | lista de adjacência de cada cidade |
| `distTo[]` | menor distância conhecida da origem até cada cidade |
| `edgeTo[]` | último voo do melhor caminho conhecido até cada cidade |
| `IndexMinPQ<Double> pq` | cidades com estimativa pendente, ordenadas por `distTo` |

## 2. Estados iniciais

### Listas de adjacência

A `Bag` insere no início da lista, então os voos aparecem na ordem inversa da leitura:

```text
1: 1→3 (3), 1→3 (1), 1→2 (4)
2: 2→4 (5)
3: 3→4 (8), 3→2 (2)
4: —
```

### Vetores e fila

| Cidade | `distTo` | `edgeTo` |
|--------|----------|----------|
| 1 | 0 | — |
| 2 | ∞ | — |
| 3 | ∞ | — |
| 4 | ∞ | — |

```text
pq = { 1: 0 }
```

Só a origem começa na fila, com distância `0`. As demais começam com `∞`, ou seja, "ainda sem caminho conhecido".

## 3. Rastreamento

Cada `delMin` retira a cidade de menor `distTo`. Em seguida, cada voo `v → w` que sai dela é relaxado: se `distTo[w] > distTo[v] + peso`, a estimativa de `w` melhora. Se `w` já está na fila, usa-se `decreaseKey`; senão, `insert`.

| Passo | Operação | Teste | `distTo(1..4)` | `pq` |
|-------|----------|-------|----------------|------|
| 1 | `delMin` → `1` | — | `[0, ∞, ∞, ∞]` | `{ }` |
| 2 | relax `1→3 (3)` | `∞ > 0 + 3` ✓ `insert` | `[0, ∞, 3, ∞]` | `{3: 3}` |
| 3 | relax `1→3 (1)` | `3 > 0 + 1` ✓ `decreaseKey` | `[0, ∞, 1, ∞]` | `{3: 1}` |
| 4 | relax `1→2 (4)` | `∞ > 0 + 4` ✓ `insert` | `[0, 4, 1, ∞]` | `{3: 1, 2: 4}` |
| 5 | `delMin` → `3` | — | `[0, 4, 1, ∞]` | `{2: 4}` |
| 6 | relax `3→4 (8)` | `∞ > 1 + 8` ✓ `insert` | `[0, 4, 1, 9]` | `{2: 4, 4: 9}` |
| 7 | relax `3→2 (2)` | `4 > 1 + 2` ✓ `decreaseKey` | `[0, 3, 1, 9]` | `{2: 3, 4: 9}` |
| 8 | `delMin` → `2` | — | `[0, 3, 1, 9]` | `{4: 9}` |
| 9 | relax `2→4 (5)` | `9 > 3 + 5` ✓ `decreaseKey` | `[0, 3, 1, 8]` | `{4: 8}` |
| 10 | `delMin` → `4` | sem voos de saída | `[0, 3, 1, 8]` | `{ }` |

A fila ficou vazia, então o algoritmo termina.

Evolução de `edgeTo`:

| Cidade | Valores ao longo da execução | Final |
|--------|------------------------------|-------|
| 1 | — | — |
| 2 | `1→2 (4)` no passo 4, `3→2 (2)` no passo 7 | `3→2 (2)` |
| 3 | `1→3 (3)` no passo 2, `1→3 (1)` no passo 3 | `1→3 (1)` |
| 4 | `3→4 (8)` no passo 6, `2→4 (5)` no passo 9 | `2→4 (5)` |

### Representação visual

Um retrato do grafo depois de cada `delMin` e dos relaxamentos que vêm logo depois. Em cada cidade aparece o valor atual de `distTo`.

* 🟩 **verde:** cidade já retirada da fila (distância definitiva);
* 🟨 **amarelo:** cidade na fila (`pq`), com estimativa provisória;
* ⬜ **cinza:** cidade ainda não alcançada (`distTo = ∞`);
* **aresta azul grossa:** voo guardado em `edgeTo`.

#### Estado inicial

```text
distTo = [0, ∞, ∞, ∞]      pq = { 1: 0 }
```

```mermaid
graph LR
    c1(("1<br/>d = 0")) -->|4| c2(("2<br/>d = ∞"))
    c1 -->|1| c3(("3<br/>d = ∞"))
    c1 -->|3| c3
    c3 -->|2| c2
    c2 -->|5| c4(("4<br/>d = ∞"))
    c3 -->|8| c4
    classDef feita fill:#16a34a,stroke:#14532d,color:#fff
    classDef fila fill:#facc15,stroke:#a16207,color:#000
    classDef nova fill:#e5e7eb,stroke:#6b7280,color:#000
    class c1 fila
    class c2,c3,c4 nova
```

#### Depois dos passos 1 a 4: retira `1` e relaxa seus voos

```text
distTo = [0, 4, 1, ∞]      pq = { 3: 1, 2: 4 }
```

```mermaid
graph LR
    c1(("1<br/>d = 0")) -->|4| c2(("2<br/>d = 4"))
    c1 -->|1| c3(("3<br/>d = 1"))
    c1 -->|3| c3
    c3 -->|2| c2
    c2 -->|5| c4(("4<br/>d = ∞"))
    c3 -->|8| c4
    classDef feita fill:#16a34a,stroke:#14532d,color:#fff
    classDef fila fill:#facc15,stroke:#a16207,color:#000
    classDef nova fill:#e5e7eb,stroke:#6b7280,color:#000
    class c1 feita
    class c2,c3 fila
    class c4 nova
    linkStyle 0,1 stroke:#2563eb,stroke-width:4px
```

O voo `1→3 (3)` chegou a ser usado no passo 2, mas foi trocado pelo `1→3 (1)` no passo 3.

#### Depois dos passos 5 a 7: retira `3` e relaxa seus voos

```text
distTo = [0, 3, 1, 9]      pq = { 2: 3, 4: 9 }
```

```mermaid
graph LR
    c1(("1<br/>d = 0")) -->|4| c2(("2<br/>d = 3"))
    c1 -->|1| c3(("3<br/>d = 1"))
    c1 -->|3| c3
    c3 -->|2| c2
    c2 -->|5| c4(("4<br/>d = 9"))
    c3 -->|8| c4
    classDef feita fill:#16a34a,stroke:#14532d,color:#fff
    classDef fila fill:#facc15,stroke:#a16207,color:#000
    classDef nova fill:#e5e7eb,stroke:#6b7280,color:#000
    class c1,c3 feita
    class c2,c4 fila
    linkStyle 1,3,5 stroke:#2563eb,stroke-width:4px
```

A cidade `2` trocou o voo direto (`d = 4`) pelo caminho `1 → 3 → 2` (`d = 3`).

#### Depois dos passos 8 e 9: retira `2` e relaxa seus voos

```text
distTo = [0, 3, 1, 8]      pq = { 4: 8 }
```

```mermaid
graph LR
    c1(("1<br/>d = 0")) -->|4| c2(("2<br/>d = 3"))
    c1 -->|1| c3(("3<br/>d = 1"))
    c1 -->|3| c3
    c3 -->|2| c2
    c2 -->|5| c4(("4<br/>d = 8"))
    c3 -->|8| c4
    classDef feita fill:#16a34a,stroke:#14532d,color:#fff
    classDef fila fill:#facc15,stroke:#a16207,color:#000
    classDef nova fill:#e5e7eb,stroke:#6b7280,color:#000
    class c1,c2,c3 feita
    class c4 fila
    linkStyle 1,3,4 stroke:#2563eb,stroke-width:4px
```

A cidade `4` trocou `3 → 4` (`d = 9`) por `2 → 4` (`d = 8`).

#### Passo 10: retira `4` e termina

```text
distTo = [0, 3, 1, 8]      pq = { }
```

```mermaid
graph LR
    c1(("1<br/>d = 0")) -->|4| c2(("2<br/>d = 3"))
    c1 -->|1| c3(("3<br/>d = 1"))
    c1 -->|3| c3
    c3 -->|2| c2
    c2 -->|5| c4(("4<br/>d = 8"))
    c3 -->|8| c4
    classDef feita fill:#16a34a,stroke:#14532d,color:#fff
    class c1,c2,c3,c4 feita
    linkStyle 1,3,4 stroke:#2563eb,stroke-width:4px
```

Todas as cidades ficaram verdes e as arestas azuis formam a árvore de caminhos mínimos.

## 4. Resultado

```text
distTo(1..4) = [0, 3, 1, 8]
```

```text
0 3 1 8
```

Igual à saída esperada validada no marco 2.

Os voos guardados em `edgeTo` formam a **árvore de caminhos mínimos** a partir da cidade `1`:

```mermaid
graph LR
    1((1)) -- 1 --> 3((3))
    3 -- 2 --> 2((2))
    2 -- 5 --> 4((4))
```

O caminho até uma cidade é recuperado voltando pelos `edgeTo` (é o que faz `pathTo` do `algs4`). Para a cidade `4`:

```text
edgeTo[4] = 2→4,  edgeTo[2] = 3→2,  edgeTo[3] = 1→3   ⇒   1 → 3 → 2 → 4
```

## 5. Justificativa das decisões e do resultado

* **Ordem de retirada:** as cidades saíram da fila na ordem `1, 3, 2, 4`, com distâncias `0, 1, 3, 8`, sempre crescentes. Como os pesos são positivos, quando uma cidade sai da fila sua distância é definitiva: nenhuma cidade que sai depois tem distância menor para oferecer um atalho. Por isso `distTo[3] = 1` e `distTo[2] = 3` nunca mudaram depois dos passos 5 e 8.
* **Voo repetido `1 → 3`:** pela ordem da `Bag`, o voo de peso `3` foi relaxado primeiro (passo 2) e depois melhorado pelo de peso `1` (passo 3, `decreaseKey`). A ordem dos voos na lista não altera o resultado, só o número de atualizações.
* **Caminhos com mais voos:** `distTo[2]` caiu de `4` (voo direto) para `3` (`1 → 3 → 2`), e `distTo[4]` caiu de `9` para `8` (`1 → 3 → 2 → 4`), confirmando o que foi visto na validação do marco 2.
* **Contagem de operações:** foram 4 `delMin` (uma por cidade) e 6 relaxamentos (um por voo), o que corresponde à análise de complexidade do marco 2.

## 6. Etapas explicadas no código algs4

### 6.1 Relaxamento — `relax` (Enzo Esmeraldo)

```java
private void relax(DirectedEdge e) {
    int v = e.from(), w = e.to();
    if (distTo[w] > distTo[v] + e.weight()) {
        distTo[w] = distTo[v] + e.weight();
        edgeTo[w] = e;
        if (pq.contains(w)) pq.decreaseKey(w, distTo[w]);
        else                pq.insert(w, distTo[w]);
    }
}
```

* O voo `e` vai de `v` para `w`;
* o `if` pergunta se chegar em `w` passando por `v` é mais barato do que o melhor caminho conhecido até `w`;
* se for, `distTo[w]` recebe a nova distância e `edgeTo[w]` guarda o voo usado;
* por fim, a fila é atualizada: se `w` já estava pendente, sua prioridade diminui (`decreaseKey`); se não, ele entra na fila (`insert`).

Na instância, o passo 7 é um exemplo: `distTo[2] = 4 > 1 + 2`, então `distTo[2] = 3`, `edgeTo[2] = 3→2` e `decreaseKey(2, 3)`.

### 6.2 Laço principal — construtor de `DijkstraSP` (Gustavo Andrade)

```java
for (int v = 0; v < G.V(); v++)
    distTo[v] = Double.POSITIVE_INFINITY;
distTo[s] = 0.0;

pq = new IndexMinPQ<Double>(G.V());
pq.insert(s, distTo[s]);
while (!pq.isEmpty()) {
    int v = pq.delMin();
    for (DirectedEdge e : G.adj(v))
        relax(e);
}
```

* Todas as distâncias começam em `∞`, menos a origem `s`, que começa em `0`;
* a fila começa só com a origem;
* enquanto houver cidades pendentes, `delMin` retira a de menor `distTo`, que a partir daí é definitiva;
* todos os voos que saem dela são relaxados, o que pode inserir ou atualizar outras cidades na fila.

Na instância, o laço rodou 4 vezes (passos 1, 5, 8 e 10), uma para cada cidade.

## 7. Observações para o marco 4

* converter as cidades `1..n` para os vértices `0..n-1`;
* verificar se o `double` de `distTo[]` representa as distâncias sem erro (até cerca de `10¹⁴`);
* trocar `StdIn` por uma leitura mais rápida, já que são até 200.000 voos.

---

# Marco 4 — Adaptação e Integração

## 1. Implementação de referência

Todas as classes vêm de [`carubbi/RPG` — `algs4-java`](https://github.com/carubbi/RPG/tree/main/algs4-java/algs4).

| Classe `algs4` | Papel | Situação |
|----------------|-------|----------|
| `DijkstraSP` | `distTo[]`, `edgeTo[]`, `relax` e o laço principal | reutilizada (sem `pathTo` e `main`) |
| `EdgeWeightedDigraph` | grafo com listas de adjacência | reutilizada (sem os construtores com `In`, `StdRandom` e de cópia, sem `toDot` e `main`) |
| `DirectedEdge` | um voo: `from`, `to`, `weight` | reutilizada (sem `main`) |
| `IndexMinPQ` | fila de prioridade indexada | reutilizada (sem `change`, que é `@Deprecated`, e `main`) |
| `Bag` | lista de adjacência de cada cidade | reutilizada (sem `main`) |

**O código dos métodos mantidos não foi alterado.** `relax`, `delMin`, `decreaseKey`, `swim`, `sink`, `check` e os demais estão iguais aos da referência, incluindo as validações.

## 2. Integração

O `main` faz só três coisas:

1. lê `n`, `m` e os `m` voos, criando um `DirectedEdge(a − 1, b − 1, c)` para cada um e adicionando ao `EdgeWeightedDigraph`;
2. executa `new DijkstraSP(grafo, 0)`, com a cidade `1` como vértice `0`;
3. imprime `distTo(v)` de `v = 0` até `n − 1`, numa única linha.

```text
entrada ──→ EdgeWeightedDigraph ──→ DijkstraSP(grafo, 0) ──→ distTo(0..n-1) ──→ saída
             (Bag<DirectedEdge>)     (IndexMinPQ<Double>)
```

## 3. Principais trechos do código

Os trechos abaixo estão em [`src/Main.java`](../src/Main.java). O 3.1 foi escrito pelo grupo. Os demais são do `algs4`, sem alteração.

### 3.1 Integração — `main` (grupo)

```java
BufferedReader entrada = new BufferedReader(new InputStreamReader(System.in));

StringTokenizer cabecalho = new StringTokenizer(entrada.readLine());
int cidades = Integer.parseInt(cabecalho.nextToken());
int voos = Integer.parseInt(cabecalho.nextToken());

EdgeWeightedDigraph grafo = new EdgeWeightedDigraph(cidades);
for (int i = 0; i < voos; i++) {
    StringTokenizer linha = new StringTokenizer(entrada.readLine());
    int a = Integer.parseInt(linha.nextToken()) - 1;
    int b = Integer.parseInt(linha.nextToken()) - 1;
    int c = Integer.parseInt(linha.nextToken());
    grafo.addEdge(new DirectedEdge(a, b, c));
}

DijkstraSP caminhos = new DijkstraSP(grafo, 0);

StringBuilder saida = new StringBuilder();
for (int v = 0; v < cidades; v++) {
    if (v > 0) saida.append(' ');
    saida.append((long) caminhos.distTo(v));
}
System.out.println(saida);
```

* cada linha `a b c` vira um `DirectedEdge` de `a − 1` para `b − 1` com peso `c`. O voo é adicionado só na lista de `a`, o que preserva a direção;
* voos repetidos viram arestas separadas, porque nada é descartado na leitura;
* a origem é o vértice `0` (cidade `1`);
* `(long)` imprime a distância sem casas decimais (alteração 5).

### 3.2 Armazenamento do grafo — `addEdge` (`EdgeWeightedDigraph`)

```java
public void addEdge(DirectedEdge e) {
    int v = e.from();
    int w = e.to();
    validateVertex(v);
    validateVertex(w);
    adj[v].add(e);
    indegree[w]++;
    E++;
}
```

`adj[v]` é uma `Bag`, que insere no início da lista. Por isso os voos aparecem na ordem inversa da leitura, como foi visto no rastreamento do marco 3.

### 3.3 Inicialização e laço principal — construtor de `DijkstraSP`

```java
distTo = new double[digraph.V()];
edgeTo = new DirectedEdge[digraph.V()];

validateVertex(s);

for (int v = 0; v < digraph.V(); v++)
    distTo[v] = Double.POSITIVE_INFINITY;
distTo[s] = 0.0;

// relax vertices in order of distance from s
pq = new IndexMinPQ<Double>(digraph.V());
pq.insert(s, distTo[s]);
while (!pq.isEmpty()) {
    int v = pq.delMin();
    for (DirectedEdge e : digraph.adj(v))
        relax(e);
}
```

* todas as distâncias começam em `∞`, menos a origem, que começa em `0`;
* a fila começa só com a origem;
* cada `delMin` retira a cidade pendente de menor `distTo`, que a partir daí é definitiva (pesos positivos);
* todos os voos que saem dela são relaxados.

Antes desse trecho, o construtor percorre todas as arestas e lança exceção se algum peso for negativo. No problema isso nunca acontece, porque `c ≥ 1`.

### 3.4 Relaxamento — `relax` (`DijkstraSP`)

```java
private void relax(DirectedEdge e) {
    int v = e.from(), w = e.to();
    if (distTo[w] > distTo[v] + e.weight()) {
        distTo[w] = distTo[v] + e.weight();
        edgeTo[w] = e;
        if (pq.contains(w)) pq.decreaseKey(w, distTo[w]);
        else                pq.insert(w, distTo[w]);
    }
}
```

* se passar por `v` deixa `w` mais perto, `distTo[w]` e `edgeTo[w]` são atualizados;
* se `w` já está na fila, sua prioridade diminui (`decreaseKey`); senão, ele entra (`insert`);
* com voos repetidos, o de menor peso vence aqui: no marco 3, o `1→3 (3)` foi trocado pelo `1→3 (1)` no passo 3.

### 3.5 Fila de prioridade indexada — `insert`, `decreaseKey` e `delMin` (`IndexMinPQ`)

A fila indexada **não foi escolha do grupo**: ela já faz parte do `DijkstraSP` original do `algs4`, que declara

```java
private IndexMinPQ<Double> pq;    // priority queue of vertices
```

e usa `contains`, `decreaseKey` e `insert` no `relax`. Uma fila comum (`MinPQ`) também resolveria o problema, na versão "preguiçosa" do Dijkstra: cada melhoria insere uma nova entrada, e as entradas desatualizadas são descartadas ao sair da fila. O tempo continuaria `O(E log V)`, mas a fila poderia chegar a `E` elementos em vez de `V`. Além disso, o `algs4` não tem essa versão do Dijkstra, então teríamos que reescrever o laço principal e o `relax`. Por isso a `IndexMinPQ` foi mantida.

```java
public void insert(int i, Key key) {
    validateIndex(i);
    if (contains(i)) throw new IllegalArgumentException("index is already in the priority queue");
    n++;
    qp[i] = n;
    pq[n] = i;
    keys[i] = key;
    swim(n);
}

public void decreaseKey(int i, Key key) {
    // ... validações (índice na fila e chave realmente menor)
    keys[i] = key;
    swim(qp[i]);
}

public int delMin() {
    if (n == 0) throw new NoSuchElementException("Priority queue underflow");
    int min = pq[1];
    exch(1, n--);
    sink(1);
    assert min == pq[n+1];
    qp[min] = -1;        // delete
    keys[min] = null;    // to help with garbage collection
    pq[n+1] = -1;        // not needed
    return min;
}
```

A fila é um heap binário guardado em três vetores:

| Vetor | Conteúdo |
|-------|----------|
| `pq[k]` | cidade na posição `k` do heap (a menor fica em `pq[1]`) |
| `qp[i]` | posição da cidade `i` no heap (`−1` se ela não está na fila) |
| `keys[i]` | prioridade da cidade `i`, ou seja, o seu `distTo` |

* `qp[]` é o que torna a fila **indexada**: com ele, `contains(i)` e a localização de `i` para o `decreaseKey` custam `O(1)`;
* `swim` sobe o elemento enquanto ele for menor que o pai, e `sink` desce o elemento enquanto ele for maior que um filho. Os dois custam `O(log V)`;
* `delMin` troca a raiz com o último elemento, diminui o heap e corrige a posição com `sink`.

Esses três métodos formam a parte `O(log V)` da complexidade calculada no marco 2.

## 4. Alterações realizadas e justificativas

1. **Classes aninhadas em `Main.java`.** O CSES aceita apenas um arquivo por submissão. As classes viraram `private static class` dentro de `Main`, sem o `package algs4`;
2. **Retirados os trechos que dependem de `In`, `StdIn`, `StdOut`, `StdRandom` e `Stack`.** São os `main()` de teste de cada classe, os construtores de `EdgeWeightedDigraph` que leem arquivo, sorteiam arestas ou copiam o grafo, e o `pathTo()` do `DijkstraSP`. Nenhum deles é usado na solução, e mantê-los obrigaria a trazer mais cinco classes que não participam do algoritmo. Pelo mesmo motivo saíram `toDot()` e o `change()` (`@Deprecated`, só chama `changeKey()`);
3. **Cidades `1..n` → vértices `0..n−1`.** O `algs4` numera os vértices a partir de `0`. A conversão é feita na leitura e a saída é impressa na ordem dos vértices;
4. **`StdIn` trocado por `BufferedReader` + `StringTokenizer`**, da biblioteca padrão do Java (a mesma leitura usada no T2). A entrada tem até 600.001 números, e o `StdIn` lê com `Scanner`, que é lento para esse volume. Medimos a solução completa com as duas leituras, nas entradas máximas da seção 6:

   | Leitura | Tempo da solução, sem a JVM |
   |---------|-----------------------------|
   | `StdIn` do `algs4` | ~0,40 s |
   | `BufferedReader` + `StringTokenizer` | ~0,25 s |

   Localmente as duas passariam, mas no T2 o pior teste do CSES levou 0,97 s de 1,00 s, o que mostra que o juiz é bem mais lento que a nossa máquina. Usar o `StdIn` exigiria ainda colar a classe inteira (694 linhas) no `Main.java`, já que o CSES aceita um arquivo só;
5. **`double` mantido em `distTo[]` e nos pesos.** A ideia inicial (marco 3) era trocar por `long`, mas isso exigiria mexer em `DijkstraSP`, `DirectedEdge` e na chave da `IndexMinPQ`. Não foi preciso:
   * os pesos são inteiros de até `10⁹`, e a maior distância possível é `(n − 1) · 10⁹ < 10¹⁴`;
   * o `double` representa **exatamente** todo inteiro até `2⁵³ ≈ 9 · 10¹⁵`;
   * a soma de dois inteiros exatos que continua abaixo de `2⁵³` também é exata. Então as somas e comparações do `relax` não têm erro de arredondamento.

   Na impressão, o valor é convertido com `(long)` para sair sem casas decimais. Isso foi conferido no caso da cadeia pura (seção 6), cuja resposta é exatamente `99.999 · 10⁹`;
6. **Saída montada num `StringBuilder`** e impressa uma vez, em vez de 100.000 chamadas a `StdOut.print`;
7. **`check()` mantido.** Ele só executa com `java -ea` e confere as condições de otimalidade do caminho mínimo. Os dois casos pequenos passaram por ele sem erro.

## 5. Dependências

Todas as dependências diretas estão no repositório, dentro de [`src/Main.java`](../src/Main.java). Fora delas, o código usa apenas a biblioteca padrão do Java (`java.io` e `java.util`). Nenhuma biblioteca externa resolve o problema.

## 6. Execução reproduzível

Ambiente: Java 26.0.1 (`javac` e `java`), Windows 11. Comandos executados na pasta `T3`:

```bash
javac -d classes src/Main.java
java -cp classes Main < dados/caso-1.txt
java -cp classes Main < dados/caso-2.txt
```

| Caso | Entrada | Esperado | Obtido | Com `java -ea` (`check()`) |
|------|---------|----------|--------|---------------------------|
| `caso-1.txt` | exemplo oficial do CSES | `0 5 2` | `0 5 2` | `0 5 2`, sem erro |
| `caso-2.txt` | instância do grupo | `0 3 1 8` | `0 3 1 8` | `0 3 1 8`, sem erro |

Também foi executada uma verificação de desempenho com entradas no limite do problema (`n = 100.000`, `m = 200.000`). As entradas foram geradas por um script, e as saídas foram comparadas com uma implementação independente de Dijkstra em Python (`heapq`):

| Entrada | Tempo da solução, sem a JVM | Igual à referência |
|---------|-----------------------------|--------------------|
| cadeia `1 → 2 → … → n` com peso `10⁹` + arestas aleatórias | ~0,24 s | sim |
| voos `1 → v` para todo `v` + arestas aleatórias | ~0,27 s | sim |
| cadeia pura com peso `10⁹` (resposta máxima `99999000000000`) | ~0,11 s | sim |

O tempo foi medido dentro do programa (`System.nanoTime`), da leitura até a impressão, e é a mediana de 5 execuções. A inicialização da JVM ficou de fora porque varia muito de uma máquina para outra.

Os testes completos, incluindo casos-limite, ficam para o marco 5.
