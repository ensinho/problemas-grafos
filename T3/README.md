# T3 — Shortest Routes I

Trabalho Prático 3 da disciplina **Resolução de Problemas com Grafos**.

O objetivo é modelar o problema **CSES 1671 — Shortest Routes I** como um grafo dirigido e ponderado e encontrar os **caminhos mínimos** a partir da cidade `1`.

> Problema: [CSES 1671 — Shortest Routes I](https://cses.fi/problemset/task/1671)

## Integrantes

* Enzo Esmeraldo
* Gustavo Andrade

## Linguagem

Java.

## Problema

Existem `n` cidades e `m` voos. Cada voo vai de uma cidade `a` para uma cidade `b`, só nesse sentido, e tem comprimento `c`. A tarefa é imprimir a menor distância da cidade `1` até cada cidade.

Restrições: `1 ≤ n ≤ 100.000`, `1 ≤ m ≤ 200.000` e `1 ≤ c ≤ 10⁹`.

Exemplo do enunciado:

```text
Entrada:
3 4
1 2 6
1 3 2
3 2 3
1 3 4

Saída:
0 5 2
```

## Modelagem

* **Vértices:** as cidades;
* **Arestas:** os voos, com direção `a → b`;
* **Peso:** o comprimento `c` do voo;
* **Tipo:** dirigido, ponderado, com pesos positivos.

Detalhamento em [`acompanhamento/marcos.md`](acompanhamento/marcos.md).

## Representação

Lista de adjacência com pares `(destino, peso)`. Detalhamento e validação da instância pequena em [`acompanhamento/marcos.md`](acompanhamento/marcos.md).

## Algoritmo

**Dijkstra**, adaptado de `algs4.DijkstraSP`, com fila de prioridade indexada (`IndexMinPQ`).

* **Tempo:** `O(E log V)`;
* **Memória:** `O(V + E)`.

Justificativa no marco 2 e rastreamento manual no marco 3, em [`acompanhamento/marcos.md`](acompanhamento/marcos.md).

## Implementação de referência

Todas as classes vêm de [`carubbi/RPG` — `algs4-java`](https://github.com/carubbi/RPG/tree/main/algs4-java/algs4): `DijkstraSP`, `EdgeWeightedDigraph`, `DirectedEdge`, `IndexMinPQ` e `Bag`. Elas estão aninhadas em [`src/Main.java`](src/Main.java), e o código dos métodos mantidos não foi alterado.

## Alterações realizadas e justificativas

1. **Classes aninhadas em `Main.java`.** O CSES aceita apenas um arquivo por submissão;
2. **Retirados os trechos que dependem de `In`, `StdIn`, `StdOut`, `StdRandom` e `Stack`** (os `main()` de teste, construtores não usados e `pathTo()`), além de `toDot()` e `change()`. Nenhum é usado na solução;
3. **Cidades `1..n` → vértices `0..n−1`** na leitura;
4. **`StdIn` trocado por `BufferedReader` + `StringTokenizer`**, da biblioteca padrão do Java. O `StdIn` lê com `Scanner`, que é lento para até 600.001 números dentro de 1 s;
5. **`double` mantido em `distTo[]`.** As distâncias são inteiras e menores que `10¹⁴ < 2⁵³`, então o `double` as representa sem erro. Na impressão, o valor é convertido para `long`;
6. **Saída montada num `StringBuilder`** e impressa uma única vez.

Detalhamento no marco 4, em [`acompanhamento/marcos.md`](acompanhamento/marcos.md).

## Como executar

Abra o terminal na pasta `T3`.

Compilar:

```bash
javac -d classes src/Main.java
```

Rodar com um caso de teste:

```bash
java -cp classes Main < dados/caso-2.txt
```

Saída esperada:

```text
0 3 1 8
```

No PowerShell:

```powershell
Get-Content dados\caso-2.txt | java -cp classes Main
```

## Estrutura do projeto

```text
T3/
├── README.md
├── acompanhamento/
│   └── marcos.md           marcos 1 a 4
├── src/
│   └── Main.java           solução final com as classes algs4
├── evidencias/
│   └── accepted.png        comprovante do CSES
├── apresentacao/
│   ├── apresentacao.pptx   slides (template UNIFOR)
│   └── apresentacao.pdf
└── dados/
    ├── casos-de-teste.txt  descrição dos casos e resultados
    ├── caso-1.txt          exemplo oficial
    └── caso-2.txt          instância do grupo
```

## Comprovação de Accepted

A solução foi submetida ao CSES e recebeu **ACCEPTED** em todos os 24 casos de teste do juiz.

| Item           | Valor                                |
| -------------- | ------------------------------------ |
| Problema       | Shortest Routes I (1671)             |
| Linguagem      | Java                                 |
| Resultado      | `ACCEPTED`                           |
| Testes do juiz | 24 de 24                             |
| Pior tempo     | 0,83 s (teste #9), limite de 1,00 s  |
| Data           | 30/11/2026                           |

Print do veredito: [`evidencias/accepted.png`](evidencias/accepted.png).

## Declaração de uso de IA

Foi utilizado o claude como apoio na elaboração da documentação dos marcos e em verificações auxiliares, como a conferência dos valores das instâncias, a comparação das saídas e medições de tempo.

## Andamento

* [x] Marco 1 — Formulação
* [x] Marco 2 — Escolha do algoritmo
* [x] Marco 3 — Rastreamento manual
* [x] Marco 4 — Adaptação e integração
* [ ] Marco 5 — Testes e análise
* [ ] Marco 6 — Submissão e apresentação
