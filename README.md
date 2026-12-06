# C++ Studies

Repositório de estudos de C++ com exercícios de estruturas de dados da disciplina correspondente. Cada exercício é um programa de console em um único arquivo `.cpp`, com projeto do Code::Blocks (`.cbp`) em parte deles.

## Conteúdo

Todos os exercícios estão em [`estrutura-de-dados/`](estrutura-de-dados):

| Pasta | Arquivos | Conteúdo |
|---|---|---|
| `Variaveis` | `main_variaveis.cpp`, `variaveis.cbp` | Tipos de variáveis e leitura de dados pelo teclado |
| `Fibonacci` | `main_fibonacci.cpp`, `fibonacci.cbp` | Sequência de Fibonacci com função recursiva |
| `Matrizes` | `main_matrizSoma.cpp`, `main_matrizMult.cpp` | Soma e multiplicação de matrizes |
| `Pilha` | `main_pilha.cpp`, `Pilha.cbp` | Pilha com vetor: inserir, remover, ver o topo e mostrar |
| `Heap` | `main_heap.cpp`, `Heap.cbp` | Heap (máximo) em vetor com inserção e exibição |
| `Arvore Balanceada` | `main_arvore.cpp`, `Arvore Balanceada (AVL).cbp` | Árvore AVL em vetor, com altura, fator de balanceamento e rotações |

Os programas usam apenas a biblioteca padrão (`iostream`).

## Como compilar e executar

Os arquivos `.cbp` são projetos do [Code::Blocks](https://www.codeblocks.org/) configurados para o compilador GCC. Também é possível compilar um exercício diretamente com um compilador C++, por exemplo:

```bash
g++ estrutura-de-dados/Pilha/main_pilha.cpp -o pilha
./pilha
```

Observação: alguns arquivos contêm comentários em codificação ANSI/Latin-1 (acentos podem aparecer incorretos em editores que assumem UTF-8).
